---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

여기서 ACK는 I2C·SMBus의 바이트 수신자가 9번째 Clock에 SDA를 LOW로 구동하는 응답이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/ack.svg|1100]]

앞의 8개 Clock은 송신자가 Data를 보내고 9번째는 수신자가 응답한다.
Read 데이터에서는 Target이 송신자이고 Controller가 ACK를 보낸다.

# 3. 동작과 사용

- 바이트를 보낸 쪽은 응답 구간에서 SDA 구동을 해제한다.
- 주소와 Write 데이터에서는 보통 Target이 ACK를 보낸다.
- Read 데이터에서는 Controller가 다음 바이트를 받겠다는 뜻으로 ACK를 보낸다.

# 4. 예시

Target 주소와 Write 데이터의 ACK는 Target이, Read 중간 바이트의 ACK는 Controller가 보낸다.

- Controller가 Target 주소를 보낸 뒤 해당 Target이 응답하면 9번째 Clock의 SDA가 LOW가 된다.

# 5. 헷갈리는 점

이 노트의 1-bit ACK를 SVID·SVI3·AVSBus의 응답 필드와 동일하게 해석하지 않는다.

- ACK는 해당 구간의 수신 응답이며 명령의 최종 실행 완료를 뜻하지는 않는다.
- [[30. Notes/Communication/Response/NACK|NACK]]는 마지막 Read 바이트 뒤의 정상 종료 표시일 수도 있다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#ACK는 누가 보내는가?|I2C의 ACK 주체]]
- [[30. Notes/Protocol/Serial/SMBus#ACK/NACK는 구간별로 해석|SMBus의 ACK 해석]]
- [[30. Notes/Communication/Response/NACK|NACK]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
