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

![[_Attachment/notes-diagrams/arbitration.svg|1100]]

그림은 I2C·SMBus의 LOW 우선 비트 중재다.
1을 보내려고 해제한 A가 실제 0을 읽는 첫 비트에서 패배한다.

# 3. 동작과 사용

- I2C/SMBus의 LOW 우선 구조에서는 1을 의도했는데 0을 읽은 송신자가 패배한다.

# 4. 예시

A=101, B=100이면 첫 두 비트가 같고 세 번째에서 A가 패배한다.
패배자는 SDA 송신을 중단하고 승자의 전송을 깨뜨리는 STOP을 만들지 않는다.

- A=101, B=100이라면 세 번째 비트에서 A가 패배한다.

# 5. 헷갈리는 점

일반적인 중재는 우선순위·Round-robin 등도 가능하다.
이 노트의 전기적 중재를 AMBA Interconnect나 UVM Sequencer에 그대로 적용하지 않는다.

- 전체 0 개수로 승패를 정하지 않는다.
- Busy 중 잘못 끼어드는 동작이나 일반 주소 중복을 정상 중재로 보지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#Arbitration: 처음 다른 비트에서 결정|I2C 중재]]
- [[30. Notes/Communication/Bus Control/Clock-Synchronization|Clock Synchronization]]
- [[30. Notes/Protocol/Serial/SMBus|SMBus]]
- [[30. Notes/Communication/Bus Control/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
