---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

High-Impedance 또는 High-Z는 출력단이 핀을 HIGH나 LOW로 적극적으로 구동하지 않는 상태다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/open-drain.svg|1100]]

그림에서 NMOS가 OFF인 가지의 Drain은 선을 구동하지 않는다.
핀 전압은 풀업과 다른 장치의 구동 및 누설·기생 성분으로 결정된다.

# 3. 동작과 사용

- 외부 핀 전압은 풀업·풀다운·다른 장치 등 연결된 회로에 따라 결정된다.

# 4. 예시

A가 해제되어도 B가 LOW를 구동하면 실제 핀은 LOW다.
둘 다 해제하고 풀업이 연결되어 있으면 RC 상승 뒤 HIGH가 된다.

- Open-Drain 트랜지스터가 OFF이면 출력 경로는 해제된다.
- 다른 장치가 LOW를 유지할 수도 있다.

# 5. 헷갈리는 점

High-Z와 논리 X는 다르다.
High-Z는 구동 상태이고 X는 시뮬레이션에서 값이 불명확하거나 충돌한 표현일 수 있다.

- High-Z는 논리 1도, 입력 기능 OFF도 아니다.
- 일반 Push-Pull에 항상 High-Z 제어가 있는 것은 아니다.

# 6. 관련 노트

- [[30. Notes/Circuit/IO/Push-Pull|Push-Pull]]
- [[30. Notes/Circuit/IO/Open-Drain|Open-Drain]]
- [[30. Notes/Circuit/IO/Pull-Up|Pull-Up]]
- [[30. Notes/Protocol/Serial/I2C|I2C]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
