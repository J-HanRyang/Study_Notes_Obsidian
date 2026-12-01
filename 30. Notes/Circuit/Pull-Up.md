---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Pull-Up은 신호선이 능동 구동되지 않을 때 전원 쪽의 기본 전압을 만들어 주는 경로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/pull-up.svg|550]]

R_P가 신호선과 VDD 사이에 있고 LOW 구동 소자와 버스 capacitance가 부하가 된다.
이 그림의 저항 풀업은 전류 제한과 RC 상승 시간을 동시에 결정한다.

# 3. 동작과 사용

- 저항 풀업은 LOW 때의 전류와 HIGH로 상승하는 속도 사이에서 값을 정한다.




<!-- visual-operation:start -->
## 풀업 저항과 버스 정전용량의 상승

![[_Attachment/notes-diagrams/circuit-pull-up-operation.svg|550]]

출력이 LOW를 해제하면 버스 정전용량 CB가 RP를 통해 충전된다. 이상적인 1차 모델에서 VBUS(t)=VDD·(1−exp(−t/(RP·CB)))이며, 시간상수 τ=RP·CB에 도달하면 약 63.2%까지 올라간다.

저항을 작게 하면 상승은 빨라지지만 LOW일 때 더 큰 전류를 Sink해야 한다. 최소 저항은 LOW 전압과 Sink 능력으로, 최대 저항은 상승 시간·정전용량·누설로 제한된다. 두 조건 사이에 쓸 수 있는 범위가 있는지 확인한다.
<!-- visual-operation:end -->

# 4. 예시

VDD=3.3 V, R_P=4.7 kΩ, V_OL≈0 V이면 LOW 구동 전류는 약 0.70 mA다.
같은 4.7 kΩ 풀업이 두 개면 합성 저항은 2.35 kΩ이 되어 전류는 약 두 배가 된다.

- I2C의 SDA와 SCL에는 각각 풀업 경로가 있다.
- 보드마다 저항이 있으면 병렬 합성값을 본다.


<!-- visual-worked:start -->
## 풀업 값을 하나 골라 보기

![[_Attachment/notes-diagrams/pull-up-range.svg|550]]

저항 풀업과 이상적인 1차 RC를 가정하면 $R_{P,min}=(V_{DD}-V_{OL,max})/I_{OL}$, $R_{P,max}=t_{r,max}/(0.8473C_B)$다. 두 번째 식은 30%→70% 상승 시간 기준이다. 예시 조건에서는 약 0.97~3.54 kΩ의 범위가 나온다.

2.2 kΩ을 선택하면 이상적 상승 시간은 약 186 ns다. LOW 전류는 실제 VOL에 따라 달라지며 VOL=0 V 근사에서는 1.50 mA다. 실제 설계에서는 저항 공차·누설·버스 부하와 핀 허용 조건의 여유를 더 확인한다. 근거: [NXP UM10204 §7.1](https://www.nxp.com/docs/en/user-guide/UM10204.pdf).
<!-- visual-worked:end -->


<!-- visual-example:start -->
## 예제를 읽는 순서

RP=4.7 kΩ, CB=100 pF이면 τ=470 ns다. 이상적 RC의 30%→70% 상승 시간은 약 0.8473τ=398 ns다. 3.3 V, VOL≈0 V일 때 LOW 전류는 약 0.70 mA다. 두 개의 4.7 kΩ을 병렬로 달면 τ와 상승 시간은 절반, LOW 전류는 두 배가 된다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

내부 약한 Pull-up만으로 빠른 버스의 상승 시간 조건을 만족한다고 가정하지 않는다.
저항 최솟값은 Sink 능력, 최댓값은 상승 시간·누설 조건의 영향을 받는다.

- 작을수록 무조건 좋은 저항이 아니다.
- Sink 전류 한계와 버스 정전용량을 함께 확인한다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#풀업과 데이터 검사|I2C 풀업 계산]]
- [[30. Notes/Circuit/Open-Drain|Open-Drain]]
- [[30. Notes/Circuit/Push-Pull|Push-Pull]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
