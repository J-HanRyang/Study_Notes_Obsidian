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

![[_Attachment/notes-diagrams/ripple.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: ΔVpp 옆 세로 화살표: 최댓값과 최솟값의 전압 차이. 점선은 평균·최댓값·최솟값의 전압 기준선이다.
<!-- diagram-reading:end -->

그림의 평균선 위아래 변동에서 최고점과 최저점 차이가 peak-to-peak Ripple이다.
정상상태에서 반복되는 구간을 골라 측정한다.


# 3. 동작과 사용

- 스위칭으로 에너지를 넣고 빼면서 생기는 작은 변동을 보통 peak-to-peak로 나타낸다.




<!-- visual-operation:start -->
## 평균값 주변의 반복 변동을 측정

![[_Attachment/notes-diagrams/power-ripple-operation.svg|550]]

Ripple은 정상상태에서 스위칭 등에 의해 반복되는 출력 변동이다. 평균 출력과 파형의 최댓값·최솟값을 구분하고, 피크 대 피크 값은 Vmax−Vmin으로 구한다.

부하가 바뀐 직후의 큰 전압 처짐은 과도응답이며 정상 Ripple과 같은 항목으로 합치지 않는다. 측정 대역폭과 프로브 접지 연결에 따라 잡음이 과장될 수 있어 측정 조건도 함께 기록한다.
<!-- visual-operation:end -->

# 4. 예시

Vmax=3.32 V, Vmin=3.28 V이면 ΔVpp=40 mV다.
평균 3.30 V 대비 약 1.21%pp다.

- 출력 최댓값 3.32 V, 최솟값 3.28 V이면 리플은 40 mVpp다.



<!-- visual-example:start -->
## 예제를 읽는 순서

평균 1.0 V, 최고 1.01 V, 최저 0.99 V이면 Ripple은 20 mVpp다. 평균에서 위로 벗어난 10 mV를 피크 대 피크 값이라고 적으면 절반으로 잘못 보고한 것이다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

시동 Overshoot와 부하 급변 뒤의 과도응답을 Ripple에 합쳐 측정하지 않는다.

- 시동 Overshoot, 부하 변화 응답, 측정 노이즈와 구분한다.
- 측정 대역폭과 접지 방법도 영향을 준다.

# 6. 관련 노트

- [[30. Notes/Power/Buck-Boost|전력 변환]]
- [[30. Notes/Power/CCM|CCM]]
- [[30. Notes/Power/DCM|DCM]]
- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/PWM|PWM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
