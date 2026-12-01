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

![[_Attachment/notes-diagrams/opamp.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 삼각형은 OP AMP 기호이며 연결선은 실제 회로 배선이다. 출력에서 − 입력으로 이어진 저항 경로가 음의 피드백이다.
<!-- diagram-reading:end -->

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




<!-- visual-operation:start -->
## 가상 단락은 피드백의 결과

![[_Attachment/notes-diagrams/circuit-op-amp-operation.svg|550]]

비반전 증폭기에서 Vout의 일부를 반전 입력으로 되돌리면 출력 증가가 입력 차이를 줄인다. 두 입력이 거의 같아지는 것은 이 보정의 결과이며 두 핀이 실제로 전선으로 연결된 것은 아니다.

입력 공통 모드 범위나 출력 Swing 한계를 넘으면 원하는 출력에 도달할 수 없다. 이때 두 입력의 차이가 남아 있어도 출력은 더 이상 필요한 방향으로 움직이지 못한다.
<!-- visual-operation:end -->

# 4. 예시

R_f=9 kΩ, R_g=1 kΩ이면 이상적 폐루프 이득은 10이다.
Vin=0.1 V에서 Vout≈1 V를 기대하되, 입력 공통 모드 범위와 출력 Swing을 먼저 만족해야 한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

이득 10의 회로에서 0.1 V 입력은 약 1 V를 요구한다. 같은 회로에 1 V를 넣어 10 V를 요구하더라도 3.3 V 단전원 회로는 이를 만들 수 없으며, 가상 단락과 이득 10의 선형 근사가 깨진다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

V+=V− 근사는 음의 피드백이 걸리고 출력이 선형 범위에 있을 때 성립한다.
출력이 Rail에 붙으면 이 근사를 사용할 수 없다.

# 6. 관련 노트

- [[30. Notes/Circuit/Differential Pair|Differential Pair]]
- [[30. Notes/Circuit/Negative Feedback|Negative Feedback]]
- [[30. Notes/Circuit/Comparator|Comparator]]
- [[30. Notes/Circuit/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
