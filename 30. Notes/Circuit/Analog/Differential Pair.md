---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Differential Pair는 두 입력 전압의 차이를 두 가지 전류의 차이로 바꾸는 증폭기 입력 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/diffpair.svg|1100]]

두 NMOS의 Source가 Tail current source에 함께 연결된다.
그림은 구조를 먼저 읽기 위한 저항 부하 예이며 Active load를 사용한 구성은 별도 구현이다.

# 3. 동작과 사용

## 차동 입력과 능동 부하

- 두 입력 트랜지스터가 공통 바이어스 전류를 나누어 갖는다.
- 입력 전압 차이가 생기면 한쪽 전류가 증가하고 반대쪽 전류가 감소한다.
- 두 입력이 함께 움직이는 공통 모드에서는 이상적으로 전류 차이가 변하지 않는다.
- 능동 부하는 높은 소신호 출력 저항을 제공하고 같은 전류 변화에서 더 큰 출력 전압 변화를 만든다.

# 4. 예시

Tail current가 200 µA이고 좌우 소자가 대칭이면 같은 입력에서 각각 약 100 µA가 흐른다.
Vin+를 올리면 왼쪽 전류가 늘고 왼쪽 Drain 전압은 내려간다.
반대쪽 Drain 전압은 올라가므로 어느 출력을 읽는지에 따라 전압 이득 부호가 달라진다.

# 5. 헷갈리는 점

입력 차이가 크면 전류가 한쪽으로 몰려 선형 증폭 근사가 깨진다.
공통 모드 입력 범위와 Tail current source의 Headroom도 필요하다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/Current Mirror|Current Mirror]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/Comparator|Comparator]]
- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Differential amplifiers](https://wiki.analog.com/university/courses/electronics/text/chapter-12)
