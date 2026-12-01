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

![[_Attachment/notes-diagrams/stretch.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: Release=1은 능동 HIGH 구동이 아니라 출력 해제 의도다. 모든 장치가 해제해야 실제 SCL이 HIGH가 된다.
<!-- diagram-reading:end -->

Controller가 SCL 구동을 해제한 시점과 실제 SCL이 HIGH가 된 시점을 구분한다.
Target의 LOW 유지가 끝나야 HIGH 구간이 시작된다.


# 3. 동작과 사용

- Controller가 SCL을 놓아도 실제 선이 HIGH가 될 때까지는 HIGH 구간이 시작되지 않는다.




<!-- visual-operation:start -->
## Controller가 놓아도 SCL은 LOW일 수 있다

![[_Attachment/notes-diagrams/communication-clock-stretching-operation.svg|550]]

Controller는 SCL을 LOW로 당겼다가 다음 HIGH를 위해 해제한다. 그때 Target이 계속 LOW를 구동하면 실제 SCL은 올라가지 않는다. 위 두 행은 1=해제, 0=LOW 구동이므로 둘 다 1인 구간에서만 실제 SCL이 HIGH다. 상승 시간은 생략한 개념도다.

Controller는 자기 출력 제어가 아니라 실제 SCL 입력이 HIGH가 되었는지 확인한 뒤 HIGH 구간을 진행해야 한다. 허용 여부와 시간 제한은 I2C 모드·SMBus 규칙 및 장치 조건에 맞춰 판단한다.
<!-- visual-operation:end -->

# 4. 예시

Controller가 5 µs에 SCL을 놓아도 Target이 8 µs까지 LOW를 유지하면 실제 상승은 8 µs 이후다.

- Slave가 처리 시간을 확보하려고 SMBCLK LOW를 연장한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

세 번째 구간에 Controller는 이미 해제했지만 Target이 LOW를 유지한다. 다섯 번째에 둘 다 해제한 뒤 실제 SCL이 HIGH가 된다. Controller 타이머만으로 데이터 샘플 시점을 정하면 이 연장을 놓친다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

지원하지 않는 Controller도 있다.
SMBus 시간 제한을 일반 I2C 전체의 공통 Timeout으로 사용하지 않는다.

- 항상 오류나 stuck 상태는 아니다.
- 지원 여부와 SMBus의 연장·Timeout 조건을 확인한다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Clock Stretching과 Clock 동기화|I2C]]
- [[30. Notes/Protocol/SMBus#CLK LOW를 네 가지로 구분|SMBus 시간 제한]]
- [[30. Notes/Communication/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
