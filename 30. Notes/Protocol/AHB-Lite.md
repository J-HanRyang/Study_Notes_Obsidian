---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

AHB-Lite는 한 버스 구간의 단일 Master가 주소 단계와 데이터 단계를 겹쳐 전송하는 AMBA 인터페이스다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/ahb.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 각 열은 한 Cycle이며 아래 Data는 앞서 수락한 주소에 대응한다. Data A와 Address B가 같은 Cycle에 겹치는 Pipeline 구조다.
<!-- diagram-reading:end -->

Cycle 2에서는 주소 B와 데이터 A가 함께 보인다.
데이터 단계의 Slave 선택은 현재 보이는 주소 B가 아니라 앞서 수락된 주소 A에 대응해야 한다.
그림은 Wait 없는 경우이며 HREADY=0이면 현재 데이터 완료와 다음 주소 수락이 함께 늦어진다.


# 3. 동작과 사용

## 주요 신호

| 신호 | 주체 | 의미 |
|---|---|---|
| HCLK / HRESETn | 시스템 | 상승 Edge Clock / Active-low Reset |
| HADDR / HWRITE | Master | 주소 / 1=Write, 0=Read |
| HTRANS | Master | IDLE·BUSY·NONSEQ·SEQ 전송 종류 |
| HSIZE / HBURST | Master | beat 크기 / Burst 종류 |
| HWDATA | Master | 이전에 수락된 주소에 대응하는 Write 데이터 |
| HSELx | Decoder | 주소 단계의 Slave 선택 |
| HRDATA / HRESP | Slave | Read 데이터 / OKAY·ERROR |
| HREADYOUT | 각 Slave | 그 Slave의 데이터 단계 완료 또는 연장 |
| HREADY | 응답 경로 | 현재 데이터 단계에서 선택된 완료 상태 |

## HTRANS를 읽는 순서

| 값 | 이름 | 의미 |
|---|---|---|
| 00 | IDLE | 유효 데이터 전송 없음 |
| 01 | BUSY | Burst를 유지하며 다음 유효 beat를 지연 |
| 10 | NONSEQ | 단일 전송 또는 Burst 첫 유효 beat |
| 11 | SEQ | Burst의 후속 유효 beat |

Slave는 자기 HSEL이 HIGH이고 HTRANS[1]=1인 주소를 HREADY=1인 상승 Edge에 수락한다.
IDLE·BUSY를 일반 데이터 beat로 저장하면 안 된다.
NONSEQ는 숫자 주소가 불연속이라는 뜻만을 나타내지 않고 첫 유효 전송을 구분한다.

## Pipeline과 Wait

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/protocol-ahb-lite-operation.svg|550]]

C1 끝의 HREADY=1에서 주소 A가 수락되고 C2부터 A의 데이터 단계가 시작된다. 동시에 B 주소를 제시하지만 C2·C3의 HREADY=0 동안에는 아직 수락되지 않아 그대로 유지한다. C4 끝에 A 데이터가 완료되면서 B 주소도 수락된다.

C5의 데이터는 현재 주소 핀에 보이는 IDLE이 아니라 앞서 수락된 B에 대응한다. 완료 행은 유효한 데이터 단계의 완료 사건만 표시한다. 각 칸은 한 Clock 구간이고 판단 시점은 칸 끝의 Edge다.
<!-- visual-operation:end -->



- A 주소가 수락되면 다음 Cycle은 A 데이터 단계다.
- 그 Cycle에 Master는 다음 B 주소를 제시할 수 있다.
- HREADY=0이면 A는 미완료이고 B도 아직 수락되지 않는다.
- 일반 유효 전송의 주소·제어와 Write 데이터를 Wait 규칙에 맞게 유지한다.
- 응답 Mux는 데이터 단계에 맞춰 보관한 Slave 선택으로 HRDATA·HRESP·HREADYOUT을 고른다.
- Reset·IDLE·BUSY·ERROR의 특수 전이까지 모든 신호가 무조건 불변이라는 단일 규칙으로 처리하지 않는다.

## 전송 크기와 Burst

HSIZE=0·1·2는 각각 1·2·4 byte beat를 뜻한다.
지원 버스 폭 이하의 크기와 그 크기에 맞는 주소 정렬을 확인한다.
HBURST는 SINGLE·INCR·WRAP4·INCR4 등 Burst 방식을 지정한다.
Burst는 여러 beat로 구성되지만 각 beat의 완료는 HREADY로 확인한다.
기본 AHB-Lite Burst는 1 KB 주소 경계를 넘지 않도록 구성한다.

## 2-Cycle ERROR

| Cycle | HRESP | HREADY | 의미 |
|---|---|---|---|
| 오류 응답 첫 Cycle | ERROR | 0 | 오류를 알리고 다음 주소 진행 정리 시간 확보 |
| 오류 응답 둘째 Cycle | ERROR | 1 | 오류 전송 완료 |

OKAY에 Wait를 넣는 것과 2-Cycle ERROR를 구분한다.
이미 Pipeline에 제시된 다음 요청을 처리하는 Master의 취소·전환 규칙도 함께 확인한다.
AHB-Lite에는 원래 다중 Master AHB의 SPLIT·RETRY 응답을 가져오지 않는다.


# 4. 예시

4-byte INCR4가 0x20에서 시작하면 주소는 0x20·0x24·0x28·0x2C다.
첫 beat는 NONSEQ, 뒤의 유효 beat는 SEQ다.
두 번째 beat에서 HREADY가 한 Cycle LOW이면 그 beat의 완료와 다음 주소 수락이 한 Cycle 늦어진다.
Scoreboard는 현재 HADDR과 HWDATA를 곧바로 짝짓지 않고 수락한 주소를 데이터 단계까지 보관한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

주소 A를 내보낸 다음 주기에 주소 B가 보이더라도 그때의 데이터는 A에 해당할 수 있다. Scoreboard는 현재 주소 핀 값만 보지 말고 수락된 주소 단계와 완료된 데이터 단계를 연결한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

HREADYOUT은 Slave별 출력이고 HREADY는 현재 데이터 단계의 선택된 응답 경로다.
AHB-Lite의 단일 Master 조건이 SoC 전체에 CPU 하나만 연결할 수 있다는 뜻은 아니다.
APB처럼 같은 전송의 SETUP·ACCESS를 반복하는 구조로 이해하면 Pipeline 대응이 틀어진다.

# 6. 관련 노트

- [[30. Notes/Protocol/AMBA|AMBA]]
- [[30. Notes/Protocol/APB|APB]]

# 7. 참고자료

- [Arm AHB-Lite IHI 0033A](https://documentation-service.arm.com/static/5f914801f86e16515cdc2a27)
- [[40_PDF/AMBA/AHB_Lite_Study_Guide.pdf|관련 PDF]]
