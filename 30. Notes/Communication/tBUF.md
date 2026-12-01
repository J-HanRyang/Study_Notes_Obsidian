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

![[_Attachment/notes-diagrams/bus-conditions.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: tBUF 가로 화살표: STOP 뒤 다음 START까지의 시간 구간.
<!-- diagram-reading:end -->

STOP의 SDA 상승부터 다음 START의 SDA 하강까지를 표시한다.
데이터 중간의 HIGH 구간과 다른 시간 항목이다.


# 3. 동작과 사용

- 적용 값은 사용하는 I2C 속도 모드의 규격을 확인한다.
- Standard-mode와 Fast-mode에 같은 최소값을 무조건 적용하지 않는다.




<!-- visual-operation:start -->
## STOP와 다음 START 사이의 버스 여유

![[_Attachment/notes-diagrams/communication-tbuf-operation.svg|550]]

tBUF는 STOP가 끝난 뒤 다음 START까지의 버스 여유 시간이다. 같은 전송의 데이터 비트 사이 간격이나 Repeated START 앞의 시간을 무조건 tBUF라고 부르지 않는다.

핀 두 개가 잠깐 HIGH였다는 사실만으로 측정 시작점을 정하면 데이터 1 구간을 잘못 셀 수 있다. 먼저 STOP와 START라는 버스 경계를 판독한 뒤 시간차를 계산한다.
<!-- visual-operation:end -->

# 4. 예시

I2C Standard-mode는 최소 4.7 µs, Fast-mode는 1.3 µs, Fast-mode Plus는 0.5 µs다.

- Standard-mode의 tBUF 최소는 4.7 µs이고 Fast-mode의 최소는 1.3 µs다.



<!-- visual-example:start -->
## 예제를 읽는 순서

STOP 검출이 10 µs, 다음 START가 15 µs라면 측정 tBUF는 5 µs다. 이 값이 충분한지는 사용 중인 모드의 최소값과 비교해야 하며 모든 모드에 같은 기준을 적용하지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Repeated START 앞에 STOP 뒤 tBUF 규칙을 그대로 적용하지 않는다.
t_SU:STA 등 다른 START 타이밍은 별도로 지켜야 한다.

- [[30. Notes/Communication/Bus-Busy|Bus Busy]]는 진행 중인 전송 상태이며 tBUF는 STOP 이후의 간격이다.
- 데이터 전송 중 SCL과 SDA가 모두 HIGH인 순간만으로 tBUF를 계산하지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Bus Busy와 tBUF|I2C의 tBUF]]
- [[30. Notes/Protocol/SMBus|SMBus]]
- [[30. Notes/Communication/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
