---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Arbitration은 여러 송신자가 공유 자원을 동시에 요청할 때 사용 권한을 결정하는 중재다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/arbitration.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 표의 1·0은 송신 의도와 실제 SDA 논리값이다. A는 1을 의도하고 실제 0을 읽은 비트에서 송신을 중단한다.
<!-- diagram-reading:end -->

그림은 I2C·SMBus의 LOW 우선 비트 중재다.
1을 보내려고 해제한 A가 실제 0을 읽는 첫 비트에서 패배한다.


# 3. 동작과 사용

- I2C/SMBus의 LOW 우선 구조에서는 1을 의도했는데 0을 읽은 송신자가 패배한다.




<!-- visual-operation:start -->
## 1을 보냈는데 0을 읽으면 중재에서 진다

![[_Attachment/notes-diagrams/communication-arbitration-operation.svg|550]]

Open-Drain 데이터 비트의 예다. 처음 두 비트는 10으로 같아서 두 Controller가 계속 진행한다. 세 번째 비트에서 A는 해제하여 1을 보내려 하지만 B가 0을 구동하므로 실제 SDA는 0이다. A는 이를 관측해 송신을 중단한다.

그 뒤의 실제 선은 이긴 B가 진행한다. 그림에서 Z는 논리 HIGH 강제 구동이 아니라 해제다. 패배한 A는 네 번째 비트부터 계속 Z를 유지하며, B가 해제하는 다섯 번째 비트에는 풀업으로 실제 SDA가 1이 된다. 중재와 영구적인 버스 고장은 구분한다.
<!-- visual-operation:end -->

# 4. 예시

A=101, B=100이면 첫 두 비트가 같고 세 번째에서 A가 패배한다.
패배자는 SDA 송신을 중단하고 승자의 전송을 깨뜨리는 STOP을 만들지 않는다.

- A=101, B=100이라면 세 번째 비트에서 A가 패배한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

세 번째 샘플링 시점에 A가 보내려던 1과 읽은 값 0을 비교한다. 이것이 패배를 아는 순간이다. 같은 주소에 답하는 Target 여러 개의 동시 ACK와 주소를 보내는 Controller끼리의 중재는 다른 상황이다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

일반적인 중재는 우선순위·Round-robin 등도 가능하다.
이 노트의 전기적 중재를 AMBA Interconnect나 UVM Sequencer에 그대로 적용하지 않는다.

- 전체 0 개수로 승패를 정하지 않는다.
- Busy 중 잘못 끼어드는 동작이나 일반 주소 중복을 정상 중재로 보지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Arbitration: 처음 다른 비트에서 결정|I2C 중재]]
- [[30. Notes/Communication/Clock-Synchronization|Clock Synchronization]]
- [[30. Notes/Protocol/SMBus|SMBus]]
- [[30. Notes/Communication/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
