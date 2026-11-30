---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

tBUF는 STOP 조건과 다음 START 조건 사이에 요구되는 최소 Bus Free 시간이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/bus-conditions.svg|1100]]

STOP의 SDA 상승부터 다음 START의 SDA 하강까지를 표시한다.
데이터 중간의 HIGH 구간과 다른 시간 항목이다.

# 3. 동작과 사용

- 적용 값은 사용하는 I2C 속도 모드의 규격을 확인한다.
- Standard-mode와 Fast-mode에 같은 최소값을 무조건 적용하지 않는다.

# 4. 예시

I2C Standard-mode는 최소 4.7 µs, Fast-mode는 1.3 µs, Fast-mode Plus는 0.5 µs다.

- Standard-mode의 tBUF 최소는 4.7 µs이고 Fast-mode의 최소는 1.3 µs다.

# 5. 헷갈리는 점

Repeated START 앞에 STOP 뒤 tBUF 규칙을 그대로 적용하지 않는다.
t_SU:STA 등 다른 START 타이밍은 별도로 지켜야 한다.

- [[30. Notes/Communication/Bus Control/Bus-Busy|Bus Busy]]는 진행 중인 전송 상태이며 tBUF는 STOP 이후의 간격이다.
- 데이터 전송 중 SCL과 SDA가 모두 HIGH인 순간만으로 tBUF를 계산하지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#Bus Busy와 tBUF|I2C의 tBUF]]
- [[30. Notes/Protocol/Serial/SMBus|SMBus]]
- [[30. Notes/Communication/Bus Control/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus Control/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
