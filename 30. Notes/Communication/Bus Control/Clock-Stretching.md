---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Clock Stretching은 장치가 공유 Clock을 LOW로 유지해 다음 비트 진행을 늦추는 동작이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/stretch.svg|1100]]

Controller가 SCL 구동을 해제한 시점과 실제 SCL이 HIGH가 된 시점을 구분한다.
Target의 LOW 유지가 끝나야 HIGH 구간이 시작된다.

# 3. 동작과 사용

- Controller가 SCL을 놓아도 실제 선이 HIGH가 될 때까지는 HIGH 구간이 시작되지 않는다.

# 4. 예시

Controller가 5 µs에 SCL을 놓아도 Target이 8 µs까지 LOW를 유지하면 실제 상승은 8 µs 이후다.

- Slave가 처리 시간을 확보하려고 SMBCLK LOW를 연장한다.

# 5. 헷갈리는 점

지원하지 않는 Controller도 있다.
SMBus 시간 제한을 일반 I2C 전체의 공통 Timeout으로 사용하지 않는다.

- 항상 오류나 stuck 상태는 아니다.
- 지원 여부와 SMBus의 연장·Timeout 조건을 확인한다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#Clock Stretching과 Clock 동기화|I2C]]
- [[30. Notes/Protocol/Serial/SMBus#CLK LOW를 네 가지로 구분|SMBus 시간 제한]]
- [[30. Notes/Communication/Bus Control/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus Control/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
