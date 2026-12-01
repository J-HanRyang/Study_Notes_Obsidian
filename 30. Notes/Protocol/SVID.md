---
type: protocol
domain: Protocol
tags:
  - protocol
cssclasses:
  - notes-study-note
---

# 1. 뜻

SVID는 Intel 프로세서가 VR에 VID·전력 상태를 요청하고 Register 및 응답을 읽는 직렬 전압 제어 인터페이스다.
여기서는 Rev.1.7의 Frame·명령·응답을 설명한다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/svid.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: VCLK·VDIO·ALERT# 라벨이 각 배선의 신호 이름이다. VDIO는 요청 때 CPU가, 응답 때 선택된 VR이 구동한다.
<!-- diagram-reading:end -->

CPU가 VCLK를 제공하고 VDIO는 요청·응답 구간에 따라 구동 주체가 바뀐다.
ALERT#는 별도의 공유 알림선이며 누가 원인을 만들었는지는 상태 읽기로 확인한다.


# 3. 동작과 사용

## 신호와 주소

- Intel SVID는 CPU가 VR에 목표 전압을 요청하고 상태를 읽는 직렬 인터페이스다.
- CPU가 VCLK를 제공하고 요청 시 CPU가, 응답 시 선택된 VR이 공유 VDIO를 구동한다.
- Turnaround 동안 송신자가 선을 해제해 다음 송신자가 구동권을 넘겨받는다.
- 4비트 주소로 논리적 VR 대상을 고르며 한 칩이 여러 레일 주소를 사용할 수 있다.

## 전압 요청과 알림

- SetVID는 요청에 담긴 VID를 목표로 사용하고 SetWP는 대상에 미리 저장한 Working Point의 VID를 선택한다.
- CPU는 명령 응답을 확인한 뒤 전압 전환 완료 등 상태 변화가 보고되면 GetReg로 Status1을 읽는다.
- 여러 VR이 ALERT#를 공유하면 한 VR이 해제한 뒤에도 다른 VR이 LOW를 유지할 수 있다.

## 응답과 명령 코드

- All-Call에서는 여러 대상의 응답이 open-drain 선에서 비트별로 합쳐질 수 있다.
- 두 대상이 각각 10과 01을 구동하면 CPU는 00을 관찰하므로 응답만으로 각 대상 결과를 복원할 수 없다.
- 이 노트의 00h는 확장 명령이며 확장 인덱스와 데이터를 추가로 전달한다.
- CPU→VR 요청과 VR→CPU 응답은 같은 VDIO를 사용하므로 Turnaround에서 이전 송신자가 선을 해제해야 한다.

## 명령과 응답을 분리해 읽기

| 항목 | 해석할 질문 |
|---|---|
| 대상 주소 | 어느 VR 또는 Rail인가 |
| Command | SetVID·SetWP·GetReg 중 어떤 동작인가 |
| Data | VID 코드인가 Register 선택인가 |
| Response | 요청이 수용됐는가, 재시도나 오류 처리가 필요한가 |
| ALERT#와 Status | 전압 전환 완료 또는 다른 사건의 원인은 무엇인가 |

VID 값은 실제 단위 전압으로 환산하고, 응답 성공과 출력 안정화 시간을 따로 측정한다.
다수 응답이 합쳐진 경우 최종 비트열만으로 개별 VR의 모든 상태를 복원할 수 있다고 가정하지 않는다.

## Rev.1.7 명령과 Payload

명령 코드는 5비트이고 Payload는 VID·전력 상태·Register 인덱스 등 명령에 따라 의미가 달라진다.

| 코드 | 명령 | Payload와 목적 |
|---|---|---|
| 00h | Extended Command | 확장 인덱스와 데이터, 기본 요청과 다른 구성 |
| 01h | SetVID_Fast | 목표 VID, 빠른 전환 |
| 02h | SetVID_Slow | 목표 VID, 느린 전환 |
| 03h | SetVID_Decay | 낮은 목표 VID, 부하에 따른 하강 |
| 04h | SetPS | 전력 상태 요청 |
| 05h | SetRegADR | 같은 Rail의 Register Write 포인터 선택 |
| 06h | SetRegDAT | 선택된 Write 포인터의 데이터 |
| 07h | GetReg | Register 인덱스, ACK 뒤 반환 데이터와 Parity |
| 08h | Test Mode | 벤더별 시험 동작 |
| 09h | SetWP | 저장된 Working Point 선택과 전환 옵션, 지원 세대 확인 |

## 요청과 응답의 단계

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/protocol-svid-operation.svg|550]]

요청과 응답이 공유 VDIO를 사용하므로 송신 주체가 바뀌는 구간이 필요하다. CPU가 구동을 계속한 채 VR이 반대 값을 구동하면 응답 비트를 올바르게 관측할 수 없다.

응답 수락 뒤에는 명령 종류에 따라 Register 효과나 전압 전환이 진행된다. 공유 ALERT#는 여러 원인이 합쳐질 수 있어 핀 LOW만으로 장치와 원인을 모두 알 수 없다.
<!-- visual-operation:end -->



| 단계 | 구동·해석 |
|---|---|
| CPU 요청 | START·Rail 주소·명령·Payload·Parity·END |
| Turnaround | CPU가 VDIO를 해제하고 VR의 응답 준비 |
| ACK | 응답하는 VR의 2-bit 결과 |
| GetReg Data | 성공한 Read의 데이터와 응답 Parity |
| 종료 | 다음 프레임의 시작과 실제 전압 Settled를 구분 |

기본 요청의 Parity 범위에는 주소·명령·Payload가 포함된다.
확장 명령의 길이와 Parity 범위를 기본 8-bit Payload 프레임과 동일하다고 가정하지 않는다.

## Rev.1.7 응답과 공유선 합성

| ACK[1:0] | 의미 | 결과 해석 |
|---|---|---|
| 10b | 수락 | 선택된 Rail의 명령 효과 |
| 01b | NAK | Frame·Parity 오류 등, 해당 명령 미실행 |
| 11b | Reject 또는 무구동 | 대상 부재·미지원·Busy 등 원인 분리 |
| 00b | All-Call 혼합 응답 | 수락한 Rail과 실패한 Rail을 개별 확인 |

10b와 01b가 같은 슬롯에서 Open-Drain으로 합쳐지면 00b다.
이는 주소 우선순위 중재가 아니라 같은 응답 슬롯의 비트별 LOW 우선 합성이다.
All-Call에서 10b가 보여도 응답하지 않은 장치의 11b는 결과를 바꾸지 않으므로 모든 예정 대상의 참여를 단정할 수 없다.


# 4. 예시

SetVID 요청 뒤 정상 응답을 받더라도 전압 전환 완료는 별도 상태로 확인한다.
ALERT#가 LOW이면 대상 VR의 Status를 읽고 원인을 처리하며 다른 VR의 알림이 남아 있는지도 본다.



<!-- visual-example:start -->
## 예제를 읽는 순서

SetVID를 수락한 시각과 출력이 목표 전압 범위 안에서 안정된 시각을 따로 측정한다. All-Call의 합성 응답은 개별 Rail의 결과를 모두 복원해 주지 않으므로 대상별 상태 확인이 필요할 수 있다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

SetVID의 ACK는 요청 수락이며 전압 Settled는 이후의 출력 상태다.
11b는 대상 부재뿐 아니라 미지원·Busy 등의 거절에서도 나올 수 있으므로 주소·명령·상태를 나누어 해석한다.
All-Call의 혼합 응답 00b를 모든 Rail의 실패로 단정하면 이미 명령을 실행한 Rail을 놓친다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C|I2C]]
- [[30. Notes/Protocol/SMBus|SMBus]]
- [[30. Notes/Protocol/PMBus|PMBus]]
- [[30. Notes/Power/VR Controller|VR Controller]]

# 7. 참고자료

- [[40_PDF/Power Management/SVID_Rev1_7_Protocol_Notes.pdf|관련 PDF]]
