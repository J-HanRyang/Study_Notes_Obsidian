---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

I2C Bus Busy는 START 이후 STOP까지 버스가 사용 중인 상태를 뜻한다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/bus-conditions.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: tBUF 가로 화살표: STOP 뒤 다음 START까지의 시간 구간.
<!-- diagram-reading:end -->

전송 중에도 SCL과 SDA가 동시에 HIGH일 수 있다.
Idle 여부는 두 선의 순간값뿐 아니라 START·STOP 이력과 적용 규격의 시간 조건으로 판단한다.


# 3. 동작과 사용

- I2C에서는 START와 STOP의 이력을 함께 보고 버스 사용 상태를 판단한다.
- 신호선이 순간적으로 HIGH라고 해서 즉시 빈 버스가 되는 것은 아니다.




<!-- visual-operation:start -->
## 현재 두 핀 값보다 먼저 경계를 본다

![[_Attachment/notes-diagrams/communication-bus-busy-operation.svg|550]]

SCL과 SDA가 모두 HIGH인 순간은 데이터 1의 HIGH 구간에도 나타날 수 있다. 따라서 현재 전압 두 개만 보고 버스가 비었다고 판단하지 않고 START와 STOP의 이력을 추적한다.

Repeated START는 STOP 없이 다음 주소 단계로 넘어간다. 한 거래가 여러 방향 전환을 포함하더라도 그 사이에 버스가 다른 Controller에게 풀린 것은 아니다.
<!-- visual-operation:end -->

# 4. 예시

데이터 1의 SCL HIGH 구간을 빈 버스로 착각해 새 START를 만들면 진행 중 전송을 훼손한다.

- Repeated START 전의 HIGH 구간은 이전 전송이 끝났음을 뜻하지 않는다.



<!-- visual-example:start -->
## 예제를 읽는 순서

START 뒤 데이터 비트 1에서 SCL=HIGH, SDA=HIGH가 되었다면 여전히 Busy다. STOP를 본 뒤에야 전송이 끝났다고 판단하며, 다음 START까지의 tBUF 조건은 별도로 검사한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

중간 합류·전원 초기화에서 이력을 모르는 경우와 정상적으로 STOP을 본 경우를 구분한다.

- [[30. Notes/Communication/tBUF|tBUF]]는 STOP 뒤 다음 START까지의 최소 간격이다.
- SMBus의 Idle 판정 조건은 I2C의 Busy 설명과 구분해서 읽는다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Bus Busy와 tBUF|I2C의 Bus Busy]]
- [[30. Notes/Protocol/SMBus#CLK LOW를 네 가지로 구분|SMBus의 시간 조건]]
- [[30. Notes/Communication/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
