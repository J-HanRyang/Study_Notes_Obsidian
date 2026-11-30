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

![[_Attachment/notes-diagrams/mirror.svg|1100]]

M1의 Gate와 Drain을 묶은 Diode-connected 구조가 I_REF에 맞는 V_GS를 만든다.
M1과 M2의 Source와 Gate는 각각 공유하고 M2 Drain이 출력 전류를 Sink한다.

# 3. 동작과 사용

## 기준 전류 복제

- 기준 MOSFET의 드레인과 게이트를 연결해 기준 전류에 필요한 게이트 전압을 만든다.
- 두 소자의 게이트와 소스를 각각 공유하면 이상적인 출력 전류 비는 두 소자의 폭 대 길이 비율에 비례한다.
- 출력 전압이 너무 낮아 NMOS 출력 소자가 포화 영역을 벗어나면 전류 복제 오차가 커진다.

# 4. 예시

같은 공정·길이·온도에서 두 소자가 포화라고 가정한다.
M2의 W/L이 M1의 2배이고 I_REF=100 µA이면 이상적인 I_OUT≈200 µA다.

# 5. 헷갈리는 점

출력 전압이 낮아 M2가 Triode로 들어가면 전류 복제가 깨진다.
채널 길이 변조와 Mismatch 때문에 실제 전류 비가 정확히 크기 비와 같지는 않다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/Comparator|Comparator]]

# 7. 참고자료

- [ADI Current Mirror](https://wiki.analog.com/university/courses/electronics/text/chapter-11)
