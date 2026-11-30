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

![[_Attachment/notes-diagrams/bjt.svg|1100]]

그림은 NPN Low-side 스위치다.
VCC에서 R_C와 Collector를 거쳐 Emitter·GND로 전류가 흐르며 Base에는 R_B로 전류를 제한한다.

# 3. 동작과 사용

## 스위치의 동작 영역

- 베이스 전류가 충분히 작으면 차단 영역에서 컬렉터 전류가 거의 흐르지 않는다.
- 스위치를 완전히 켤 때는 베이스 전류를 충분히 공급해 포화 영역에서 컬렉터와 이미터 사이 전압을 낮춘다.
- MOSFET 스위치는 켜졌을 때 트라이오드 영역을 사용하므로 두 소자의 ‘포화’를 같은 뜻으로 읽으면 안 된다.

# 4. 예시

VCC=5 V, R_C=1 kΩ, 포화 시 V_CE=0.2 V로 가정하면 I_C≈4.8 mA다.
강제 β를 10으로 잡는 예에서는 I_B≈0.48 mA를 공급하고, 입력 3.3 V와 V_BE=0.7 V를 가정하면 R_B≈5.4 kΩ다.
실제 저항은 데이터시트의 포화 조건과 입력 구동 능력으로 정한다.

# 5. 헷갈리는 점

능동 영역의 I_C≈βI_B는 증폭용 근사다.
포화 스위치의 전류를 이 식만으로 정하면 안 된다.
NPN 예시의 전압 극성과 전류 방향을 PNP에 그대로 적용하지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/Devices/MOSFET|MOSFET]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
