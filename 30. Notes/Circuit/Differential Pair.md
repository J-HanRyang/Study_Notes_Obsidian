---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Differential Pair는 두 입력 전압의 차이를 두 가지 전류의 차이로 바꾸는 증폭기 입력 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/diffpair.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: I_TAIL 전류원의 화살표: Tail 전류의 양의 기준 방향.
<!-- diagram-reading:end -->

두 NMOS의 Source가 Tail current source에 함께 연결된다.
그림은 구조를 먼저 읽기 위한 저항 부하 예이며 Active load를 사용한 구성은 별도 구현이다.


# 3. 동작과 사용

## 차동 입력과 능동 부하

- 두 입력 트랜지스터가 공통 바이어스 전류를 나누어 갖는다.
- 입력 전압 차이가 생기면 한쪽 전류가 증가하고 반대쪽 전류가 감소한다.
- 두 입력이 함께 움직이는 공통 모드에서는 이상적으로 전류 차이가 변하지 않는다.
- 능동 부하는 높은 소신호 출력 저항을 제공하고 같은 전류 변화에서 더 큰 출력 전압 변화를 만든다.




<!-- visual-operation:start -->
## Tail 전류가 두 가지로 나뉜다

![[_Attachment/notes-diagrams/circuit-differential-pair-operation.svg|550]]

이상적인 Tail 전류원은 전체 전류를 거의 일정하게 유지한다. 차동 입력은 그 전류의 분배를 바꾸며, 저항 부하에서는 더 큰 전류가 흐르는 가지의 Drain 전압이 더 낮아진다.

전압 이득의 부호는 어느 Drain을 출력으로 선택하는지에 따라 달라진다. 두 입력을 함께 올리는 공통 모드 변화는 입력 차이 변화와 다르지만, 허용 입력 범위를 벗어나면 이상적인 전류 분배도 유지되지 않는다.
<!-- visual-operation:end -->

# 4. 예시

Tail current가 200 µA이고 좌우 소자가 대칭이면 같은 입력에서 각각 약 100 µA가 흐른다.
Vin+를 올리면 왼쪽 전류가 늘고 왼쪽 Drain 전압은 내려간다.
반대쪽 Drain 전압은 올라가므로 어느 출력을 읽는지에 따라 전압 이득 부호가 달라진다.



<!-- visual-example:start -->
## 예제를 읽는 순서

왼쪽 120 µA, 오른쪽 80 µA로 바뀌었다면 합은 200 µA다. 양쪽 저항이 10 kΩ이면 왼쪽 Drain은 대칭점보다 0.2 V 내려가고 오른쪽은 0.2 V 올라간다. 포화와 전압 여유가 유지된다는 가정이다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

입력 차이가 크면 전류가 한쪽으로 몰려 선형 증폭 근사가 깨진다.
공통 모드 입력 범위와 Tail current source의 Headroom도 필요하다.

# 6. 관련 노트

- [[30. Notes/Circuit/Current Mirror|Current Mirror]]
- [[30. Notes/Circuit/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Comparator|Comparator]]
- [[30. Notes/Circuit/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Differential amplifiers](https://wiki.analog.com/university/courses/electronics/text/chapter-12)
