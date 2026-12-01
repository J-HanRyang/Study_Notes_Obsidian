---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

AVSBus는 Controller가 전원 Target의 목표 전압을 바꾸고 응답·상태를 확인하는 Adaptive Voltage Scaling 인터페이스다.
PMBus 설정·상태 관리와 함께 쓸 수 있지만 별도 신호와 프레임을 사용한다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/avsbus.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: Clock·Command Data →: Controller에서 Target으로 전송. Target Data ←: Target이 응답·Read 데이터·상태를 반환.
<!-- diagram-reading:end -->

Controller는 AVS_Clock과 AVS_CData를 보내고 Target은 AVS_TData로 응답한다.
PMBus Part III Rev.1.5의 AVSBus 동작을 설명한다.
Controller 1개와 Target 1개가 전용 Point-to-point Link로 연결되고 한 Target 안의 여러 출력은 Rail Selector로 고른다.


# 3. 동작과 사용

## 3-wire와 2-wire

| 구성 | 신호 | 가능한 관찰 |
|---|---|---|
| 3-wire | Clock·CData·TData | 명령과 ACK·Read·StatusResponse |
| 2-wire | Clock·CData | 단방향 명령, 반환 ACK 확인 불가 |

Target은 자체적으로 전송을 시작하거나 Clock을 만드는 Controller가 아니다.
3-wire의 Interrupt 요청은 Controller에 Frame을 요청하는 기능과 구분한다.
Clock·CData·TData의 송신 주체가 정해져 있으므로 I2C의 공유 SDA와 같은 방식으로 읽지 않는다.
Part III 1.5의 정상 연결은 풀업이 있어야만 HIGH가 되는 공유 Open-Drain 버스를 전제로 하지 않는다.
예를 들어 I/O 전원이 1.8 V이면 입력 LOW 범위는 0.72 V 이하, HIGH 범위는 1.08 V 이상이다.
두 값 사이의 전압은 안정된 논리 판정 구간으로 사용하지 않는다.

## Frame과 재동기화

| 항목 | 동작 |
|---|---|
| Frame | Controller sub-frame 32 bit + Target sub-frame 32 bit |
| StartCode | 01b |
| 비트 순서 | 각 Field MSB first, 바이트 경계 전제 없음 |
| 오류 검사 | 해당 sub-frame의 CRC-3 |
| Idle | CData HIGH, Clock은 계속되거나 정지할 수 있음 |
| 재동기화 | CData에서 Clock과 함께 연속 1을 34개 수신 |

Clock 정지 상태에서 CData가 HIGH인 시간이 길어지는 것만으로 34개 수신 조건을 만족하지 않는다.
연속 1을 세는 중 0을 받으면 Counter를 0으로 초기화한다.
Controller sub-frame의 CRC 검증이 성공했을 때도 Counter를 초기화한다.
이때 CRC 성공은 통신 비트열이 맞다는 뜻이며 명령의 Rail·데이터·권한까지 유효하다는 뜻은 아니다.
따라서 정상 Frame 끝의 1과 Idle의 1을 무조건 이어 세어 유효한 전송을 중단하지 않는다.

## 명령과 Rail

- Voltage Write는 선택한 Rail의 목표값을 전달한다.
- Read는 선택한 데이터 종류의 값을 돌려받는다.
- Write-and-Hold와 Commit은 보류값과 적용값을 분리해 전압 변경 시점을 제어하는 데 쓰인다.
- Rail 선택, 데이터 종류, 데이터 값은 서로 다른 Field다.
- Voltage·Current·Temperature 등의 단위와 Signed 여부는 데이터 종류별로 확인한다.
- 지원하지 않는 기능과 잘못된 CRC·범위 밖 데이터는 같은 오류로 합치지 않는다.

## 응답과 상태

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/protocol-avsbus-operation.svg|550]]

AVSBus의 전압 명령은 디지털 목표값을 전달한다. CRC가 맞다는 것은 비트열 검사 결과이며 명령의 제어권·Rail·범위가 유효한지는 추가로 판단해야 한다.

Write-and-Hold는 보류값을, Commit은 적용 시점을 구분하게 한다. 정상 응답이 있어도 실제 전압은 전력단의 Slew와 부하 조건에 따라 나중에 도달한다. 2-wire 구성에는 반환 응답 경로가 없다는 한계도 함께 읽는다.
<!-- visual-operation:end -->



TargetAck는 해당 명령에 대한 결과이고 StatusResponse는 요약 상태다.
Idle에서 시작하는 첫 Controller sub-frame과 함께 보이는 상태 전용 응답에는 현재 명령의 ACK가 아직 포함되지 않는 경우가 있다.
응답을 모두 같은 위치의 ACK로 읽지 말고 Frame의 시작 문맥과 종류를 구분한다.
정상 ACK가 보여도 실제 Rail이 이미 목표 전압에 도달했다고 결론 내리지 않는다.

## PMBus 제어권

PMBus는 AVSBus의 설정 제어권을 부여하거나 회수한다.
Read 허용과 Write 제어권은 구분하며 제어권 없는 Write는 적용하면 안 된다.
제어 경로를 바꾸기 전에 목표값을 맞추어 불필요한 전압 변동을 줄인다.
반환 TargetAck·현재 제어 인터페이스·보류값·적용값·측정값을 따로 관찰한다.

## Timing과 DV

Controller→Target은 Controller Rising Edge Launch와 Target Falling Edge Capture를 연결해 읽는다.
Target 반환 Data의 Capture는 Part III 1.5에서 Controller의 Falling 또는 다음 Rising Edge 조건을 확인한다.
실제 Pad에서 Setup·Hold와 왕복 배선 지연을 확인하며 두 장치의 Clock Edge를 같은 시각으로 가정하지 않는다.
CRC 오류·Rail 선택 오류·제어권 없는 Write·Resynchronization·Reset 도중 전송을 서로 다른 시나리오로 검증한다.


# 4. 예시

현재 적용값이 0.9 V인 Rail에 1.0 V를 보류시키는 예를 생각한다.
Write-and-Hold 뒤에는 보류값만 바뀌고 Commit 뒤에는 적용 목표가 바뀌는지 확인한다.
그다음 출력 모델의 Slew와 Settled를 확인한다.
2-wire 구성에서는 반환 ACK가 없으므로 3-wire와 같은 완료 관찰을 가정하면 안 된다.



<!-- visual-example:start -->
## 예제를 읽는 순서

현재 0.9 V인 Rail의 보류값을 1.0 V로 바꾸고 Commit 전후를 비교한다. 보류 Register 변경, 적용 목표 변경, 측정 출력 변경을 서로 다른 관찰점으로 둔다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

- Part III 1.5와 별도 AVSBus 2.1은 같은 상세 프레임으로 취급하지 않는다.
- Part III 1.5의 전용 Target Link에서 RailSel은 여러 외부 Target의 버스 주소가 아니다.
- PMBus의 Low Byte First와 AVSBus의 Field MSB First를 섞지 않는다.
- ACK·Status·Read 값·실제 전압은 관찰 대상이 다르다.
- SMBus Clock LOW Timeout을 AVSBus 재동기화 조건으로 사용하지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/PMBus|PMBus]]
- [[30. Notes/Power/VR Controller|VR Controller]]

# 7. 참고자료

- [[40_PDF/Power Management/PMBus_Part_III_Study_Guide.pdf|PMBus Part III Rev.1.5]]
- [PMBus 공식 규격 안내](https://pmbus.org/current-specifications/)
- [PMBus 공개 구판](https://pmbus.org/specification-archives/)
