---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Bus Recovery는 통신 중단이나 고정된 신호선 때문에 진행할 수 없는 버스를 다시 사용 가능한 상태로 복구하는 조치다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/recovery.svg|1100]]

SDA가 LOW로 고정된 경우와 SCL 자체가 LOW로 고정된 경우를 먼저 나눈다.
SCL이 실제 HIGH로 올라갈 수 있어야 Clock 기반 Bus Clear를 진행할 수 있다.

# 3. 동작과 사용

- SDA stuck LOW이고 SCL을 움직일 수 있으면 최대 9개 Clock의 Bus Clear를 시도할 수 있다.

# 4. 예시

Controller Reset으로 Target이 바이트 중간에 남았을 때 최대 9 Clock을 제공해 응답 경계로 진행하도록 시도한다.

- Controller Reset 뒤 Target이 데이터 0을 유지하면 Clock을 제공해 바이트·ACK 진행을 유도한다.

# 5. 헷갈리는 점

배선 단락이나 전원 문제도 stuck 원인이 될 수 있다.
9 Clock은 복구 시도이며 성공 보장은 아니다.

- 9번이면 항상 해결되지는 않는다.
- SCL stuck LOW에는 같은 방식이 통하지 않으며 Reset·전원 조치가 필요할 수 있다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#충돌과 Bus Hang을 구분|고정 LOW와 복구]]
- [[30. Notes/Protocol/Serial/SMBus|SMBus]]
- [[30. Notes/Communication/Bus Control/Arbitration|Arbitration]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
