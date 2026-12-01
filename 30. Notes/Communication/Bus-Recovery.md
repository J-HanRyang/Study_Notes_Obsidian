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

![[_Attachment/notes-diagrams/recovery.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: 상태 판단에 따라 다음 복구 단계로 넘어가는 순서. 전기적 연결선이나 전류 방향을 나타내지 않는다.
<!-- diagram-reading:end -->

SDA가 LOW로 고정된 경우와 SCL 자체가 LOW로 고정된 경우를 먼저 나눈다.
SCL이 실제 HIGH로 올라갈 수 있어야 Clock 기반 Bus Clear를 진행할 수 있다.


# 3. 동작과 사용

- SDA stuck LOW이고 SCL을 움직일 수 있으면 최대 9개 Clock의 Bus Clear를 시도할 수 있다.




<!-- visual-operation:start -->
## SDA 고착과 SCL 고착을 먼저 구분

![[_Attachment/notes-diagrams/communication-bus-recovery-operation.svg|550]]

전송 도중 Controller만 리셋되면 Target이 다음 Clock을 기다리며 SDA를 LOW로 유지할 수 있다. 복구 Clock은 남은 비트를 진행시켜 Target이 SDA를 놓을 기회를 주는 동작이다.

일반적인 I2C 버스 클리어는 SDA 고착에 최대 9개 Clock을 시도하지만 모든 고장을 고치지는 못한다. SCL 자체가 LOW로 고착되어 HIGH를 만들 수 없다면 같은 펄스 절차를 강제로 적용할 수 없다.
<!-- visual-operation:end -->

# 4. 예시

Controller Reset으로 Target이 바이트 중간에 남았을 때 최대 9 Clock을 제공해 응답 경계로 진행하도록 시도한다.

- Controller Reset 뒤 Target이 데이터 0을 유지하면 Clock을 제공해 바이트·ACK 진행을 유도한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

복구 Clock을 출력했다고 끝내지 말고 각 HIGH가 실제 핀에서 형성되는지, SDA가 해제되는지, 마지막 STOP가 관측되는지 확인한다. 장치가 계속 선을 당기면 Reset·전원 재인가 등 시스템 정책으로 넘어간다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

배선 단락이나 전원 문제도 stuck 원인이 될 수 있다.
9 Clock은 복구 시도이며 성공 보장은 아니다.

- 9번이면 항상 해결되지는 않는다.
- SCL stuck LOW에는 같은 방식이 통하지 않으며 Reset·전원 조치가 필요할 수 있다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#충돌과 Bus Hang을 구분|고정 LOW와 복구]]
- [[30. Notes/Protocol/SMBus|SMBus]]
- [[30. Notes/Communication/Arbitration|Arbitration]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
