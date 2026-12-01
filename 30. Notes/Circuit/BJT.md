---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

BJT는 Base·Collector·Emitter 세 단자를 사용하며 Base-Emitter 바이어스와 Base 전류에 따라 Collector 전류가 달라지는 Bipolar Junction Transistor다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/bjt.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: I_C 옆 화살표: 양의 Collector 전류 기준 방향. Emitter의 작은 화살표: NPN 소자 기호이며 시간 순서가 아니다.
<!-- diagram-reading:end -->

그림은 NPN Low-side 스위치다.
VCC에서 R_C와 Collector를 거쳐 Emitter·GND로 전류가 흐르며 Base에는 R_B로 전류를 제한한다.


# 3. 동작과 사용

## 스위치의 동작 영역

- 베이스 전류가 충분히 작으면 차단 영역에서 컬렉터 전류가 거의 흐르지 않는다.
- 스위치를 완전히 켤 때는 베이스 전류를 충분히 공급해 포화 영역에서 컬렉터와 이미터 사이 전압을 낮춘다.
- MOSFET 스위치는 켜졌을 때 트라이오드 영역을 사용하므로 두 소자의 ‘포화’를 같은 뜻으로 읽으면 안 된다.




<!-- visual-operation:start -->
## NPN 스위치: 입력에서 출력까지

![[_Attachment/notes-diagrams/circuit-bjt-operation.svg|550]]

그림은 저항 부하가 VCC에 연결된 NPN 저측 스위치다. 입력을 높이면 베이스 전류가 생기고 컬렉터에서 이미터로 전류가 흐른다. 출력은 컬렉터에서 읽으므로 입력과 반대로 내려간다.

포화에서는 컬렉터 전류가 부하 저항과 전원에 의해 제한된다. 따라서 베이스 전류를 두 배로 늘렸다고 컬렉터 전류도 계속 두 배가 되지는 않는다.
<!-- visual-operation:end -->

# 4. 예시

VCC=5 V, R_C=1 kΩ, 포화 시 V_CE=0.2 V로 가정하면 I_C≈4.8 mA다.
강제 β를 10으로 잡는 예에서는 I_B≈0.48 mA를 공급하고, 입력 3.3 V와 V_BE=0.7 V를 가정하면 R_B≈5.4 kΩ다.
실제 저항은 데이터시트의 포화 조건과 입력 구동 능력으로 정한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

5 V에서 1 kΩ 저항과 포화 전압 0.2 V를 가정하면 저항 양단은 4.8 V다. 먼저 4.8 mA의 부하 전류를 구하고, 그 전류를 포화 상태에서 흘릴 수 있는 베이스 구동 조건을 별도로 정한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

능동 영역의 I_C≈βI_B는 증폭용 근사다.
포화 스위치의 전류를 이 식만으로 정하면 안 된다.
NPN 예시의 전압 극성과 전류 방향을 PNP에 그대로 적용하지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/MOSFET|MOSFET]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
