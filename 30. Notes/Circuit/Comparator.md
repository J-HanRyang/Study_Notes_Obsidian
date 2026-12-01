---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Comparator는 두 입력 전압의 크기를 비교해 HIGH 또는 LOW 판정으로 바꾸는 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/comparator.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 삼각형은 비교기 기호다. Vin과 Vref를 비교하며 삼각형 자체가 전류 방향을 뜻하지 않는다.
<!-- diagram-reading:end -->

+ 입력에 Vin, − 입력에 Vref를 넣은 비반전 비교기다.
Vin>Vref이면 HIGH, Vin<Vref이면 LOW로 읽는 이상적인 극성을 표시했다.


# 3. 동작과 사용

## 임계값 판정

- 비교기는 두 입력의 전압 차이 부호에 따라 출력을 전환한다.
- 입력 오프셋은 실제 전환 전압을 이동시키고 전파 지연은 입력 교차와 출력 전환 사이에 시간차를 만든다.
- 윈도 비교기는 상한과 하한을 각각 비교해 전압이 허용 범위 안에 있는지 판정한다.




<!-- visual-operation:start -->
## 기준 전압을 넘는 순간

![[_Attachment/notes-diagrams/circuit-comparator-operation.svg|550]]

비반전 입력에 Vin, 반전 입력에 Vref를 넣는 예다. 위 줄은 아날로그 입력 자체가 아니라 두 전압의 대소 관계를 표시한다. Vin이 기준을 넘으면 출력 HIGH, 아래로 내려가면 LOW가 된다.

기준 근처에서 입력에 잡음이 있으면 짧은 출력 펄스가 반복될 수 있다. 이를 줄이려면 히스테리시스가 있는 비교기나 별도의 필터 조건이 필요한지 판단한다. 실제 출력에는 전파 지연이 있다.
<!-- visual-operation:end -->

# 4. 예시

Vref=1.2 V일 때 Vin을 1.1 V에서 1.3 V로 올리면 출력은 LOW에서 HIGH로 전환된다.
실제로는 Offset과 Propagation Delay 때문에 전환점과 시점이 이동한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

Vref가 1.2 V일 때 1.19 V와 1.21 V를 번갈아 넣는 경우와 1.0 V에서 1.4 V로 한 번 바꾸는 경우를 비교한다. 전자는 작은 잡음에도 판정이 흔들릴 수 있고 후자는 명확한 한 번의 교차다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

OP AMP를 개방 루프로 사용한 회로와 전용 Comparator는 속도·복귀·입력 범위 특성이 다르다.
출력이 Open-Drain인지 Push-Pull인지에 따라 풀업 필요 여부가 달라진다.

# 6. 관련 노트

- [[30. Notes/Circuit/Hysteresis|Hysteresis]]
- [[30. Notes/Circuit/OP AMP|OP AMP]]
- [[30. Notes/Circuit/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
