+++
title = "동시성 환경에서의 복잡 미묘한 문제들"
slug = "concurrency-memory-ordering-reclamation"
date = "2026-11-19T17:04:04+09:00"
draft = false
tags = ["os", "concurrency", "rust", "memory", "memory-ordering"]
+++

## 메모리 접근 순서와 객체 수명

동시성 코드를 작성할 때는 여러 스레드가 같은 데이터를 동시에 바꾸지 못하도록 락을 사용한다. 락을 직접 구현하거나 락 없이 공유 자료구조를 다룬다면, 메모리 접근 순서와 객체의 수명도 확인해야 한다.

한 스레드가 데이터를 저장한 뒤 준비 상태를 알렸어도, 다른 스레드가 두 변경을 같은 순서로 관찰한다는 보장은 없다. 공유 자료구조에서 노드를 제거했어도, 다른 스레드는 이미 읽어둔 주소로 그 노드에 접근할 수 있다.

이 글은 KAIST CS431 강의 자료를 바탕으로 두 문제를 살펴본다. [\[1\]](#ref-1)

## 메모리 접근 순서

컴파일러는 프로그램이 따라야 할 메모리 모델 안에서 명령어와 메모리 접근 순서를 바꿀 수 있다. CPU가 메모리 접근을 처리하는 방식도 다른 코어에서 관찰하는 순서에 영향을 준다. 소스 코드의 줄 순서만으로 스레드 사이의 실행 순서를 판단할 수 없는 이유다.

다음 예제에서 `DATA`와 `READY`는 원자 변수다. 초기값은 각각 `0`과 `false`이며, 생산자는 한 번만 값을 저장한다. 두 코드 구간은 서로 다른 스레드에서 실행한다.

```rust
use std::sync::atomic::{AtomicBool, AtomicUsize};
use std::sync::atomic::Ordering::Relaxed;

static DATA: AtomicUsize = AtomicUsize::new(0);
static READY: AtomicBool = AtomicBool::new(false);

// 생산자 A
DATA.store(42, Relaxed);
READY.store(true, Relaxed);

// 소비자 B
let ready = READY.load(Relaxed);
let value = DATA.load(Relaxed);

if ready {
	println!("{value}");
}
```

`Relaxed`는 각 원자 연산의 원자성을 보장한다. 하지만 `READY`와 `DATA` 사이의 게시 순서를 보장하지는 않는다. 소비자가 `READY`에서 `true`를 읽고도 `DATA`에서 `0`을 읽는 결과가 허용된다. 특정 컴파일러가 실제로 두 명령을 바꾸었는지와 별개로, 이 코드에는 그 결과를 막는 동기화가 없다. [\[2\]](#ref-2)

### 기계어 순서가 같아도 관찰 순서는 달라진다

CPU는 쓰기를 store buffer에 보관한 상태에서 다음 명령을 처리할 수 있다. 그 쓰기가 다른 코어에 보이기 전에 뒤따르는 읽기를 수행하면, 두 코어가 서로의 쓰기를 놓칠 수 있다.

다음 예제에서 `x`와 `y`는 모두 `0`으로 초기화한 원자 변수다. 코어 A와 B가 각 구간을 실행했을 때 `a == 0`과 `b == 0`이 함께 나오는 실행이 가능하다.

```rust
use std::sync::atomic::AtomicUsize;
use std::sync::atomic::Ordering::Relaxed;

let x = AtomicUsize::new(0);
let y = AtomicUsize::new(0);

// 코어 A
x.store(1, Relaxed);
let a = y.load(Relaxed);

// 코어 B
y.store(1, Relaxed);
let b = x.load(Relaxed);
```

아래 표는 store buffer로 이 결과를 설명한 실행 순서다. 실제 하드웨어의 모든 메모리 접근을 이 표처럼 처리한다는 뜻은 아니다.

| 순서 | 코어 A | 코어 B |
| --- | --- | --- |
| 1 | `x = 1`을 A의 store buffer에 넣는다. | |
| 2 | | `y = 1`을 B의 store buffer에 넣는다. |
| 3 | B의 쓰기가 아직 보이지 않아 `y`에서 `0`을 읽는다. | |
| 4 | | A의 쓰기가 아직 보이지 않아 `x`에서 `0`을 읽는다. |
| 5 | `x = 1`이 다른 코어에도 보인다. | `y = 1`이 다른 코어에도 보인다. |

### `Relaxed`는 다른 변수의 접근 순서를 보장하지 않는다

Rust의 `Ordering`은 원자 연산이 다른 메모리 접근과 어떤 순서 관계를 맺는지 정한다. `Relaxed`는 해당 연산의 원자성이면 충분한 곳에 쓸 수 있다. 준비 상태를 알리거나 락을 획득하면서 다른 데이터의 변경까지 전달하려면 추가 순서 보장이 필요하다. [\[2\]](#ref-2)

### `Release`와 `Acquire`로 데이터를 게시한다

첫 예제에서 생산자의 `READY.store()`를 `Release`로 바꾸고, 소비자의 `READY.load()`를 `Acquire`로 바꾸면 게시 관계를 만들 수 있다.

```rust
use std::sync::atomic::Ordering::{Acquire, Relaxed, Release};

// 생산자 A
DATA.store(42, Relaxed);
READY.store(true, Release);

// 소비자 B
if READY.load(Acquire) {
	let value = DATA.load(Relaxed);
	println!("{value}"); // 42
}
```

소비자가 생산자의 `Release` 저장이 쓴 `true`를 읽으면, 그보다 앞선 `DATA.store(42, Relaxed)`도 동기화 대상이 된다. 따라서 `if` 안에서 `DATA`를 읽으면 `42`가 나온다. 이 설명은 앞과 같이 생산자가 한 번만 게시하고 다른 쓰기는 없는 예제를 전제로 한다. `Acquire`를 사용했다는 사실만으로 임의의 스레드와 동기화되는 것은 아니다. [\[2\]](#ref-2)

### 락을 넘겨받을 때도 같은 관계가 필요하다

다음은 `false`로 초기화한 `AtomicBool`인 `LOCKED`로 락을 획득하고 해제하는 부분이다. 공유 데이터를 담는 타입과 안전한 접근 인터페이스는 생략했다.

```rust
use std::sync::atomic::Ordering::{Acquire, Relaxed, Release};

while LOCKED
	.compare_exchange_weak(false, true, Acquire, Relaxed)
	.is_err()
{
	std::hint::spin_loop();
}

// 락으로 보호된 데이터에 접근한다.
LOCKED.store(false, Release);
```

성공한 비교 후 교환 연산은 `Acquire`를 사용한다. 이전 소유자가 `Release`로 락을 풀었다면, 새 소유자는 그 이전 임계 구역의 변경을 볼 수 있다. 실패한 경우에는 보호된 데이터에 접근하지 않고 다시 시도하므로 `Relaxed`로 충분하다. 해제할 때의 `Release`는 이번 임계 구역의 변경을 다음 소유자에게 전달한다. [\[2\]](#ref-2)

### `AcqRel`과 `SeqCst`의 보장

`AcqRel`은 하나의 읽기·수정·쓰기 연산에서 읽기에는 `Acquire`, 쓰기에는 `Release` 보장을 적용한다.

`SeqCst`는 연산 종류에 맞는 `Acquire`와 `Release` 보장에 더해, 모든 `SeqCst` 연산이 하나의 전체 순서에 놓이도록 요구한다. 다른 순서로 수행한 연산까지 모두 그 전체 순서에 포함되는 것은 아니다. [\[2\]](#ref-2)

## 제거한 노드를 언제 해제할 수 있을까?

안전한 메모리 회수, 즉 safe memory reclamation은 공유 자료구조에서 제거한 노드를 언제 해제해도 되는지 다룬다.

연결 리스트에서 T1이 노드의 주소를 읽어둔 직후, T2가 그 노드를 리스트에서 제거했다고 하자. 리스트에서 새로 탐색하는 스레드는 그 노드를 찾지 못한다. 하지만 T1은 이미 읽어둔 주소로 접근할 수 있다. T2가 바로 메모리를 해제하면 T1에서 use-after-free가 발생한다.

이 때문에 노드의 제거와 메모리 해제를 구분한다. `unlink`는 공유 자료구조에서 노드를 분리하는 작업이다. `retire`는 그 노드를 회수 후보로 등록하는 작업이며, `reclaim`은 더 이상 접근하는 독자가 없을 때 메모리를 해제하는 작업이다.

Hazard pointer와 epoch-based reclamation은 기존 독자의 접근이 끝날 때까지 회수를 미룬다. 차이는 독자가 무엇을 보호 중인지 알리는 방법에 있다.

### Hazard pointer는 접근할 노드를 게시한다

읽는 스레드는 접근하려는 노드의 포인터를 자신의 hazard 슬롯에 게시한다. 회수하는 스레드는 슬롯을 검사하고, 회수 후보 중 어느 슬롯에도 게시되지 않은 노드를 해제한다. 읽는 스레드는 게시 후에도 그 포인터를 사용해도 되는지 검증해야 한다. [\[3\]](#ref-3), [\[4\]](#ref-4)

<img src="/assets/images/concurrency-memory-ordering-reclamation/smr-hazard-pointer.png" alt="Hazard pointer로 보호 중인 노드의 회수를 미루는 과정" width="820" loading="lazy">

*Hazard pointer의 보호와 회수 과정. 강지훈의 발표 자료, 슬라이드 5. [\[5\]](#ref-5)*

그림에서 T2가 `b`를 제거하고 `retire(b)`를 호출해도, T1이 `b`를 보호하고 있으면 T3의 `collect()`는 회수를 미룬다. T1이 `unprotect(b)`로 보호를 끝낸 뒤에는 후속 스캔에서 회수할 수 있다.

다음 C++ 예제에서는 읽는 스레드 T1과 교체하는 스레드 T2가 하나씩 있다. `Config`는 게시한 뒤 수정하지 않는다. T1만 `hazard`에 값을 쓰고, T2만 `retired`를 관리하며 `collect()`를 호출한다. 종료 시 남은 객체를 정리하는 코드는 생략했다.

```cpp
#include <atomic>
#include <vector>

struct Config {
	int limit;
};

std::atomic<Config*> current{new Config{100}};
std::atomic<Config*> hazard{nullptr};
std::vector<Config*> retired;

// T1에서 호출한다.
int read_limit() {
	Config* p;
	do {
		p = current.load();
		hazard.store(p);
	} while (current.load() != p);

	int value = p->limit;
	hazard.store(nullptr);
	return value;
}

// T2에서 호출한다.
void collect() {
	Config* protected_ptr = hazard.load();

	for (auto it = retired.begin(); it != retired.end(); ) {
		if (*it == protected_ptr) {
			++it;
		} else {
			Config* node = *it;
			it = retired.erase(it);
			delete node;
		}
	}
}

// T2에서 호출한다.
void replace_limit(int new_limit) {
	Config* old = current.exchange(new Config{new_limit});
	retired.push_back(old);

	if (retired.size() >= 2) {
		collect();
	}
}
```

T1이 `current`를 처음 읽은 직후 멈추면, T2는 `current`를 교체한 뒤 빈 hazard 슬롯을 보고 이전 노드를 해제할 수 있다. 따라서 T1은 `p`를 슬롯에 게시하고 `current`를 다시 읽는다. 두 값이 다르면 `p->limit`에 접근하기 전에 다시 시도한다.

반대로 T1이 검증을 마친 뒤 T2가 노드를 교체하면, T2는 슬롯에 게시된 `p`를 보고 회수를 미룬다. T1이 슬롯을 비운 뒤라면 이미 `p->limit`을 읽은 상태다. 게시와 재검증은 이 두 실행 순서를 구분하는 데 필요하다. [\[3\]](#ref-3)

C++ 원자 연산은 순서를 지정하지 않으면 `std::memory_order_seq_cst`를 사용한다. 위 코드도 모든 원자 연산에 그 순서를 사용한다. 저장을 `Release`, 읽기를 `Acquire`로 바꾸는 것만으로 같은 보장을 얻을 수는 없다. T1은 교체 전의 `current`를 읽고, T2는 게시 전의 빈 `hazard`를 읽는 실행이 허용되기 때문이다. 서로의 쓰기를 읽지 않았으므로 두 연산 사이에 동기화가 생기지 않는다. [\[3\]](#ref-3)

### 포인터마다 보호하고 검증하는 비용

한 스레드가 노드를 오래 읽더라도 hazard pointer는 그 스레드가 게시한 노드의 회수만 미룬다. 대신 연결 리스트를 순회할 때는 새 노드에 접근할 때마다 포인터를 게시하고 검증해야 한다. [\[4\]](#ref-4)

<img src="/assets/images/concurrency-memory-ordering-reclamation/smr-hazard-pointer-drawbacks.png" alt="노드별 hazard pointer 보호 비용과 chained retirement 문제" width="820" loading="lazy">

*노드별 보호 비용과 연결된 노드를 함께 제거할 때의 문제. 발표 자료의 슬라이드 7. [\[5\]](#ref-5)*

T1이 `b0`를 보호한 상태에서 T2가 `b0`와 `b1`을 함께 제거하면, 아직 보호되지 않은 `b1`은 먼저 회수될 수 있다. 이때 `b0.next`에는 해제된 `b1`의 주소가 남아 있을 수 있다. `b0.next`를 다시 읽어 같은 주소가 나왔다는 사실만으로는 `b1`에 접근해도 되는지 알 수 없다.

그림의 chained retirement는 이렇게 연결된 노드를 함께 회수 후보로 등록하는 경우다. `b0`를 보호했다는 사실이 `b1`까지 보호하지는 않으므로, 자료구조의 탐색 방식에도 그 차이를 반영해야 한다. [\[5\]](#ref-5)

### Epoch-based reclamation은 접근 구간을 보호한다

Epoch-based reclamation을 줄여 EBR이라고 한다. EBR에서 epoch는 회수 시점을 구분하는 세대 번호다. 스레드는 공유 포인터를 읽기 전에 접근 구간에 진입했다고 알리고, 읽어둔 포인터를 다 사용한 뒤 구간을 끝낸다. Crossbeam은 이 동작을 `pin`과 `unpin`이라고 부른다. [\[6\]](#ref-6), [\[7\]](#ref-7)

<img src="/assets/images/concurrency-memory-ordering-reclamation/smr-ebr-protection.png" alt="EBR 접근 구간 동안 연결된 노드의 회수를 미루는 과정" width="820" loading="lazy">

*접근 구간이 끝날 때까지 노드 회수를 미루는 EBR. 발표 자료의 슬라이드 8. [\[5\]](#ref-5)*

그림에서 T1은 `set_active()`로 접근 구간에 들어간다. T2가 `b0`와 `b1`을 함께 제거하더라도, T1이 잡아둔 포인터를 따라 두 노드를 읽을 수 있도록 회수를 미룬다. 한 번 접근 구간에 진입하면 순회 중에 노드가 바뀔 때마다 hazard 슬롯을 갱신할 필요가 없다.

### 전역 epoch가 두 번 바뀌는 이유

기본적인 EBR에서는 현재 활성 상태인 스레드들이 모두 현재 전역 epoch에 속해 있으면 다음 epoch로 진행할 수 있다. 전역 epoch <span class="math">$e$</span>에서 노드를 제거하고 회수를 등록했다고 하자. 한 번의 전진만으로는 기존 독자가 모두 끝났다고 판단할 수 없다. [\[6\]](#ref-6), [\[8\]](#ref-8)

1. T1이 epoch <span class="math">$e$</span>에서 접근 구간에 들어가 노드를 읽는다. T2는 같은 전역 epoch에서 그 노드를 제거하고 회수 후보로 등록한다.
2. 전역 epoch가 <span class="math">$e+1$</span>로 바뀌어도 T1은 여전히 <span class="math">$e$</span>의 접근 구간에서 노드를 읽고 있을 수 있다.
3. T1처럼 <span class="math">$e$</span>에 남아 있는 스레드가 접근 구간을 끝내야 <span class="math">$e+2$</span>로 진행할 수 있다. 그때는 노드를 제거하기 전에 읽어둔 독자가 모두 해당 구간을 끝냈으므로 회수가 가능하다.

이 설명에서는 회수 후보에 기록한 값이 전역 epoch라는 점이 중요하다. 로컬 epoch를 기록하는 알고리즘은 별도의 규칙이 필요하다.

### 슬라이드의 `e + 3`과 Crossbeam의 `e + 2`

<img src="/assets/images/concurrency-memory-ordering-reclamation/smr-epoch-consensus.png" alt="로컬 epoch와 겹치는 접근 구간을 기준으로 e + 3에서 회수하는 과정" width="820" loading="lazy">

*로컬 epoch를 기준으로 회수 시점을 판단하는 규칙. 발표 자료의 슬라이드 9. [\[5\]](#ref-5)*

그림의 `retire(b)@e`에서 <span class="math">$e$</span>는 T1이 접근 구간에 들어갈 때 기록한 로컬 epoch다. 이 알고리즘에서는 동시에 활성 상태인 구간의 epoch가 최대 1만큼만 차이 난다.

T1이 <span class="math">$e$</span>에 머무는 동안 T2와 T3는 <span class="math">$e+1$</span>의 접근 구간에서 `b`를 읽을 수 있다. 따라서 <span class="math">$e+2$</span>에 들어간 스레드는 <span class="math">$e+1$</span>의 독자가 끝났다고 판단할 수 없다. <span class="math">$e+3$</span>에 들어가면 이 규칙에 따라 <span class="math">$e+1$</span>의 접근 구간은 모두 끝난 상태여야 한다. 그때 `b`를 회수할 수 있다. [\[5\]](#ref-5), [\[9\]](#ref-9)

Crossbeam의 구현은 다른 기준을 사용한다. 회수할 항목을 묶어 전역 큐에 넣을 때 `SeqCst` fence를 수행한 뒤 전역 epoch를 읽어 기록한다. 기록한 값에서 두 세대가 지난 묶음은 회수할 수 있다. 로컬 epoch를 기록하는 슬라이드의 규칙과 숫자만 비교하면 안 되는 이유다. [\[8\]](#ref-8), [\[10\]](#ref-10)

Rust에서는 `pin()`으로 얻은 `Guard`를 접근 구간 동안 유지한다. 공유 자료구조에서 제거한 노드의 해제는 `defer_destroy()`로 미룬다. [\[7\]](#ref-7)

한 스레드가 pin한 상태로 오래 멈추면 epoch의 추가 전진이 막힌다. 그동안 같은 회수 영역에서 새로 제거한 노드가 계속 쌓일 수 있다. Hazard pointer가 게시된 개별 노드를 보호하는 데 비해, EBR은 접근 구간 전체를 보호하므로 멈춘 독자가 회수에 미치는 범위도 넓다. [\[6\]](#ref-6), [\[8\]](#ref-8)

## References

<a id="ref-1"></a>
[1] KAIST Concurrency and Parallelism Laboratory, "CS431: Concurrent Programming," *Course Repository*. [Online]. Available: <https://github.com/kaist-cp/cs431>. Accessed: Dec. 3, 2026.

<a id="ref-2"></a>
[2] The Rust Project Developers, "Ordering," *Rust Standard Library Documentation*. [Online]. Available: <https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html>. Accessed: Dec. 3, 2026.

<a id="ref-3"></a>
[3] KAIST Concurrency and Parallelism Laboratory, "Hazard pointers," *CS431 Homework*. [Online]. Available: <https://github.com/kaist-cp/cs431/blob/main/homework/doc/hazard_pointer.md>. Accessed: Dec. 3, 2026.

<a id="ref-4"></a>
[4] M. M. Michael, "Hazard pointers: Safe memory reclamation for lock-free objects," *IEEE Transactions on Parallel and Distributed Systems*, 2004. [Online]. Available: <https://research.ibm.com/publications/hazard-pointers-safe-memory-reclamation-for-lock-free-objects>. Accessed: Dec. 3, 2026.

<a id="ref-5"></a>
[5] J. Kang, "When is it safe to free memory in concurrent programming?" *KAIST Software Graduate Program*, presentation slides, Nov. 26, 2020, slides 5, 7, 8, and 9. [Online]. Available: <https://software.kaist.ac.kr/wp-content/uploads/2020/11/colloquium-sw.pdf>. Accessed: Dec. 3, 2026.

<a id="ref-6"></a>
[6] K. Fraser, "Practical lock-freedom," University of Cambridge, Computer Laboratory, Tech. Rep. UCAM-CL-TR-579, Feb. 2004, sec. 5.2.3. [Online]. Available: <https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.pdf>. Accessed: Dec. 3, 2026.

<a id="ref-7"></a>
[7] Crossbeam Developers, "Guard::defer_destroy," *crossbeam-epoch Documentation*. [Online]. Available: <https://docs.rs/crossbeam-epoch/latest/crossbeam_epoch/struct.Guard.html#method.defer_destroy>. Accessed: Dec. 3, 2026.

<a id="ref-8"></a>
[8] Crossbeam Developers, "internal.rs," *Crossbeam Source Code*. [Online]. Available: <https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-epoch/src/internal.rs>. Accessed: Dec. 3, 2026.

<a id="ref-9"></a>
[9] KAIST CS431 Contributors, "epoch + 3 or epoch + 2?" *CS431*, issue no. 597, Mar. 2022. [Online]. Available: <https://github.com/kaist-cp/cs431/issues/597>. Accessed: Dec. 3, 2026.

<a id="ref-10"></a>
[10] Crossbeam Contributors, "Relaxed Memory," *Crossbeam RFCs*, 2017. [Online]. Available: <https://github.com/crossbeam-rs/rfcs/blob/master/text/2017-07-23-relaxed-memory.md>. Accessed: Dec. 3, 2026.
