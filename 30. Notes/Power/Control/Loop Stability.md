---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Loop Stability는 피드백 루프가 외란 뒤에 발산·지속 진동 없이 동작점으로 수렴하는 성질이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/stability.svg|1100]]

그림은 안정성 경향을 비교하는 정규화된 응답 예시다.
작은 감쇠는 큰 Overshoot와 Ringing으로 이어질 수 있지만 이 그림에서 특정 위상 여유를 역산할 수는 없다.

# 3. 동작과 사용

## 보드 선도와 과도 응답

- 위상 여유는 루프 이득이 0 dB가 되는 주파수에서 위상이 −180°까지 얼마나 남았는지를 나타낸다.
- 이득 여유는 위상이 −180°인 주파수에서 루프 이득을 0 dB까지 얼마나 높일 수 있는지를 나타낸다.
- 감쇠가 작으면 부하가 갑자기 변한 뒤 출력에 오버슈트와 링잉이 나타날 수 있다.
- 주파수 보상은 극점과 영점의 위치를 조절해 응답 속도와 안정 여유를 맞춘다.

# 4. 예시

루프 이득 0 dB 교차점에서 위상이 −135°라면 단일 교차점을 가정한 위상 여유는 45°다.
실제 설계에서는 동작점·부하·입출력 조건별 루프 이득을 확인한다.

# 5. 헷갈리는 점

출력 Ripple과 외란 뒤 Ringing은 같은 파형이 아니다.
교차점이 여러 개이거나 복잡한 루프에서는 한 위상 여유 숫자만으로 안정성을 결론 내리지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/Negative Feedback|Negative Feedback]]
- [[30. Notes/Power/Converters/Buck|Buck]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Power/Control/PWM|PWM]]
- [[30. Notes/Power/Control/CCM|CCM]]
- [[30. Notes/Power/Control/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
