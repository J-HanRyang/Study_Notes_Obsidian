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

![[_Attachment/notes-diagrams/open-drain.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: ON이면 해당 NMOS가 BUS 전류를 GND로 흘린다. OFF는 선 해제이며, 다른 장치와 풀업이 실제 BUS 값을 정한다.
<!-- diagram-reading:end -->

두 NMOS의 Drain이 한 선에 연결되어 있다.
어느 한 소자라도 켜지면 선은 LOW이고 둘 다 꺼져야 R_P를 통해 HIGH로 올라간다.


# 3. 동작과 사용

- 출력 해제 시 HIGH는 풀업 경로가 만든다.
- 공유선은 누군가 LOW를 구동하면 LOW가 된다.




<!-- visual-operation:start -->
## 보내려는 값과 실제 BUS를 함께 읽기

![[_Attachment/notes-diagrams/circuit-open-drain-operation.svg|550]]

LOW_EN=1은 NMOS를 켜서 선을 GND로 당긴다는 뜻이다. A가 구동을 멈춰도 B가 계속 켜져 있으면 BUS는 LOW다. 두 장치가 모두 해제한 구간에만 풀업을 통해 HIGH가 된다. 파형의 상승 에지는 RC 시간을 생략한 이상화다.

중요한 관찰값은 출력 명령과 실제 핀 입력이다. 논리 1을 보내려는 장치는 구동을 해제한 뒤 실제 BUS도 HIGH인지 읽어야 다른 장치의 LOW 구동을 알아챌 수 있다.
<!-- visual-operation:end -->

# 4. 예시

| A의 LOW 구동 | B의 LOW 구동 | 실제 선 |
|---|---|---|
| OFF | OFF | 풀업으로 HIGH |
| ON | OFF | LOW |
| OFF | ON | LOW |
| ON | ON | LOW |

- I2C 장치가 데이터 1을 보낼 때 SDA를 놓는다.
- 다른 장치가 0을 보내면 실제 SDA는 LOW다.



<!-- visual-example:start -->
## 예제를 읽는 순서

그림의 네 번째 구간에는 A와 B가 모두 LOW를 구동한다. 다섯 번째 구간에서 A만 해제해도 B가 켜져 있으므로 BUS는 0이다. 여섯 번째에 B까지 해제한 뒤에야 HIGH로 올라간다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

논리 1을 전송하는 동작은 HIGH를 강제 구동하는 것이 아니라 선을 놓는 것이다.
풀업 전원과 각 핀의 허용 전압·역전원 조건을 확인한다.

- HIGH를 능동 구동하는 Push-Pull과 다르다.
- 출력 해제가 항상 핀 HIGH를 뜻하지는 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/Push-Pull|Push-Pull]]
- [[30. Notes/Protocol/I2C|I2C]]
- [[30. Notes/Circuit/Pull-Up|Pull-Up]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
