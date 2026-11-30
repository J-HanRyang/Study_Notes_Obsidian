---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Open-Drain은 출력 트랜지스터로 LOW를 구동하고 HIGH는 출력 해제와 외부 풀업으로 만드는 출력 구조다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/open-drain.svg|1100]]

두 NMOS의 Drain이 한 선에 연결되어 있다.
어느 한 소자라도 켜지면 선은 LOW이고 둘 다 꺼져야 R_P를 통해 HIGH로 올라간다.

# 3. 동작과 사용

- 출력 해제 시 HIGH는 풀업 경로가 만든다.
- 공유선은 누군가 LOW를 구동하면 LOW가 된다.

# 4. 예시

| A의 LOW 구동 | B의 LOW 구동 | 실제 선 |
|---|---|---|
| OFF | OFF | 풀업으로 HIGH |
| ON | OFF | LOW |
| OFF | ON | LOW |
| ON | ON | LOW |

- I2C 장치가 데이터 1을 보낼 때 SDA를 놓는다.
- 다른 장치가 0을 보내면 실제 SDA는 LOW다.

# 5. 헷갈리는 점

논리 1을 전송하는 동작은 HIGH를 강제 구동하는 것이 아니라 선을 놓는 것이다.
풀업 전원과 각 핀의 허용 전압·역전원 조건을 확인한다.

- HIGH를 능동 구동하는 Push-Pull과 다르다.
- 출력 해제가 항상 핀 HIGH를 뜻하지는 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/IO/Push-Pull|Push-Pull]]
- [[30. Notes/Protocol/Serial/I2C|I2C]]
- [[30. Notes/Circuit/IO/Pull-Up|Pull-Up]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
