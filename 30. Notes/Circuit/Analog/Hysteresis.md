---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Hysteresis는 입력이 상승할 때와 하강할 때 다른 전환 문턱을 사용해 이전 상태를 유지하는 특성이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/hysteresis.svg|1100]]

상승 문턱 V_H와 하강 문턱 V_L 사이에서는 직전 상태를 유지한다.
그림의 HIGH 출력은 상한을 넘으면 주장되고 하한 아래에서 해제되는 판정 예다.

# 3. 동작과 사용

## 상승 문턱과 하강 문턱

- 슈미트 트리거는 입력이 올라갈 때와 내려갈 때 서로 다른 문턱에서 전환한다.
- 두 문턱 사이에서는 직전 출력 상태를 유지해 작은 잡음에 의한 반복 전환을 줄인다.
- 디글리치는 조건이 일정 시간 지속됐는지를 검사하므로 전압 문턱과 별도로 검증한다.
- 보호 회로를 검증할 때는 상한 통과, 문턱 사이 복귀, 하한 통과 순으로 입력을 바꿔 상태 유지와 해제를 확인한다.

# 4. 예시

V_H=1.2 V, V_L=1.0 V이면 입력이 1.3 V까지 오른 뒤 1.1 V로 내려와도 출력은 HIGH다.
0.9 V로 내려가야 LOW로 바뀐다.

# 5. 헷갈리는 점

Hysteresis는 전압 문턱의 차이고 Debounce·Deglitch는 지속 시간 조건이다.
둘을 함께 적용할 수도 있다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/Comparator|Comparator]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
