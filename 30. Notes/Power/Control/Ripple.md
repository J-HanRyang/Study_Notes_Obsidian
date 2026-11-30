---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Ripple은 정상 동작의 평균 전압·전류에 겹치는 주기적인 변동 성분이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/ripple.svg|1100]]

그림의 평균선 위아래 변동에서 최고점과 최저점 차이가 peak-to-peak Ripple이다.
정상상태에서 반복되는 구간을 골라 측정한다.

# 3. 동작과 사용

- 스위칭으로 에너지를 넣고 빼면서 생기는 작은 변동을 보통 peak-to-peak로 나타낸다.

# 4. 예시

Vmax=3.32 V, Vmin=3.28 V이면 ΔVpp=40 mV다.
평균 3.30 V 대비 약 1.21%pp다.

- 출력 최댓값 3.32 V, 최솟값 3.28 V이면 리플은 40 mVpp다.

# 5. 헷갈리는 점

시동 Overshoot와 부하 급변 뒤의 과도응답을 Ripple에 합쳐 측정하지 않는다.

- 시동 Overshoot, 부하 변화 응답, 측정 노이즈와 구분한다.
- 측정 대역폭과 접지 방법도 영향을 준다.

# 6. 관련 노트

- [[30. Notes/Power/Converters/Buck-Boost|전력 변환]]
- [[30. Notes/Power/Control/CCM|CCM]]
- [[30. Notes/Power/Control/DCM|DCM]]
- [[30. Notes/Power/Converters/Buck|Buck]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Power/Control/PWM|PWM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
