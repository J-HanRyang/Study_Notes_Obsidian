---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

OP AMP는 두 입력 전압 차이를 큰 이득으로 증폭하고 피드백과 결합해 원하는 전달 특성을 만드는 증폭기다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/opamp.svg|1100]]

그림은 비반전 증폭기다.
Vin은 + 입력으로, 출력의 R_f·R_g 분압은 − 입력으로 돌아간다.
전원 핀은 그림에서 생략했으며 실제 출력은 전원과 부하 조건으로 제한된다.

# 3. 동작과 사용

## 가상 단락과 폐루프 이득

- 차동 입력단이 두 입력의 전압 차이를 감지하고 뒤쪽 이득단과 출력단이 부하를 구동한다.
- 음의 피드백이 걸리고 출력이 선형 범위에 있으면 두 입력 전압을 거의 같다고 볼 수 있다.
- 두 입력이 모두 1.2 V라면 가상 단락 조건을 만족하지만 가상 접지는 아니다.
- 이상적인 반전 증폭기의 신호 이득은 $-R_f/R_{in}$이고 비반전 증폭기의 이득은 $1+R_f/R_g$다.

## 대역폭과 출력 속도

- 지배 극점이 하나인 전압 피드백 증폭기의 소신호 대역폭은 GBW를 노이즈 이득으로 나누어 근사한다.
- 반전 증폭기의 노이즈 이득은 $1+R_f/R_{in}$이다.
- 슬루율은 출력 전압의 최대 변화율이므로 큰 진폭에서는 소신호 대역폭 안에서도 파형이 왜곡될 수 있다.

# 4. 예시

R_f=9 kΩ, R_g=1 kΩ이면 이상적 폐루프 이득은 10이다.
Vin=0.1 V에서 Vout≈1 V를 기대하되, 입력 공통 모드 범위와 출력 Swing을 먼저 만족해야 한다.

# 5. 헷갈리는 점

V+=V− 근사는 음의 피드백이 걸리고 출력이 선형 범위에 있을 때 성립한다.
출력이 Rail에 붙으면 이 근사를 사용할 수 없다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/Differential Pair|Differential Pair]]
- [[30. Notes/Circuit/Analog/Negative Feedback|Negative Feedback]]
- [[30. Notes/Circuit/Analog/Comparator|Comparator]]
- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
