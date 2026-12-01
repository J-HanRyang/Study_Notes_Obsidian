---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Repeated START는 STOP으로 버스를 놓지 않고 다시 START 조건을 만드는 동작이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/read-word.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 칸은 왼쪽부터 전송 순서이고 Master/Slave는 구동 주체다. Master=Controller, Slave=Target이며 ACK 주체는 구간마다 바뀐다.
<!-- diagram-reading:end -->

명령·포인터를 Write한 뒤 Sr와 Read 주소를 보내는 결합 전송을 표시했다.
Sr 뒤에는 주소와 R/W를 다시 보낸다.


# 3. 동작과 사용

- 버스 점유를 이어가면서 주소나 읽기·쓰기 방향을 다시 지정한다.




<!-- visual-operation:start -->
## STOP 없이 방향을 바꾸는 Register Read

![[_Attachment/notes-diagrams/communication-repeated-start-operation.svg|550]]

Repeated START는 새 주소 단계를 시작하지만 그 전에 STOP를 넣지 않는다. 따라서 Register 선택과 데이터 읽기가 하나의 결합 전송으로 이어지고 다른 Controller가 그 사이에 끼어드는 것을 막을 수 있다.

반대로 START와 START 사이에 STOP가 있었다면 별개 전송이다. 어느 형태를 요구하거나 허용하는지는 Target의 프로토콜을 확인하며, 모든 Register 장치가 같은 동작을 한다고 가정하지 않는다.
<!-- visual-operation:end -->

# 4. 예시

EEPROM의 Register 포인터를 지정한 다음 Sr로 방향을 바꾸어 데이터를 읽을 수 있다.
포인터 길이와 STOP 허용 여부는 장치 명세가 정한다.

- Register 선택 Write 뒤 Sr, Read 주소를 보내 데이터를 읽는다.



<!-- visual-example:start -->
## 예제를 읽는 순서

Register 0x20 선택 뒤 Read로 전환할 때 SDA가 SCL HIGH 동안 내려가는 시작 조건을 다시 찾는다. 앞에 STOP가 없으면 Repeated START이며 버스 Busy 이력은 유지된다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Sr가 데이터 방향만 뒤집는 단일 비트라고 생각하지 않는다.
Read 주소 바이트와 응답 구간이 새로 필요하다.

- Sr 뒤에도 주소가 필요하다.
- 데이터 중 HIGH-HIGH를 본 것과 새 START를 검출한 것은 다르다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Register 읽기 예시|Register Read]]
- [[30. Notes/Protocol/SMBus#대표 전송을 먼저 읽기|Read Word]]
- [[30. Notes/Communication/Transaction|Transaction]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
