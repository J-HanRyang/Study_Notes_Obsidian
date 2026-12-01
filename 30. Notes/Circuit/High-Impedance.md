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

![[_Attachment/notes-diagrams/open-drain.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: ON이면 해당 NMOS가 BUS 전류를 GND로 흘린다. OFF는 선 해제이며, 다른 장치와 풀업이 실제 BUS 값을 정한다.
<!-- diagram-reading:end -->

그림에서 NMOS가 OFF인 가지의 Drain은 선을 구동하지 않는다.
핀 전압은 풀업과 다른 장치의 구동 및 누설·기생 성분으로 결정된다.


# 3. 동작과 사용

- 외부 핀 전압은 풀업·풀다운·다른 장치 등 연결된 회로에 따라 결정된다.




<!-- visual-operation:start -->
## 출력 해제와 핀 전압은 다르다

![[_Attachment/notes-diagrams/circuit-high-impedance-operation.svg|550]]

High-Z는 출력이 전압을 적극적으로 정하지 않는 상태다. 핀이 공중에 떠 있다는 뜻으로만 쓰면 풀업이나 다른 장치가 연결된 경우를 설명할 수 없다.

입력 회로가 켜져 있는지는 출력 해제와 별도 조건이다. 같은 핀에서 출력은 해제하고 입력은 계속 읽어 버스의 실제 값을 확인할 수 있다.
<!-- visual-operation:end -->

# 4. 예시

A가 해제되어도 B가 LOW를 구동하면 실제 핀은 LOW다.
둘 다 해제하고 풀업이 연결되어 있으면 RC 상승 뒤 HIGH가 된다.

- Open-Drain 트랜지스터가 OFF이면 출력 경로는 해제된다.
- 다른 장치가 LOW를 유지할 수도 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

A가 논리 1을 보내기 위해 Open-Drain 출력을 해제했는데 입력 판독이 0이라면 먼저 다른 장치의 LOW 구동과 단락을 살핀다. 해제 명령 자체가 실패했다고 바로 결론 내리지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

High-Z와 논리 X는 다르다.
High-Z는 구동 상태이고 X는 시뮬레이션에서 값이 불명확하거나 충돌한 표현일 수 있다.

- High-Z는 논리 1도, 입력 기능 OFF도 아니다.
- 일반 Push-Pull에 항상 High-Z 제어가 있는 것은 아니다.

# 6. 관련 노트

- [[30. Notes/Circuit/Push-Pull|Push-Pull]]
- [[30. Notes/Circuit/Open-Drain|Open-Drain]]
- [[30. Notes/Circuit/Pull-Up|Pull-Up]]
- [[30. Notes/Protocol/I2C|I2C]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
