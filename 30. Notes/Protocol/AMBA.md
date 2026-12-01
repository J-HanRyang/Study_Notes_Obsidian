---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

AMBA는 SoC 내부의 CPU·메모리·주변장치를 연결하기 위한 Arm의 인터페이스 규격 계열이며 하나의 단일 버스 이름이 아니다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/amba.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: 요청이 전달되는 인터페이스의 연결 방향. 실제 Read 데이터와 완료·오류 응답은 반대 방향으로 돌아온다.
<!-- diagram-reading:end -->

CPU 요청은 Interconnect의 주소 해석을 거쳐 SRAM 또는 APB Bridge로 간다.
Bridge는 상위 버스 전송을 APB의 SETUP·ACCESS로 바꾸고 주소에 맞는 GPIO·UART·Timer를 선택한다.
그림의 선은 인터페이스 연결을 요약하며 모든 신호를 하나의 물리 선으로 묶었다는 뜻은 아니다.

![[_Attachment/notes-diagrams/amba-multimaster.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: CPU·DMA의 요청이 Slave 쪽으로 전달되는 방향. 같은 Slave를 동시에 요청하면 Interconnect가 사용 순서를 정한다.
<!-- diagram-reading:end -->

CPU와 DMA가 서로 다른 Slave를 접근하는 경우와 같은 Slave를 두고 경쟁하는 경우를 나누어 본다.
별도 경로의 병렬 처리 가능 여부는 Interconnect 구현과 Slave의 수락 능력에 달려 있다.


# 3. 동작과 사용

## 왜 여러 종류가 필요한가

CPU의 연속 메모리 접근과 GPIO 설정 Register의 한 번 쓰기는 요구 처리량과 구현 비용이 다르다.
메모리 경로에는 요청을 겹쳐 보내는 구조가 유리하고, 작은 주변장치에는 단순한 제어가 유리하다.

| 인터페이스 | 기본 특징 | 먼저 볼 동작 |
|---|---|---|
| APB | 주소·제어·데이터를 SETUP과 ACCESS에서 유지 | 선택된 Register 한 번 읽기·쓰기 |
| AHB-Lite | 주소 단계와 이전 데이터 단계를 겹침 | HTRANS와 HREADY로 단계 대응 |
| AXI4-Lite | 주소·데이터·응답을 독립 채널로 전송, 단일 beat | AW/W 각각의 수락과 B 응답 |
| AXI4 | Burst·ID 등 높은 처리량을 위한 기능 | 채널별 handshake와 요청·응답 대응 |

## Master, Slave, Interconnect와 Bridge

- Master는 접근을 시작하고 Slave는 선택된 접근에 응답한다.
- Interconnect는 주소 Decode, 경로 선택, 여러 요청의 중재와 응답 반환을 맡을 수 있다.
- Bridge는 서로 다른 프로토콜 사이를 변환한다.
- 신호 이름이 달라진다는 이유만으로 단순 배선 연결을 Bridge라고 부르지는 않는다.

## 1:1, 1:N과 N:N

| 연결 | 필요한 구조 | 읽을 때의 핵심 |
|---|---|---|
| 1 Master : 1 Slave | 직접 연결 또는 작은 인터페이스 로직 | 어느 Edge에 요청이 수락되는가 |
| 1 Master : N Slaves | 주소 Decode와 응답 Mux | 선택 신호와 돌아오는 응답의 대상이 같은가 |
| N Masters : N Slaves | Interconnect의 경합 처리·라우팅 | 같은 Slave에 동시에 접근하면 누가 먼저 수락되는가 |

APB의 PSEL 여러 개는 여러 Master의 중재 신호가 아니다.
여러 상위 Master가 같은 APB 구간을 이용하면 Bridge 앞이나 내부에서 접근을 직렬화한다.
AHB-Lite는 한 버스 구간에서 단일 Master를 가정하지만 여러 Master 포트를 가진 시스템은 Multi-layer Interconnect로 구성할 수 있다.

## 주소와 Register

- CPU가 0x4000_0004를 쓰면 Decode가 특정 주변장치를 고르고 주변장치 내부에서 Offset 0x04를 해석한다.
- Register의 Reset 값, RW·RO·W1C 속성, 예약 주소와 IRQ 부작용은 주변장치 명세다.
- 버스가 정상 완료됐다는 사실과 주변장치 기능이 올바르다는 사실을 나누어 검증한다.




<!-- visual-operation:start -->
## 고속 경로와 제어 Register 경로

![[_Attachment/notes-diagrams/protocol-amba-operation.svg|550]]

AMBA는 하나의 신호 규격 이름이 아니라 AXI·AHB·APB 등을 포함하는 인터페이스 계열이다. 고속 데이터 경로와 단순한 주변장치 Register 경로는 필요한 처리량과 제어 복잡도가 다르다.

Bridge는 주소만 전달하는 전선이 아니라 양쪽 프로토콜의 단계·대기·응답을 연결한다. 주소 Decode로 대상을 찾는 것과 여러 요청자의 동시 접근을 중재하는 것은 별개의 기능이다.
<!-- visual-operation:end -->

# 4. 예시

CPU가 GPIO 출력값을 1로 쓰는 예에서는 상위 요청, Bridge의 APB 전송, GPIO Register 갱신, 실제 출력 핀 변화를 차례로 연결한다.
APB Monitor는 완료된 Write를 관찰하고 Scoreboard는 허용된 Register 속성에 따라 기대값을 갱신한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

CPU가 제어 Register를 쓰고 DMA가 메모리로 데이터를 옮기는 시스템을 생각한다. 같은 AMBA 기반이어도 주변장치 쪽은 APB, 메모리 쪽은 더 높은 처리량의 인터페이스를 사용할 수 있다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

AMBA 3·4·5라는 계열 이름과 APB3·4·5, AHB-Lite·AHB5 등의 인터페이스 버전을 같은 숫자 체계로 읽지 않는다.
AHB-Lite에 APB의 SETUP·ACCESS 상태를 적용하거나 AXI-Lite에 APB의 묶인 주소·데이터 수락을 적용하지 않는다.

# 6. 관련 노트

- [[30. Notes/Protocol/APB|APB]]
- [[30. Notes/Protocol/AHB-Lite|AHB-Lite]]

# 7. 참고자료

- [Arm APB IHI 0024D](https://documentation-service.arm.com/static/60d5b505677cf7536a55c245)
- [Arm AHB-Lite IHI 0033A](https://documentation-service.arm.com/static/5f914801f86e16515cdc2a27)
- [Arm AXI IHI 0022H](https://developer.arm.com/documentation/ihi0022/h/)
