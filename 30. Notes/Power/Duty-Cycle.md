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

![[_Attachment/notes-diagrams/pwm.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: T 위의 가로 화살표: 한 주기의 시간 구간. HIGH 폭이 t_ON이며, 전류 이동 방향을 나타내지 않는다.
<!-- diagram-reading:end -->

동일한 주기 T에서 HIGH 폭이 다른 두 PWM을 비교한다.
어느 신호의 어떤 상태를 ON으로 정의했는지 먼저 정한다.


# 3. 동작과 사용

- Duty Cycle은 $D=t_{ON}/T$로 계산한다.
- 스위칭 주파수 $f=1/T$와는 서로 다른 양이다.




<!-- visual-operation:start -->
## 주기와 ON 시간을 따로 읽는다

![[_Attachment/notes-diagrams/power-duty-cycle-operation.svg|550]]

Duty는 한 주기 중 ON 시간이 차지하는 비율이다. 그림은 한 주기를 네 칸으로 그려 25%와 50%를 비교했다. 두 파형은 주기가 같으므로 주파수는 같고 ON 시간만 다르다.

어떤 신호의 HIGH가 실제 스위치 ON에 대응하는지 먼저 정해야 한다. Active-low 구동이나 상보 PWM에서는 HIGH 비율과 전력 스위치의 ON 비율이 반대일 수 있다.
<!-- visual-operation:end -->

# 4. 예시

T=10 µs에서 t_ON=4 µs이면 D=40%이고 f=100 kHz다.

- T=10 µs, ON=4 µs이면 D=0.4=40%다.
- 같은 D에서도 주파수는 바꿀 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

주기가 2 µs이고 ON이 0.5 µs이면 D=25%, 주파수는 500 kHz다. ON 시간을 유지한 채 주기를 1 µs로 줄이면 D=50%, 주파수는 1 MHz로 둘 다 변한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Duty와 주파수는 별개의 양이다.
실제 IC에는 최소 ON/OFF 시간 때문에 사용할 수 있는 Duty 범위가 있다.

- 반전형·비반전형에 같은 변환비를 적용하지 않는다.
- 어떤 스위치의 ON을 정의했는지도 확인한다.

# 6. 관련 노트

- [[30. Notes/Power/Buck-Boost|전압 변환 관계]]
- [[30. Notes/Power/PWM|PWM]]
- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/CCM|CCM]]
- [[30. Notes/Power/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
