---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

SVI3는 AMD 프로세서가 VR 장치에 전압·전력 상태를 요청하고 Telemetry와 명령 응답을 받는 직렬 인터페이스다.
여기서는 Rev.2.00의 명령·응답 구조를 설명한다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/svi3.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: SVTO→SVTI 화살표: 먼 Target에서 CPU로 가는 반환 데이터. 위쪽 SVC/SVD 배선은 모든 Target이 관찰하는 공통 명령 경로다.
<!-- diagram-reading:end -->

명령 경로의 공유 연결과 CPU 방향의 Telemetry 전달 경로를 분리했다.
장치의 물리적 순서, 논리 주소, 보고 대상과 응답 대상은 각각 구분한다.


# 3. 동작과 사용

## 전원 시스템에서 하는 일

- SVI3는 CPU가 VR Controller에 목표 전압과 전력 상태를 요청하고 상태 정보를 받는 직렬 인터페이스다.
- 전원 생성 흐름은 `CPU → SVI3 → VR Controller → PWM → DrMOS → 인덕터·커패시터 → CPU Rail`이다.
- SVI3 명령 수신, VR의 목표값 갱신, 실제 출력 전압 도달은 각각 다른 단계다.
- SVI2와 같은 계열이지만 신호·프레임·명령이 같다고 가정하지 않는다.
- 공통 명령선에서는 선택되지 않은 Target도 Frame과 CRC를 검사하므로 비선택 Target의 전송 오류가 최종 응답에 반영될 수 있다.

## 신호와 전원 영역

- `SVC`는 CPU에서 VR 장치로 전달되는 직렬 Clock이다.
- `SVD`는 CPU에서 VR 장치로 전달되는 명령 Data다.
- `SVTI`와 `SVTO`는 장치 사이의 Telemetry 입력과 출력을 연결하는 경로다.
- 여러 VR 장치가 SVC·SVD 명령 경로를 공유하더라도 각 장치는 명령의 대상인지 해석해야 한다.
- Telemetry 경로는 장치를 거쳐 CPU 방향으로 돌아오는 Daisy-chain이 될 수 있다.
- Daisy-chain의 물리적 순서와 프로토콜 주소는 별개의 개념이다.
- `VCC`는 VR Controller 자체의 동작 전원이고 `VDDIO`는 SVI3 신호의 전압 기준이다.
- `VOUT`은 VR이 CPU에 공급하는 출력 전압이므로 VCC나 VDDIO와 혼동하지 않는다.
- VCC 또는 VDDIO가 유효하지 않은 동안의 신호 구동과 Reset 동작은 DUT 전원 사양을 따른다.

## 명령을 해석하는 순서

- Command Body의 `VIDSEL`과 `ADRSEL`을 순서대로 해석한다.
- `VIDSEL=1`이면 대상 주소와 VID 코드를 포함한 전압 요청으로 해석한다.
- `VIDSEL=0, ADRSEL=1`이면 장치 선택과 관련된 Address Command로 해석한다.
- 두 선택 비트가 모두 0이면 뒤의 Command Type으로 명령 종류를 구분한다.
- VID Body는 `VIDSEL 1비트 + 장치 주소 6비트 + VID 9비트`다.
- Address Body는 `VIDSEL 1비트 + ADRSEL 1비트 + 장치 주소 6비트`다.
- 예를 들어 T3를 고르는 Address Body는 `0 1 000011`이므로 8-bit 값 `0x43`이다.
- VID는 목표 전압 코드다.
- Type 1 예에서 T3와 VID `0x083`을 묶은 Body는 `0x8683`이고 목표 전압은 0.900 V다.
- Type 1과 Type 2의 코드 범위·환산은 다르므로 Type 1 예시를 Type 2에 그대로 적용하지 않는다.
- SVI3 장치 주소는 VR 장치를 선택하고 Register 주소는 선택된 장치 내부의 항목을 선택한다.
- Register는 RW·RO·W1C 등의 속성에 따라 같은 Write 데이터라도 효과가 다르다.
- 예를 들어 W1C 상태 비트에 1을 쓰면 해당 비트가 지워지므로 일반 RW처럼 전송값을 그대로 저장하는 모델을 쓰면 안 된다.

## 전력 상태, Rail과 Phase

- SVI3의 PSI 명령은 VR의 전력 상태를 변경하는 명령의 맥락이다.
- [[30. Notes/Power/PSI|Power Sequence Interface]]로 부르는 Main/Sub PMIC 간 PSI와는 다른 뜻이다.
- 하나의 VR 장치가 여러 Rail을 제어하고 하나의 Rail에 여러 Phase를 붙일 수 있다.
- Rail은 부하에 공급되는 하나의 출력 전압이고 Phase는 그 Rail의 전류를 분담하는 스위칭 경로다.
- 명령의 대상 장치, Rail과 Phase를 같은 번호 체계라고 가정하지 않는다.
- Phase마다 PWM·전력단·인덕터가 있고 같은 Rail에서 전류가 합쳐질 수 있다.

## Telemetry, ACK와 오류

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/protocol-svi3-operation.svg|550]]

명령 수신과 반환 Telemetry가 동시에 진행될 수 있어 선 위의 순서만 보고 모든 패킷을 일대일로 대응시키면 안 된다. 값을 만든 장치와 Daisy-chain에서 그 값을 전달한 장치도 구분한다.

Read 요청을 수락했다는 ACK와 실제 Readback 값을 보고하는 사건은 다르다. 여러 Target이 섞인 Stream은 Target별 성공·실패와 이미 실행된 쓰기의 부작용을 독립적으로 추적한다.
<!-- visual-operation:end -->



- Telemetry는 전압·전류·온도 같은 측정 항목과 그 값을 CPU 방향으로 전달한다.
- Telemetry Index는 보고하는 측정 항목을 구분하는 값이며 내부 SFR 주소와 같은 개념이 아니다.
- Daisy-chain에서는 값을 만든 장치와 그 값을 다음 단계로 전달하는 장치를 구분한다.
- ACK는 명령 수신 또는 처리 결과를 나타내며 실제 출력 전압 도달을 단독으로 보증하지 않는다.
- CRC는 전송 중 비트 오류를 검출하며 CRC 오류 명령은 실행하지 않고 Communication Error를 응답에 반영한다.
- CRC는 정상이지만 미지원 명령이나 잘못된 Offset·Payload이면 Invalid Command로 구분한다.
- 실패한 명령을 실행하지 않는 것과 그 전에 성공한 명령까지 되돌리는 것은 다르다.
- Telemetry와 명령 ACK는 같은 반환 경로를 사용할 수 있으므로 패킷 종류와 요청의 대응 시점을 확인한다.
- 실제 측정값, 목표값, 응답 상태는 서로 다른 항목으로 기록한다.

## 초기화와 연속 명령

- 초기화에서는 VCC·VDDIO 안정, Reset 해제, SVC 시작, 초기화 명령의 순서를 구분한다.
- SVC를 시작하기 전의 전원 안정 대기와 SVC 시작 뒤의 준비 Clock은 다른 시간 조건이다.
- SVC가 정지한 상태와 동작 중 Clock이 멈춘 상태는 Timeout 판정에서 구분한다.
- Back-to-Back 전송에서는 각 명령의 끝과 다음 명령의 시작을 규격의 경계 규칙으로 찾는다.
- 모든 명령에 동일한 Idle 간격이나 동일한 START·END 구성을 반복한다고 단정하지 않는다.
- SVC 시작 뒤 SVD를 관측하기 전에 최소 8 Clock의 준비 구간을 둔다.
- 예를 들어 SVC가 20 MHz이면 8 Clock은 400 ns이며, 이 값은 VDDIO 전원 안정 대기 전체를 뜻하지 않는다.
- Global Initialization은 일반 ACK 대신 Enumeration 반환 절차로 체인 길이와 주소를 정한다.
- Terminal이 START 뒤 0을 하나 보내고 앞 Target들이 0을 하나씩 추가하면 CPU는 연속 0의 개수로 Target 수를 센다.
- CPU가 전체 개수를 Address Packet에 담으면 각 Target은 그 값에서 자기 Offset을 빼 주소를 정한다.
- CRC를 사용하는 일반 Frame은 START `01`, 명령 Body, CRC-3, END `10` 순서다.

### Back-to-Back ACK와 Telemetry 예시

- 예를 들어 Controller가 T4 Read와 T6 Read를 하나의 Back-to-Back Stream으로 보낸다.
- T5가 보고 중이면 T6 쪽에서 온 ACK가 T5의 Telemetry 패킷 경계에 삽입되어 전달될 수 있다.
- 그 ACK가 T4를 지나갈 때 T4의 명령 결과가 반영되며 Controller에서는 Stream에 대응하는 최종 ACK를 관찰한다.
- Controller 쪽 반환선에서는 예를 들어 `T5 보고 1 → 최종 ACK → T5 보고 2` 순서로 보일 수 있다.
- T5 송신 시점과 Controller 수신 시점은 Daisy-chain 전달 지연만큼 차이가 날 수 있다.
- 다음 독립 Command Stream은 앞선 Stream의 최종 ACK를 받은 뒤 시작한다.
- 최종 ACK는 Command Stream의 응답 경계이고 기존 Telemetry의 종료 표시가 아니다.
- Global 명령은 일반 B2B Stream에 끼워 넣지 않고 별도 전송으로 보낸다.
- DV에서는 명령 Stream, 반환 패킷 경계, 기존 Telemetry 종료를 각각 관찰한다.

### 명령 실행과 Register Readback

- 같은 대상에 Write A, Read B, Write C를 연속으로 보내고 Read B에서 NACK가 발생하면 완료된 Write A의 효과는 남고 뒤의 Write C는 실행되지 않는다.
- Controller가 전체 Stream을 재전송하면 Write A도 다시 실행될 수 있으므로 쓰기의 부작용을 확인한다.
- 성공한 Register Read는 보고할 요청을 남기고 Readback 값은 이후 Global Telemetry Request에 따른 보고 차례에 전송된다.
- 한 대상에 Telemetry Request 전에 여러 번 Read를 요청하면 가장 최근 요청이 보고 대상으로 남는다.

## DV에서 확인할 흐름

- Monitor는 SVC의 정의된 샘플링 시점에서 SVD와 Telemetry를 수집한다.
- 명령 해석은 VIDSEL, ADRSEL, Command Type, 대상 주소 순으로 검증한다.
- 장치 주소와 Register 주소를 서로 바꾸어 해석하지 않는지 확인한다.
- CRC 오류와 잘못된 명령이 목표 전압이나 SFR을 갱신하지 않는지 확인한다.
- Daisy-chain의 중간 장치가 Telemetry를 전달할 때 데이터와 응답 순서가 유지되는지 확인한다.
- VCC·VDDIO·Reset 순서를 바꾼 시나리오에서는 주소 선택 상태, 수신 비트 Counter, Pending Readback, 목표 Register가 각각 어떻게 초기화되는지 나누어 관찰한다.
- VID 요청이 반영된 뒤 실제 출력의 Slew와 안정화는 [[30. Notes/Power/VR Controller|VR Controller]] 및 전력단 모델의 검증 범위와 연결한다.


# 4. 예시

T5가 Telemetry를 보고하는 동안 T4·T6을 대상으로 명령을 보낸 사례에서는 보고 데이터의 소유자와 ACK에 결과를 반영하는 대상을 따로 기록한다.
Monitor는 Stream 경계와 패킷 종류를, Scoreboard는 명령별 SFR 부작용과 Readback 요청 상태를 확인한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

T5가 Telemetry를 보고하는 중 T4·T6에 명령을 보냈다면 T5 데이터의 소유자와 ACK에 결과를 반영하는 Target 목록을 따로 기록한다. 최종 ACK를 기존 Telemetry 전체의 종료 표시로 해석하지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

ACK는 Command 응답이고 Telemetry는 반환 데이터이므로 개수를 일대일로 세지 않는다.
Read 명령의 ACK와 실제 Readback 데이터 수신도 서로 다른 사건이다.
B2B에서 NACK를 낸 Target은 실패한 명령과 자기 후속 명령을 실행하지 않지만 앞서 성공한 Write까지 되돌리지는 않는다.
여러 Target이 섞인 Stream은 Target별 결과를 따로 추적해야 하며 한 Target의 실패를 모든 Target의 전체 취소로 해석하지 않는다.

# 6. 관련 노트

- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/DrMOS|DrMOS]]
- [[30. Notes/Power/PSI|Power Sequence Interface]]

# 7. 참고자료

- [[40_PDF/Power Management/SVI3_Detailed_Study.pdf|관련 PDF]]
