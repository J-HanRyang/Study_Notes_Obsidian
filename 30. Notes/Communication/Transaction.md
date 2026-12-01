---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Transaction은 요청을 시작해 전송·응답·종료를 묶어 해석하는 통신 작업 단위다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/read-word.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 칸은 왼쪽부터 전송 순서이고 Master/Slave는 구동 주체다. Master=Controller, Slave=Target이며 ACK 주체는 구간마다 바뀐다.
<!-- diagram-reading:end -->

그림의 SMBus Read Word는 명령 쓰기와 Sr 뒤 읽기를 한 결합 Transaction으로 다룬다.
각 주소·데이터 바이트와 ACK는 그 안의 구성 요소다.


# 3. 동작과 사용

- SMBus에서는 START부터 결합된 데이터·Repeated START 등을 거쳐 STOP까지의 형식을 읽는다.




<!-- visual-operation:start -->
## 버스 전송과 장치 동작 완료를 분리

![[_Attachment/notes-diagrams/communication-transaction-operation.svg|550]]

Transaction은 주소, 제어 정보, 데이터와 종료 조건을 묶어 읽는 단위다. 단순한 바이트 하나와 같지 않으며 결합 전송은 중간에 Repeated START를 포함할 수 있다.

전송이 끝나도 장치의 내부 변환이나 전압 전환은 계속될 수 있다. 버스 Monitor가 보는 완료와 기능 모델이 보는 완료를 분리하면 통신 성공을 기능 완료로 착각하지 않는다.
<!-- visual-operation:end -->

# 4. 예시

AddrW와 Cmd를 쓴 뒤 Sr·AddrR로 전환해 Lo·Hi를 읽는 전체 작업을 한 건으로 기록할 수 있다.

- Read Word는 명령 Write와 데이터 Read를 Sr로 연결한 하나의 결합 작업이다.



<!-- visual-example:start -->
## 예제를 읽는 순서

전압 설정 명령을 ACK와 STOP까지 정상 전송한 경우 버스 거래는 끝났을 수 있다. 실제 출력이 목표에 도달했는지는 Status나 측정값과 별도 시간 조건으로 확인한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Transaction의 정확한 경계와 완료 계약은 프로토콜과 TB 설계마다 다르다.
UVM item 한 개가 반드시 바이트 하나 또는 전체 Transaction 하나와 같지는 않다.

- 바이트 하나나 Clock 한 주기와 같지 않다.
- 코드 API가 쓰는 Transaction 단위는 정의를 따로 확인한다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Register 읽기 예시|I2C Read]]
- [[30. Notes/Protocol/SMBus#대표 전송을 먼저 읽기|SMBus Read]]
- [[30. Notes/Communication/Repeated-START|Repeated-START]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
