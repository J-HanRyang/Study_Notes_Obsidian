---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Current Mirror는 기준 가지에서 만든 바이어스 전압을 공유해 다른 가지에 비례 전류를 만드는 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/mirror.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 전류원 내부 화살표와 I_OUT의 ↓: 양의 전류 기준 방향. M1·M2의 Gate 공유는 배선이며 신호 전달 화살표가 아니다.
<!-- diagram-reading:end -->

M1의 Gate와 Drain을 묶은 Diode-connected 구조가 I_REF에 맞는 V_GS를 만든다.
M1과 M2의 Source와 Gate는 각각 공유하고 M2 Drain이 출력 전류를 Sink한다.


# 3. 동작과 사용

## 기준 전류 복제

- 기준 MOSFET의 드레인과 게이트를 연결해 기준 전류에 필요한 게이트 전압을 만든다.
- 두 소자의 게이트와 소스를 각각 공유하면 이상적인 출력 전류 비는 두 소자의 폭 대 길이 비율에 비례한다.
- 출력 전압이 너무 낮아 NMOS 출력 소자가 포화 영역을 벗어나면 전류 복제 오차가 커진다.




<!-- visual-operation:start -->
## 기준 전류가 출력 전류를 정하는 과정

![[_Attachment/notes-diagrams/circuit-current-mirror-operation.svg|550]]

기준 가지의 전류가 먼저 M1의 VGS를 정하고, M2는 같은 VGS를 받아 출력 전류를 만든다. 흐름도의 화살표는 전류 배선이 아니라 바이어스가 정해지는 인과 순서다.

출력 가지가 기준 전류를 끌어가는 배선은 아니다. 출력 전압이 충분해야 M2가 포화를 유지하며, 출력 전압에 대한 전류의 독립성도 실제로는 유한하다.
<!-- visual-operation:end -->

# 4. 예시

같은 공정·길이·온도에서 두 소자가 포화라고 가정한다.
M2의 W/L이 M1의 2배이고 I_REF=100 µA이면 이상적인 I_OUT≈200 µA다.



<!-- visual-example:start -->
## 예제를 읽는 순서

IREF=100 µA, M2의 W/L이 두 배인 경우 200 µA는 두 소자가 포화이고 매칭이 좋은 이상적 기대값이다. 출력 전압을 낮추면서 그 값이 유지되는 구간과 무너지는 구간을 구분해 본다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

출력 전압이 낮아 M2가 Triode로 들어가면 전류 복제가 깨진다.
채널 길이 변조와 Mismatch 때문에 실제 전류 비가 정확히 크기 비와 같지는 않다.

# 6. 관련 노트

- [[30. Notes/Circuit/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]
- [[30. Notes/Circuit/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Comparator|Comparator]]

# 7. 참고자료

- [ADI Current Mirror](https://wiki.analog.com/university/courses/electronics/text/chapter-11)
