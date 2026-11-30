---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Duty Cycle은 한 주기 중 지정한 ON 상태의 시간 비율 D=t_ON/T다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/pwm.svg|1100]]

동일한 주기 T에서 HIGH 폭이 다른 두 PWM을 비교한다.
어느 신호의 어떤 상태를 ON으로 정의했는지 먼저 정한다.

# 3. 동작과 사용

- Duty Cycle은 $D=t_{ON}/T$로 계산한다.
- 스위칭 주파수 $f=1/T$와는 서로 다른 양이다.

# 4. 예시

T=10 µs에서 t_ON=4 µs이면 D=40%이고 f=100 kHz다.

- T=10 µs, ON=4 µs이면 D=0.4=40%다.
- 같은 D에서도 주파수는 바꿀 수 있다.

# 5. 헷갈리는 점

Duty와 주파수는 별개의 양이다.
실제 IC에는 최소 ON/OFF 시간 때문에 사용할 수 있는 Duty 범위가 있다.

- 반전형·비반전형에 같은 변환비를 적용하지 않는다.
- 어떤 스위치의 ON을 정의했는지도 확인한다.

# 6. 관련 노트

- [[30. Notes/Power/Converters/Buck-Boost|전압 변환 관계]]
- [[30. Notes/Power/Control/PWM|PWM]]
- [[30. Notes/Power/Converters/Buck|Buck]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Power/Control/CCM|CCM]]
- [[30. Notes/Power/Control/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
