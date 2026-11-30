---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

여기서 NACK는 I2C·SMBus 수신자가 9번째 Clock에 SDA를 놓아 HIGH로 관찰되게 하는 응답이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/ack.svg|1100]]

ACK와 NACK는 같은 9번째 Clock에서 SDA 수준으로 구분한다.
HIGH는 Push-Pull 구동이 아니라 풀업과 출력 해제의 결과다.

# 3. 동작과 사용

- 주소·Write 데이터 뒤의 NACK는 응답 대상이나 수용 조건을 확인해야 하는 신호다.
- Read의 마지막 바이트 뒤에는 Controller가 더 읽지 않겠다는 뜻으로 NACK를 보낸다.

# 4. 예시

1바이트 Read의 마지막 데이터 뒤 Controller가 NACK한 다음 STOP하면 정상 종료다.

- Controller가 Read의 마지막 데이터 바이트를 받은 뒤 NACK를 보내고 STOP을 만든다.

# 5. 헷갈리는 점

주소 NACK·Write 데이터 NACK·Read 마지막 NACK는 의미가 다르다.
NACK만 보고 모든 경우를 통신 실패로 집계하지 않는다.

- 모든 NACK를 오류로 분류하지 않는다.
- 앞의 바이트가 주소인지 데이터인지에 따라 의미가 달라진다.

# 6. 관련 노트

- [[30. Notes/Communication/Response/ACK|ACK]]
- [[30. Notes/Protocol/Serial/I2C#ACK는 누가 보내는가?|I2C의 응답 구간]]
- [[30. Notes/Protocol/Serial/SMBus#ACK/NACK는 구간별로 해석|SMBus의 응답 구간]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
