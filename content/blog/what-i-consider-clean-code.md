+++
title = '내가 생각하는 "깔끔한" 코드와 아키텍처'
slug = "what-i-consider-clean-code"
date = "2026-12-05T15:24:54+09:00"
draft = false
tags = ["oop", "architecture", "code-quality"]
+++

## 개요

일을하며 코드에 대한 기호는 생겼지만, 이를 정리하는 일은 잘 없었고 코드 리뷰 등에서나 이야기를 많이 했던 것 같다.
요즘은 반대로 이를 하네스로 관리하고 좋은 코드 패턴에 대해서 이야기를 많이 한다. 이 글은 현재 6년차로서 어떤 코드 패턴이 내 눈에 좋아 보이는지에 대한 정리이다. 
물론, 항상 이렇게 코드와 아키텍처를 설계하지 못할 때도 많지만, 좋은 이상점을 두는 것은 언제나 필요하다 생각한다.

## 코드

우선 객체 지향부터 이야기 해보자, 대부분의 내 주관은 조영호님의 오브젝트에서 많은 영향을 받았다. [\[1\]](#ref-1) 그래서 객체지향에 대해서 이야기 해보려고 한다.

### OOP, 책임이 전부다.

나는 OOP를 한 문장으로 압축하자면, 어떠한 문제를 풀기 위해 **협력을** 기반으로 객체들이 자신만의 책임들의 집합인 **역할을** 가지고 관리한다고 설명한다. 책임이란 무엇일까? 추상적인 설명으로는 각 객체가 온전히 도맡는 어떠한 동작성이다. 예시와 함께 살펴보자.

### 예시:마케팅 메시지 보내기

"마케팅 메시지를 보낸다."라는 비지니스 요구사항이 있다면, 그 마케팅 메세지를 보낼 때, 아래와 같은 요구사항이 필요하다.

- 메시지를 고객에게 보낸다.
- 메시지를 지금(혹은 예약된 시간에) 보낸다.
- 메시지를 작성한다.
- 메시지를 보내는 고객은 조건식 X를 만족하는 고객이다.

우리는 이러한 필요한 요구 형태가 있으면 이 요구형태를 특정 객체에 할당하고 맡도록 한다. 예를 들어, 마케팅 메시지 보내는 모든 동작은 Campaign 라는 객체가 우선적으로 담당한다. 그리고, 이러한 캠페인이 어떠한 메시지를 보내야 하는지에 대한 컨텐츠는 Message 가 담당할 것이다. 또한, 특정 고객 조건식 X를 만족하는 고객에 대해서는 Segment 라는 객체가 가장 잘 행할 것이다. 그리고 결국에 최종적으로 이를 고객에게 전달하는 것은 Sender 이다.

<figure>
<a href="/assets/images/clean-code/diagram-1-light.svg" target="_blank" rel="noopener">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/assets/images/clean-code/diagram-1-dark.svg">
<img src="/assets/images/clean-code/diagram-1-light.svg" alt="Campaign, Message, Segment, Sender의 마케팅 메시지 발송 협력" loading="lazy">
</picture>
</a>
</figure>

각 객체는 현재 자신이 알고 있는 정보를 기반으로 다른 객체들과 서로 **정해진 방식**(혹은 메서드)으로 소통하고 있다. 다만 객체 지향은 이것으로 끝나지 않는다. 객체 지향의 정수는 비지니스 요구의 변경에 있다. 만약 정책이 확장되어 예약 발송 시간이 고객의 시간대(Time zone)에 따라서 전송되어야 한다고 생각해보자.

이 계산을 위해서 우린 단순히 Sender 에게 이러한 책임을 모두 넣어줄 수도 있다. 하지만, 이런 경우 Sender 의 코드 변경이 매우 커지고, 확장성을 확보하기 어렵다. 해당 책임을 맡는 `DeliverySchedule`를 편입 시킨다. `Campaign`은 현지 예약 시각을 정하고, `Segment`는 대상 고객 목록을 넘긴다. `DeliverySchedule`은 각 고객의 시간대를 적용해 발송 시각을 계산한다. `Sender`는 그 결과와 `Message`가 넘긴 메시지 내용을 받아 예약하고, 해당 시각이 되면 발송한다.

<figure>
<a href="/assets/images/clean-code/diagram-2-light.svg" target="_blank" rel="noopener">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/assets/images/clean-code/diagram-2-dark.svg">
<img src="/assets/images/clean-code/diagram-2-light.svg" alt="DeliverySchedule을 포함한 고객별 예약 발송 협력" loading="lazy">
</picture>
</a>
</figure>

이러한 코드 작성 방식은 추후에 비지니스 요건이 바뀐다고 해도 견고하다. 주말 혹은 오후 10시 이후에는 다음 평일날 오전에 보낸다는 규칙을 넣는다고 생각해보자, 어디에 넣는 게 가장 적절하다고 생각하는가? 
DeliverySchedule 에 시간 규칙, 타임존 규칙, 그리고 보정된 날짜에 대한 규칙을 합성하여 가지고 있도록 할 거 같다. 또한 이 장점은 응집력과 결합도의 측면에서도 볼 수 있다. DeliverySchedule 객체 내부의 관련한 로직이 모여있어, 응집력을 높이고, 결합도가 낮아 해당 객체와 서로 소통하는 다른 객체들은 수정하지 않아도 된다. 

#### 코드로 톺아보기

첫 구매 쿠폰 캠페인이 있다고 해보자, 고객의 현지 시각으로 다음 날 오전 9시에 발송한다. 그날이 주말이면 월요일 오전 9시로 잡는다.

```java
interface DeliverySchedule {
    Instant sendAtFor(Customer customer, Instant runStartedAt);
}

interface DateRule {
    LocalDateTime resolve(LocalDate startDate);
}

interface ZoneRule {
    ZoneId resolve(Customer customer);
}

interface CalendarAdjustment {
    LocalDateTime apply(LocalDateTime planned);
}

record LocalDeliverySchedule(
    DateRule dateRule,
    ZoneRule zoneRule,
    CalendarAdjustment adjustment
) implements DeliverySchedule {

    @Override
    public Instant sendAtFor(Customer customer, Instant runStartedAt) {
        var zone = zoneRule.resolve(customer);
        var startDate = runStartedAt.atZone(zone).toLocalDate();
        var planned = dateRule.resolve(startDate);

        return adjustment.apply(planned).atZone(zone).toInstant();
    }
}

DeliverySchedule couponSchedule = new LocalDeliverySchedule(
    date -> date.plusDays(1).atTime(9, 0),
    Customer::timeZone,
    weekdaysOnly
);

// --- Sender.java ---
void schedule(Customer customer,
			  Message message,
              DeliverySchedule schedule,
              Instant runStartedAt) {
    var sendAt = schedule.sendAtFor(customer);
    queue.enqueue(customer.id(), message, sendAt);
}
// ------------------
```

`Sender`가 DeliverySchedule 에게 던지는 질문은 “이 고객에게 언제 보내?”이고, Sender 입장에서 DeliverySchedule 이 내부 구현이 정확이 어떻게 되어있는지 모른다.(알 필요도 없다.) DeliverySchedule 을 설명하기 위해서는 Date, Zone, CalendarAdjustment 등의 구성 규칙들에 따라서 결정되며 Sender 는 추상화에 기대어 서로 소통한다.

여기서 감이 좋은 독자들이라면, Date, Zone, CalendarAdjustment 이 합성의 형식으로 되어있다는 것이다. 이러한 선택에는 아래와 같은 이유가 있다.

1. 우선 첫번 째로는 여러 내부 정책이 상속을 하는 형식으로 된다면 수십가지가 넘는 패턴의 조합(Combination)을 구현해야 한다. 물론 데코레이터 등의 디자인 패턴을 써서 이를 줄일 수는 있겠지만, 여전히 복잡하다. (그리고 사실 불가능하다.)
2. 각 규칙들이 서로에게 영향을 줄 수 있다. 어떠한 ZonedRule 인지에 따라, 섬머타임을 적용시켜야 할 수도 있고, 주말이 아닐 수도 있다. 서로 의존적인 관계기에 디자인 패턴만으로 해결할 수 없는 부분이있다.
3. 나는 애초에 합성을 매우 선호한다. 물론, 둘 다 재사용 가능성 측면에서 높지만, 상속은 부모 객체와 강하게 결합되며 캡슐화를 위배한다. 물론, 다형성을 이용한 확장성에서는 강력하지만 결국 이와 소통하는 객체들은 합성의 측면으로 더 느슨하게 연결되어 있어야 한다.

## 아키텍처

아키텍처에 대한 개인적인 의견을 말해보려고 한다. 여기서 말하는 아키텍처는 DDD, Layered, Hexagonal 등 소프트웨어 개발 방법론을 말한다. 나는 우선 제미니님 [\[2\]](#ref-2)과 소프트웨어 아키텍처 The Hard Parts [\[3\]](#ref-3)의 영향을 가장 많이 받았다.

제일 중요한 기조는 어떤 것이든 상관 없고 나는 팀에서 선호하는 아키텍처를 따라가는 편이다. 이유는 아래와 같다.

1. 각 아키텍처는 그 팀에서 무엇을 집중하는지에 편향되어 있다고 생각한다. 난 이러한 규칙이 **실수를 예방하고 저점을 높이는** 방식이라 생각한다. DDD, Hexagoanl, OOP 모두 나에겐 그렇다.
	- Rust 나 Python 을 생각해보자. Rust 는 얼마나 제작자가 Segmentation Fault 에 데였는지 모르겠다. 또한 Python 제작자는 가독성 안좋은 코드에 얼마나 데인지 모르겠다. 결국 언어마다 집중하는 것이 있다. 각 기술이 집중하는 문제가 서로 다르다.
2. 예전에 어느 스타트업의 구글 출신들의 모노레포 vs 트위터 출신들의 MSA에 대한 담론을 들은 적이 있었는데, 전반적으로 스마트한 구글 출신들은 모노레포라는 거대한 코드 덩어리 속에서도 충분히 모든 걸 읽고 찾아낼 수 있었던 반면, 트위터 출신들은 분리하고 구조를 강제하는 것에서의 이점을 포기하지 않았다.
	- 이 이야기를 통해 배울 수 있는 교훈은 결국 모두 "사람"이 하는 일(이었다. 2년 전까지는)이라는 것이다. 팀에서 어떠한 특성의 사람이 많은지, 어떤 걸 더 선호하는지 혹은 리더가 어떠한 사람인지에 따라 아키텍처는 어떤 것이든 된다.
	- 나는 3년차까지 모놀리스, 레이어드 아키텍처에서도 견고하게 돌아가는 코드를 본 입장이다. 역시 팀 마다의 특색이다.
3. 그래서 나는 본질인 OOP를 가장 중요하게 여기고 그 이상은 팀에 성향과 문화를 따라간다. 협업할 때에는 거기에 DDD의 유비쿼터스 언어나, 소프트웨어 아키텍처의 응집력 결합도 등 필요한 도구들을 몇 가지 섞어서 일을 하는 것 같다.

### 그럼에도 선호하는 것은 DAG 형식의 아키텍처 구조

나는 단순히 DAG라고 부르는데 이것도 아마 각 소프트웨어 방법론 마다 부르는 이름이 있을 것이다. 아키텍처 구조에서 제일 중요한 영역이라 생각하는데, 예시는 아래와 같다.

- 마케팅 메시지로 돌아와 우리는 마케팅 메시지를 보내는 도메인에 대해 알아보았다.
- 하지만, 마케팅은 메시지를 보내고, 이를 실제로 도달하게하는 메시지의 **성과 측정** 영역이 남아있다.
- 또한, 성과 측정 외에도 실제 도달률을 보고 집계하여 **"정산"을** 진행해야 한다.
- 그리고, 이것들을 아우르는 고객들의 **"행동"(이벤트)가** 있다. 마케팅 메시지를 보고, 클릭하고 구매 전환하는 등의 동작성이 포함되어 있다.

우리는 "발송"이라는 도메인 외에도 정산과 집계가 남았다. 각 도메인은 서로 어떻게 연결되어 있을까?

<figure style="margin: 1.5rem 0; overflow-x: auto;">
<a href="/assets/images/clean-code/diagram-3-light.svg" target="_blank" rel="noopener">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/assets/images/clean-code/diagram-3-dark.svg">
<img style="max-width: none; width: 2200px;" src="/assets/images/clean-code/diagram-3-light.svg" alt="발송, 고객 행동, 성과 집계, 정산 도메인의 상세 구성과 데이터 전달" loading="lazy">
</picture>
</a>
</figure>

각 도메인을 하나의 정점으로 보자면, 아래와 같은 DAG 형식이 된다. 이렇게 각 도메인들이 하는 범위를 만들고 협력하도록 하는 것은 여전히 객체 지향 적이지만, 더 큰 시스템에서도 동일하게 통한다. 그리고 이러한 방식은 사실, DDD, Hexgonal, OOP, 레이어드 등 어떠한 아키텍처에도 통용될 수 있다고 믿는다. 그리고 이러한 흐름은 설명력이 높고 변경에도 견고하다.

<figure>
<a href="/assets/images/clean-code/diagram-4-light.svg" target="_blank" rel="noopener">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/assets/images/clean-code/diagram-4-dark.svg">
<img src="/assets/images/clean-code/diagram-4-light.svg" alt="발송과 고객 행동에서 성과 집계를 거쳐 정산으로 이어지는 DAG" loading="lazy">
</picture>
</a>
</figure>

### 그 외의 나에게 항상 참인 명제들

외에도 많은 설명이 필요 없이 나에게 항상 참인 명제들이 있다. 예를 들자면, 

- 단위 테스트가 작성이 어려운(priavte 함수를 테스트하려고 하거나, 매우 어렵게 Mockito 를 사용하는 경우) 보통 코드 스멜이다. 책임이나 객체 역할을 다시 고민해봐야 한다.
- 의존성은 적으면 적을 수록 좋다.
  - 패키지 import 구성 또한 깔끔한지도 중요하다.
- 어떤 문제를 해결 할 때, 가장 좋은 선택지는 보통 가장 단순한 선택지이다.
  

## 결론

오늘은 내가 어떠한 코드/아키텍처를 선호하고, 어떠한 방식으로 설계하는지에 대해서 적어보았다. 사실 아직 많이 부족하다고도 느낀다. 실제로 이상점이지 이렇게 짜는 게 완벽히 가능한 경우가 없기도 하다. 늘 트레이드 오프와 우리는 싸워야 하기에. 그래도 여전히 이상점으로서는 충분하다 느낀다.

이후로 10년차 20년차에는 코드를 안 볼 수도 있겠지만, 여전히 우리는 그 안에서 복잡도를 관리하기 위해 비슷한 무언가를 하고 있을 거라 믿는다. (직업이 사라지지 않는다면..)

## References

<a id="ref-1"></a>
[1] 조영호, *오브젝트: 코드로 이해하는 객체지향 설계*. 위키북스, 2019. [Online]. Available: <https://wikibook.co.kr/object/>. Accessed: Dec. 6, 2026.

<a id="ref-2"></a>
[2] G. Kim, "Gemini Kim," *Medium*. [Online]. Available: <https://geminikims.medium.com/>. Accessed: Dec. 6, 2026.

<a id="ref-3"></a>
[3] N. Ford, M. Richards, P. Sadalage, and Z. Dehghani, *Software Architecture: The Hard Parts*. O'Reilly Media, 2021. [Online]. Available: <https://www.oreilly.com/library/view/software-architecture-the/9781492086888/>. Accessed: Dec. 6, 2026.
