+++
title = "io_uring, epoll"
slug = "io-uring-epoll"
date = "2026-11-26T19:05:12+09:00"
draft = false
tags = ["os", "linux", "io_uring", "epoll", "postgresql"]
+++

## 개요

이벤트 기반 동시성에서는 epoll, kqueue(network I/O, netty) 등의 구현체들이 존재한다. 오늘은 그에 더해 io_uring이 기존 구현과 어떻게 다른지 설명하고, 실제로 사용되는 PostgreSQL의 예시를 살펴보자.

## io_uring vs epoll

io_uring과 epoll의 구현부터 살펴보아야 한다. epoll은 기본적으로 poll에서 readiness 방식을 개선한 버전으로, 수많은 fd가 대기하며 상대적으로 적은 이벤트가 발생하는 경우에 더 효율적이다. io_uring은 커널에게 단순히 I/O 완료에 대해 알려주는 것 뿐만 아니라 실제로 데이터를 읽고 가져오는 것까지 맡기는 방식이다. 우선, epoll부터 살펴보자.

### epoll

epoll은 기본적으로 poll()의 O(N) 연산들을 줄이기 위해서 존재한다. epoll은 poll과 동일하게, Wait Queue를 이용해 이벤트 기반으로 깨어난다는 점에서 맞지만, 여기서 poll은 깨어난 경우, 현재 가지고 있는 모든 fd를 검사하여 실제 패킷을 받아 준비된 fd를 찾는다.

또한, 여기서 kernel space에 존재하는 fd를 다시 user space로 복사하는 비용까지 합치기에 여러 번 O(N) 순회를 거쳐야 한다.

그와 다르게 epoll은 실제로, NIC 패킷이 도착했을 때, 콜백으로 관리하던 Ready-List 에 해당 fd를 넣고 기다리고 있는 application thread를 다시 스케줄링 할 수 있도록 콜백을 호출한다. 반대로 Wait Queue에 넣는 건 실제 스레드가 아니라 해당 callback 함수인 것이다.

<figure style="display:flex;gap:1rem;justify-content:center;margin:1rem 0;text-align:center">
  <div style="width:46%;max-width:240px"><strong>poll</strong><img src="/assets/images/io-uring-epoll/poll.svg" alt="poll이 깨어난 뒤 전체 FD를 다시 검사하는 과정"></div>
  <div style="width:46%;max-width:240px"><strong>epoll</strong><img src="/assets/images/io-uring-epoll/epoll.svg" alt="epoll이 콜백으로 준비된 FD를 목록에 추가하고 반환하는 과정"></div>
</figure>

이러한 특성으로 인해 많은 fd 중에 소수의 fd에서만 네트워크 패킷이 오는 상황에서 더욱 사용성이 극대화된다.

### io_uring

이와 별개로 io_uring은 epoll 처럼 단순히 fd의 상태만을 관리 및 알려주는 것이 아니라 커널에서 해당 데이터를 읽고, I/O 요청의 생명주기 전체를 관리한다.

io_uring은 기본적으로 SQ(Submission Queue, Kernel 이 읽는 Queue), CQ(Completion Queue, Application이 읽는 Queue)를 mmap을 통해 kernel과 application이 모두 공유할 수 있는 공간에 할당한다.

![I/O가 완료되면 커널이 CQE를 기록하고 대기 중인 애플리케이션을 깨우는 과정](/assets/images/io-uring-epoll/completion.svg)

이를 통해, 어플리케이션은 SQ에 전달하고, 설정에 따라 실제 커널 모드에 들어가 SQ를 소비하게 할 수도 있고, 다른 커널 스레드가 폴링하며(**SQPOLL** 모드) 이를 소비하게 할 수도 있다. 이 모드는 데이터가 자주 전달되지 않으면 잠든다.

또한, 여기서 어플리케이션 스레드 역시 polling 하며 CQ를 관리할 수도 있으나, 이 역시도 cpu 자원을 사용하는 방식이라 적절한 선택이 필요하다.

## PostgreSQL, asynchronous I/O

AIO(asynchronous I/O)를 도입한 것은 기본적으로 기존에 prefetching 방식이 OS에게 주는 일종의 힌트 정도이고, Prefetch 이후 다시 읽기가 필요하다는 점이 단점으로 크게 꼽혔다. 또한 추후에는 Buffered I/O가 아닌, OS Page Cache를 우회하는 DMA까지를 고려한 구조이다.

AIO Subsystem은 PostgreSQL 18에서 도입되었다. 비동기 I/O를 수행하는 방식은 크게 Worker와 io_uring 두 가지이다. `io_method`로 방식을 선택하며, 기본값은 `worker`이다. 같은 AIO 인터페이스를 사용하되 실제 작업은 동기적으로 처리하는 `sync` 모드도 존재한다 [\[1\]](#ref-1), [\[2\]](#ref-2).

여기서 살펴볼 대상은 데이터 파일의 읽기이다. PostgreSQL 18에서는 Sequential Scan, Bitmap Heap Scan, VACUUM 등의 읽기에 AIO를 활용한다 [\[1\]](#ref-1).

### Worker

Worker 방식은 **쿼리를 실행하는 Backend 대신 별도 I/O Worker 프로세스가 파일을 읽는 방식**이다. 여기서 Worker는 스레드가 아니라 PostgreSQL의 별도 프로세스이다 [\[3\]](#ref-3).

Backend는 읽어야 할 파일과 위치, 데이터를 담을 버퍼 등의 정보를 준비하고 공유 메모리의 요청 큐에 작업을 넣는다. Worker는 큐에서 작업을 꺼내 일반적인 동기 I/O 시스템 콜을 실행한다. 읽기가 끝나면 공유 버퍼의 완료 상태를 갱신하고, 해당 I/O를 기다리던 프로세스를 깨운다 [\[3\]](#ref-3).

<img class="mermaid-diagram" src="/assets/images/io-uring-epoll/worker.svg" alt="Backend가 공유 큐에 요청을 넣고 I/O Worker가 읽기를 완료하는 과정">

예를 들어 이미 읽어둔 페이지를 처리하는 동안 Worker가 뒤에 필요한 페이지를 읽어올 수 있다. 물론 다음에 처리할 페이지가 아직 준비되지 않았다면 Backend도 그때는 기다려야 한다 [\[3\]](#ref-3).

`io_workers`는 이 작업을 맡는 프로세스 수이며 PostgreSQL 18의 기본값은 3이다. 연결마다 3개씩 생성되는 것이 아니라 여러 Backend가 공유하는 Worker 풀이다. Worker 수가 적으면 요청이 밀릴 수 있지만, 수를 늘리는 만큼 프로세스 실행과 스케줄링 비용도 고려해야 한다 [\[2\]](#ref-2), [\[3\]](#ref-3).

### I/O uring

io_uring 방식에서는 **Backend가 PostgreSQL의 I/O Worker를 거치지 않고 커널에 읽기 요청을 제출한다**. PostgreSQL 18 구현은 Backend별로 io_uring 인스턴스를 두며, SQ에 요청을 준비한 뒤 제출하고 CQ에서 완료 결과를 회수한다 [\[4\]](#ref-4).

<img class="mermaid-diagram" src="/assets/images/io-uring-epoll/uring.svg" alt="Backend가 SQ에 읽기 요청을 제출하고 CQ에서 결과를 회수하는 과정">

앞서 epoll과 비교한 차이가 여기서 드러난다. 읽을 준비가 됐다는 알림만 받는 것이 아니라, 지정한 버퍼로 데이터를 읽는 작업 자체를 요청한다. CQ에 들어오는 CQE는 데이터 본문이 아니라 읽은 바이트 수나 오류 같은 **작업의 완료 결과**이다. 실제 데이터는 요청할 때 지정한 버퍼에 들어간다 [\[4\]](#ref-4).

이 방식은 별도 PostgreSQL Worker로 작업을 넘기는 비용을 줄이고, 여러 요청을 모아 제출할 수 있다. 다만 PostgreSQL 18이 앞서 설명한 **SQPOLL을 사용하는 것은 아니다**. 구현에서는 `io_uring_submit()`으로 요청을 제출한다. 또한 PostgreSQL I/O Worker를 사용하지 않는다고 해서 커널 내부의 Worker 스레드까지 사용하지 않는다는 뜻은 아니다. Buffered I/O 요청의 일부는 커널 Worker에서 처리하도록 넘길 수 있다.

여기서 io_uring과 Direct I/O도 구분해야 한다. io_uring은 요청과 완료를 주고받는 인터페이스이고, Direct I/O는 OS Page Cache를 우회하는 파일 접근 방식이다. **io_uring을 선택한다고 Page Cache를 자동으로 우회하거나 데이터 복사가 사라지는 것은 아니다**. Buffered I/O에서는 Page Cache와 PostgreSQL 버퍼 사이의 복사 비용이 여전히 존재한다 [\[5\]](#ref-5).

### 왜 Worker가 기본값인가?

io_uring이 작업을 넘기는 비용을 줄일 수 있다면 왜 기본값은 Worker일까? 우선 두 방식은 사용할 수 있는 환경이 다르다. Worker는 PostgreSQL이 지원하는 모든 플랫폼과 빌드에서 사용할 수 있다. 반면 io_uring은 Linux 전용이며, PostgreSQL도 `--with-liburing` 또는 Meson의 `-Dliburing` 옵션으로 지원을 포함해 빌드되어 있어야 한다 [\[2\]](#ref-2), [\[5\]](#ref-5).

Linux에서 지원을 포함해 빌드했더라도 실행 환경의 정책을 확인해야 한다. 예를 들어 `kernel.io_uring_disabled` 설정은 io_uring 인스턴스 생성을 제한할 수 있다. 따라서 Linux라는 이유만으로 항상 사용할 수 있는 기능은 아니다 [\[6\]](#ref-6).

이 지원 조건들을 종합하면, **특정 커널 인터페이스나 선택적인 빌드 기능 없이 여러 환경에 공통으로 AIO를 제공할 수 있다는 점**이 Worker를 기본값으로 둔 배경이라고 이해할 수 있다 [\[3\]](#ref-3), [\[5\]](#ref-5).

성능도 io_uring이 항상 더 좋다고 단정할 수는 없다. PostgreSQL 소스는 Buffered I/O에서 Page Cache의 데이터를 복사하는 작업이 요청한 프로세스에 몰리면 Worker 방식보다 느려질 수 있다고 설명한다. 이 때문에 io_uring 구현도 일부 작업을 커널 Worker로 넘긴다. 실제 차이는 저장장치, 캐시 적중률, 동시 요청 수 등에 따라 달라지므로 사용할 환경에서 비교해야 한다 [\[4\]](#ref-4).

| 구분 | Worker | io_uring |
| --- | --- | --- |
| 요청 처리 경로 | PostgreSQL I/O Worker가 동기 I/O 수행 | Backend가 커널에 요청 제출 |
| 지원 환경 | PostgreSQL이 지원하는 모든 플랫폼 | io_uring을 지원하고 사용이 허용된 Linux |
| 추가 빌드 조건 | 별도 liburing 지원 불필요 | liburing 지원을 포함한 빌드 필요 |
| `io_workers`의 영향 | Worker 풀 크기를 결정 | 영향 없음 |

`io_method`는 서버 시작 시 결정되는 설정이므로 방식을 바꾸려면 재시작이 필요하다. `io_workers`는 `worker` 방식에서만 적용된다 [\[2\]](#ref-2).

## References

<a id="ref-1"></a>
\[1\] PostgreSQL Global Development Group, “Release 18,” *PostgreSQL 18 Documentation*. Accessed: Nov. 26, 2026. \[Online\]. Available: [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html).

<a id="ref-2"></a>
\[2\] PostgreSQL Global Development Group, “Resource Consumption,” *PostgreSQL 18 Documentation*. Accessed: Nov. 26, 2026. \[Online\]. Available: [I/O Configuration](https://www.postgresql.org/docs/18/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-IO).

<a id="ref-3"></a>
\[3\] PostgreSQL Global Development Group, “method_worker.c,” *PostgreSQL Source Code*, REL_18_STABLE. Accessed: Nov. 26, 2026. \[Online\]. Available: [Worker AIO Implementation](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/aio/method_worker.c).

<a id="ref-4"></a>
\[4\] PostgreSQL Global Development Group, “method_io_uring.c,” *PostgreSQL Source Code*, REL_18_STABLE. Accessed: Nov. 26, 2026. \[Online\]. Available: [io_uring AIO Implementation](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/aio/method_io_uring.c).

<a id="ref-5"></a>
\[5\] PostgreSQL Global Development Group, “Asynchronous & Direct IO,” *PostgreSQL Source Code*, REL_18_STABLE. Accessed: Nov. 26, 2026. \[Online\]. Available: [AIO Subsystem README](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/aio/README.md).

<a id="ref-6"></a>
\[6\] The Linux Kernel Development Community, “Documentation for /proc/sys/kernel/,” *The Linux Kernel Documentation*, ver. 6.17. Accessed: Nov. 26, 2026. \[Online\]. Available: [io_uring_disabled](https://kernel.org/doc/html/v6.17/admin-guide/sysctl/kernel.html#io-uring-disabled).
