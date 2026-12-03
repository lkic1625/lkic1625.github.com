+++
title = "S3의 11 nines 는 어떻게 나왔는가"
slug = "s3-eleven-nines"
date = "2026-12-03T16:46:27+09:00"
draft = false
tags = ["aws", "s3", "storage", "durability", "erasure-coding"]
+++

## 개요

AWS는 2010년 5월, 중복 저장을 줄인 저가 옵션인 RRS를 발표하면서 S3 Standard의 내구성을 처음 숫자로 공개했다. **99.999999999%**. 객체 하나가 1년 안에 영구적으로 손실될 확률로 바꿔 읽으면 <span class="math">$10^{-11}$</span> 이다. 당시 AWS는 객체 1만 개를 계속 보관한다면 장기 평균으로 1천만 년당 하나를 잃는 셈이라고 설명했다. [\[1\]](#ref-1)

내구성(durability)은 데이터가 남아 있을 확률이다. 가용성(availability)은 필요할 때 그 데이터에 접근할 수 있는지를 본다. S3 Standard의 가용성 설계 목표는 99.99%다. [\[2\]](#ref-2)

## 11 nines의 계산

복사본 하나가 망가져도 다른 복사본으로 다시 만들 수 있다. 문제는 **고장을 알아차리고 복구하기까지** 남은 복사본마저 잃는 경우다. AWS는 re:Invent에서 고장과 복구에 따른 상태 전이 그림을 공개했다. 장치 고장률과 감지·복구 속도를 모델에 넣고, 11 nines를 목표로 중복 저장 방식과 복구 시스템의 규모를 정한다. [\[3\]](#ref-3), [\[4\]](#ref-4), [\[5\]](#ref-5)

### 3중 복제 모델

같은 객체를 디스크 3개에 하나씩 저장한다고 하자. 디스크 고장은 서로 독립이고, 시간당 고장률은 일정하다고 둔다. 디스크의 연간 고장 확률(AFR)이 2%라면 고장률은 <span class="math">$\lambda = -\ln(1-0.02) \approx 0.0202\,\mathrm{yr}^{-1}$</span>이다. 첫 고장부터 감지와 복구 완료까지 <span class="math">$\tau=6/(365\times24)\,\mathrm{yr}$</span>가 걸리며, 그 안에 나머지 두 디스크도 모두 고장 나면 객체를 잃는다고 하자.

<div class="math" style="overflow-x: auto;">$$
\begin{aligned}
P_{\text{연간 손실}}
&amp;\approx \underbrace{(3\lambda \cdot 1\,\mathrm{yr})}_{\text{연간 첫 고장 횟수}}\\
&amp;\quad\times\underbrace{(1-e^{-\lambda\tau})^2}_{\text{복구 전에 나머지 두 개 고장}}\\
&amp;\approx 1.16 \times 10^{-11}
\end{aligned}
$$</div>

손실이 드물어서 연간 기대 손실 횟수를 1년 안에 잃을 확률로 근사했다. 복구 시간이 디스크 수명에 비해 짧으면 <span class="math">$1-e^{-\lambda\tau} \approx \lambda\tau$</span>다. 복구 시간을 6시간에서 3시간으로 줄이면, 그 사이에 디스크 두 개가 모두 고장 날 확률은 약 4분의 1이 된다.

### Erasure coding 모델

IBM Research의 Iliadis와 Venkatesan은 *Reliability Assessment of Erasure Coded Systems*에서 조각 배치와 복구 대역폭을 넣어 연간 기대 데이터 손실 비율(EAFDL)을 구했다. 논문의 식 (57)은 조각을 서로 겹치지 않는 고정 디스크 그룹에 배치하는 경우다. 원본 조각이 k개, 패리티 조각이 m개라면 한 그룹에 디스크 k+m개를 쓴다. 디스크에 저장된 양을 c, 복구에 할당한 대역폭을 b라고 두면 디스크 한 대의 복구 시간은 T=c/b다. [\[6\]](#ref-6)

<div class="math" style="overflow-x: auto;">$$
\mathrm{EAFDL} \approx
\binom{k+m}{k-1}
(\lambda \cdot 1\,\mathrm{yr})\,(\lambda T)^m
$$</div>

처음 한 조각을 잃은 뒤 m개가 더 사라지면 복원에 필요한 k개 중 하나가 모자란다. 조합 항의 k-1은 이때 남은 조각 수다. 논문은 복구가 진행되면서 이미 복원된 데이터가 위험 대상에서 빠지는 점도 계산에 반영한다. [\[6, Sec. III-C\]](#ref-6)

아래에서 쓰는 5+4 조각 수를 이 독립 고장 모델에 넣어 보자. 디스크의 AFR은 2%, 저장량은 16 TB, 복구 대역폭은 50 MB/s로 가정한다. 이때 T는 약 3.70일이고, 조합 항은 <span class="math">$\binom{9}{4}=126$</span>이다.

<div class="math" style="overflow-x: auto;">$$
\begin{aligned}
\mathrm{EAFDL}
&amp;\approx 126\times 0.0202\\
&amp;\quad\times\left(0.0202\times\frac{3.70}{365}\right)^4\\
&amp;\approx 4.5\times10^{-15}
\end{aligned}
$$</div>

같은 식에 목표 손실 비율 <span class="math">$10^{-11}$</span>을 넣어 T를 역산하면 약 **25.4일**이다. 이 값은 고정 배치와 독립 고장을 가정한 계산에서 나온다.

### 객체 손실과 장애 범위

S3의 11 nines는 객체 단위다. 같은 크기의 객체 각각이 코드워드 하나에 들어간 예에서는 연간 데이터 손실 비율을 연간 객체 손실 비율로 읽을 수 있다. 객체 하나가 여러 코드워드에 걸치면 그중 하나만 복구할 수 없어도 객체를 잃는다. Iliadis의 후속 논문은 이를 계산하기 위해 연간 기대 객체 손실 비율(EAFEL)을 제시한다. [\[1\]](#ref-1), [\[7\]](#ref-7)

실제 배치에서는 고장이 겹치는 방식도 중요하다. 아래 배치 예에서는 AZ 하나가 영구적으로 손실되면 조각 3개가 함께 사라진다. 그 상태에서는 남은 조각 중 두 개만 더 잃어도 원본을 잃는다. AWS는 AZ 전체 손실을 별도 시나리오로 검토한다. 공개 자료로는 계산 원리와 가정별 수치를 재현할 수 있고, S3 운영값을 검산하려면 실제 조각 배치, 장애의 동시 발생률, 복구 시간 분포가 필요하다. [\[3\]](#ref-3), [\[5\]](#ref-5), [\[6\]](#ref-6)

## S3 저장 방식

### Erasure coding

S3는 Reed–Solomon 같은 **erasure coding**을 사용한다. 원본을 k개의 데이터 조각(shard)으로 나눈 뒤, 데이터 조각을 재료로 m개의 패리티 조각을 계산한다. 총 k+m개 중 온전한 조각이 아무 조합으로든 k개 있으면 원본을 복원할 수 있다. [\[8\]](#ref-8)

AWS의 re:Invent 발표에서는 데이터 5개와 패리티 4개로 총 9개 조각을 만드는 예를 든다. 조각 4개까지 유실돼도 복원할 수 있다. 원본 하나 분량인 데이터 조각 5개에 같은 크기의 패리티 4개를 더하므로, 조각에 필요한 공간은 원본의 9/5 = 1.8배다. 원본을 통째로 세 벌 저장하면 3배가 든다. 5+4는 발표에서 설명에 사용한 구성이다. [\[9, pp. 40–43\]](#ref-9)

### 가용 영역 배치

같은 전원이나 랙을 공유하는 디스크는 한꺼번에 고장 날 수 있다. S3 Standard는 한 리전의 최소 3개 가용 영역(AZ)에 데이터를 분산한다. 조각을 놓을 장치를 고를 때도 같은 장애의 영향을 받는 곳에 너무 많은 조각이 몰리지 않도록 제한한다. [\[2\]](#ref-2), [\[3\]](#ref-3), [\[9, pp. 46–47\]](#ref-9)

앞의 9개 조각을 AZ 3곳에 3개씩 나누면 다음과 같다. `D`는 데이터, `P`는 패리티 조각이다.

| AZ | 조각 |
| --- | --- |
| A | `D1`, `D2`, `D3` |
| B | `D4`, `D5`, `P1` |
| C | `P2`, `P3`, `P4` |

AZ A 전체가 사라져도 B와 C에 조각 6개가 남는다. 그중 5개로 `D1`~`D3`을 재구성할 수 있다. S3 One Zone-IA는 장치·서버·랙 고장에 대비해 단일 AZ 안에서 중복 저장한다. 해당 AZ 전체가 영구적으로 손실되면 객체도 잃을 수 있다. [\[3\]](#ref-3), [\[9, pp. 42–43\]](#ref-9)

### 무결성 검사와 복구

S3의 메타데이터 계층은 객체 요청을 조각 ID에 연결한다. 저장 노드의 **ShardStore**는 조각 ID를 받아 해당 데이터를 디스크에 쓰거나 읽는다. 업로드할 때 S3는 들어온 데이터와 저장된 데이터의 무결성을 검사하고, 필요한 중복 저장까지 확인한 뒤 성공을 반환한다. [\[3\]](#ref-3), [\[9, pp. 9–10\]](#ref-9), [\[10, Sec. 2.1\]](#ref-10)

저장 후에는 백그라운드에서 체크섬을 주기적으로 검사한다. 디스크가 고장 나거나 검사 중 손상이 발견되면, 남은 정상 조각에서 필요한 데이터를 재구성해 정상 장치에 기록한다. 원본을 읽을 수 있는 상태에서도 잃은 조각을 다시 채워야 다음 고장을 견딜 수 있다. [\[2\]](#ref-2), [\[3\]](#ref-3), [\[4\]](#ref-4)

## References

<a id="ref-1"></a>
[1] J. Barr, "New: Amazon S3 Reduced Redundancy Storage (RRS)," *AWS News Blog*, May 18, 2010. [Online]. Available: <https://aws.amazon.com/blogs/aws/new-amazon-s3-reduced-redundancy-storage-rrs/>. Accessed: Dec. 3, 2026.

<a id="ref-2"></a>
[2] Amazon Web Services, "Data protection in Amazon S3," *Amazon S3 User Guide*. [Online]. Available: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html>. Accessed: Dec. 3, 2026.

<a id="ref-3"></a>
[3] Amazon Web Services, "Amazon S3 FAQs," sec. "Durability & Data Protection." [Online]. Available: <https://aws.amazon.com/s3/faqs/#durability-data-protection--1rsfeuh>. Accessed: Dec. 3, 2026.

<a id="ref-4"></a>
[4] S. Stormacq, "Twenty years of Amazon S3 and building what's next," *AWS News Blog*, 2026. [Online]. Available: <https://aws.amazon.com/blogs/aws/twenty-years-of-amazon-s3-and-building-whats-next/>. Accessed: Dec. 3, 2026.

<a id="ref-5"></a>
[5] I. Mc Garry and R. Wilson, "Beyond 11 9s of durability: Data protection with Amazon S3," *AWS re:Invent*, STG339, presentation slides, 2024. [Online]. Available: <https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/events/approved/reinvent-2025/reinvent/2024/slides/stg/STG339_Beyond-11-9s-of-durability-Data-protection-with-Amazon-S3.pdf>. Accessed: Dec. 3, 2026.

<a id="ref-6"></a>
[6] I. Iliadis and V. Venkatesan, "Reliability Assessment of Erasure Coded Systems," in *Proc. Tenth Int. Conf. Communication Theory, Reliability, and Quality of Service (CTRQ)*, 2017, pp. 41–50. [Online]. Available: <https://personales.upv.es/thinkmind/dl/conferences/ctrq/ctrq_2017/ctrq_2017_5_10_70004.pdf>. Accessed: Dec. 3, 2026.

<a id="ref-7"></a>
[7] I. Iliadis, "Expected Annual Fraction of Entity Loss as a Metric for Data Storage Durability," in *Proc. Sixteenth Int. Conf. Communication Theory, Reliability, and Quality of Service (CTRQ)*, 2023. [Online]. Available: <https://research.ibm.com/publications/expected-annual-fraction-of-entity-loss-as-a-metric-for-data-storage-durability>. Accessed: Dec. 3, 2026.

<a id="ref-8"></a>
[8] A. Warfield, "Building and Operating a Pretty Big Storage System Called S3," *Warfield Notes*, Jul. 27, 2023. [Online]. Available: <https://warfieldnotes.com/posts/building-and-operating-a-pretty-big-storage-system/>. Accessed: Dec. 3, 2026.

<a id="ref-9"></a>
[9] S. Markle and J. Bornholt, "Dive deep on Amazon S3," *AWS re:Invent*, STG302, presentation slides, 2024. [Online]. Available: <https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/events/approved/reinvent-2025/reinvent/2024/slides/stg/STG302_Dive-deep-on-Amazon-S3.pdf#page=40>. Accessed: Dec. 3, 2026.

<a id="ref-10"></a>
[10] J. Bornholt et al., "Using Lightweight Formal Methods to Validate a Key-Value Storage Node in Amazon S3," in *Proc. ACM SIGOPS 28th Symp. Operating Systems Principles (SOSP)*, 2021. [Online]. Available: <https://www.amazon.science/publications/using-lightweight-formal-methods-to-validate-a-key-value-storage-node-in-amazon-s3>. Accessed: Dec. 3, 2026.
