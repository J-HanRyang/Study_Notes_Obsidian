---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

APB는 주변장치 Register의 읽기·쓰기를 SETUP과 ACCESS 두 단계로 처리하는 AMBA Advanced Peripheral Bus다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/apb.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 세로 강조선: PSEL·PENABLE·PREADY가 HIGH인 완료 Edge. ADDR/DATA 박스는 Wait 동안 유지할 한 전송의 값을 뜻한다.
<!-- diagram-reading:end -->

각 열은 다음 상승 Edge 직전까지 유지되는 한 Cycle의 값이다.
SETUP에서 PSEL=1·PENABLE=0, ACCESS에서 PENABLE=1이다.
그림은 ACCESS 첫 Cycle에 PREADY=0이라 기다리고 다음 ACCESS 끝 상승 Edge에서 한 번 완료되는 Write다.


# 3. 동작과 사용

## 어디에 쓰는가

- GPIO·Timer·UART 설정 Register처럼 단순한 제어 접근에 적합하다.
- 하나의 전송을 완료한 뒤 다음 전송의 SETUP으로 넘어가므로 주소와 데이터가 서로 다른 요청으로 Pipeline되는 구조가 아니다.
- 최소 한 SETUP과 한 ACCESS가 필요하므로 Wait 없는 전송도 2 Cycle이 필요하다.

## 주요 신호와 방향

방향은 Master 또는 Bridge를 기준으로 쓴다.

| 신호 | 방향 | 역할 |
|---|---|---|
| PCLK / PRESETn | Clock / Reset | 상승 Edge 기준 전송과 Active-low Reset |
| PADDR | 출력 | 접근 주소 |
| PSELx | 출력 | Decode로 고른 대상 선택 |
| PENABLE | 출력 | ACCESS 단계 표시 |
| PWRITE | 출력 | 1=Write, 0=Read |
| PWDATA / PRDATA | 출력 / 입력 | 쓰기 / 읽기 데이터 |
| PREADY | 입력 | ACCESS 완료 허용 또는 Wait 연장 |
| PSLVERR | 입력 | 완료 전송의 오류 표시 |
| PSTRB | 출력 | 각 Write byte lane의 유효 표시 |

## IDLE → SETUP → ACCESS

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/protocol-apb-operation.svg|550]]

두 번째 칸은 PSEL=1, PENABLE=0인 SETUP이고 다음 칸부터 ACCESS다. ACCESS에서 PREADY가 LOW인 동안 전송이 대기하며, PSEL·PENABLE·PREADY가 모두 HIGH인 에지에 완료된다.

대기 동안 주소·제어와 Write 데이터는 유지한다. 연속 전송도 새 SETUP 단계를 거치므로 PENABLE을 계속 HIGH로 두고 주소만 바꾸는 방식으로 처리할 수 없다.
<!-- visual-operation:end -->



| 단계 | PSEL | PENABLE | 다음 단계 |
|---|---|---|---|
| IDLE | 0 | 0 | 요청이 있으면 SETUP |
| SETUP | 1 | 0 | 다음 Cycle ACCESS |
| ACCESS, Wait | 1 | 1 | PREADY=0이면 ACCESS 유지 |
| ACCESS, 완료 | 1 | 1 | PREADY=1이면 다음 SETUP 또는 IDLE |

PSEL·PENABLE·PREADY가 모두 HIGH인 상승 Edge에서 선택된 전송이 완료된다.
Read에서는 그 Edge의 PRDATA를 샘플링한다.
Wait 동안 PADDR·PWRITE·PSEL·PENABLE과 Write의 PWDATA·PSTRB 같은 관련 신호를 유지한다.
Readback이나 FIFO Pop처럼 부작용이 있는 접근은 Wait Cycle마다 반복 실행되지 않게 완료 조건과 내부 정책을 맞춘다.

## 연속 전송과 다중 Slave

- 같은 Slave를 연속 접근할 때 PSEL은 계속 HIGH일 수 있지만 다음 SETUP에서는 PENABLE을 반드시 내린다.
- 다른 Slave로 접근하면 Decode가 PSEL 대상을 바꾼다.
- 선택된 Slave의 PREADY·PRDATA·PSLVERR만 응답 Mux를 통해 Master로 돌아온다.
- 선택되지 않은 Slave는 공유 PENABLE이 HIGH여도 자기 전송으로 취급하지 않는다.

## 버전과 Byte Write

| 버전 | 이 노트에서 구분할 기능 |
|---|---|
| APB2 | 기본 SETUP·ACCESS, PREADY·PSLVERR 없음 |
| APB3 | PREADY·PSLVERR 추가 |
| APB4 | PSTRB·PPROT 추가 |
| APB5 | Wake-up·사용자 신호·선택적 보호 확장 등, 채택 기능 확인 필요 |

32-bit APB4에서 PSTRB[n]은 PWDATA[8n +: 8]을 유효하게 만든다.
Read 전송에서는 PSTRB를 모두 LOW로 둔다.
PSTRB는 byte lane을 선택하며 유효 주소 검사, Register 접근 권한, Reserved 영역 처리를 대신하지 않는다.

## 오류 응답과 기능 결과

- PSLVERR는 선택된 완료 Cycle에서 의미가 있다.
- 미지원 주소·RO Write 등의 처리 정책은 Slave 명세로 정한다.
- 버스 오류 응답만으로 내부 Register가 반드시 이전 값으로 Rollback됐다고 가정하지 않는다.
- VIP의 Protocol 검사와 Register 모델의 기능 검사는 역할이 다르다.


# 4. 예시

32-bit RW Register가 0x1122_3344이고 PWDATA=0xAABB_CCDD, PSTRB=0010이면 완료 후 기대값은 0x1122_CC44다.
ACCESS 첫 Cycle의 PREADY=0이면 갱신을 완료로 집계하지 않고 PREADY=1인 완료 Edge에 한 번 반영한다.
Write 후 Read에서 PRDATA를 완료 Edge에 읽어 기대값과 비교한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

그림에서는 ACCESS 세 칸 중 앞의 두 칸이 Wait이고 마지막 칸에 완료된다. PREADY가 SETUP에서 HIGH여도 그 시점에 전송 완료를 세지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

PENABLE만 보고 Write를 실행하면 선택되지 않은 Slave나 Wait에서 잘못 갱신할 수 있다.
PSTRB를 추가해도 주소 Decode는 필요하다.
PSLVERR 검사는 완료 조건과 함께 수행하며, PREADY=0인 동안의 값으로 전송 성공·실패를 확정하지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/AMBA|AMBA]]
- [[30. Notes/Protocol/AHB-Lite|AHB-Lite]]

# 7. 참고자료

- [Arm APB IHI 0024D](https://documentation-service.arm.com/static/60d5b505677cf7536a55c245)
- [[40_PDF/AMBA/APB_GPIO_Complete_Workbook.pdf|관련 PDF]]
