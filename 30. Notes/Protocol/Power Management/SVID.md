---
type: protocol
domain: Protocol
tags:
  - protocol
---

# 1. 뜻

SVID는 Intel 프로세서가 VR에 VID·전력 상태를 요청하고 Register 및 응답을 읽는 직렬 전압 제어 인터페이스다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/svid.svg]]

CPU가 VCLK를 제공하고 VDIO는 요청·응답 구간에 따라 구동 주체가 바뀐다.
ALERT#는 별도의 공유 알림선이며 누가 원인을 만들었는지는 상태 읽기로 확인한다.

# 3. 동작과 사용

> [!info] 판본별 학습 범위
> 아래 판본·제품 의존 동작은 기존 학습 메모를 보존한 부분이다.
> 공통 구조 설명과 구분하고 실제 판본 원문과 DUT 명세를 대조해 적용한다.

## 1. 신호와 주소

- Intel SVID는 CPU가 VR에 목표 전압을 요청하고 상태를 읽는 직렬 인터페이스다.
- CPU가 VCLK를 제공하고 요청 시 CPU가, 응답 시 선택된 VR이 공유 VDIO를 구동한다.
- Turnaround 동안 송신자가 선을 해제해 다음 송신자가 구동권을 넘겨받는다.
- 학습한 프레임에서는 4비트 주소로 논리적 VR 대상을 고르며 한 칩이 여러 레일 주소를 사용할 수 있다.

## 2. 전압 요청과 알림

- SetVID는 요청에 담긴 VID를 목표로 사용하고 SetWP는 대상에 미리 저장한 Working Point의 VID를 선택한다.
- CPU는 명령 응답을 확인한 뒤 전압 전환 완료 등 상태 변화가 보고되면 GetReg로 Status1을 읽는다.
- 여러 VR이 ALERT#를 공유하면 한 VR이 해제한 뒤에도 다른 VR이 LOW를 유지할 수 있다.

## 3. 응답과 판본

- All-Call에서는 여러 대상의 응답이 open-drain 선에서 비트별로 합쳐질 수 있다.
- Rev 1.7 학습 예시에서 두 대상이 각각 10과 01을 구동하면 CPU는 00을 관찰하므로 응답만으로 각 대상 결과를 복원할 수 없다.
- 학습 때 대조한 명령표에서 00h는 Rev 1.7의 확장 명령이고 Rev 1.9에서는 Reserved로 표시된다.
- 명령 지원 여부와 샘플링 에지는 대상 판본과 송수신 방향을 함께 보고 해석한다.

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

다음 표는 보유한 Rev.1.7 해설 PDF의 §5를 기준으로 연결한 학습 요약이다.
후속판에서 Reserved로 바뀌는 코드를 그대로 적용하지 않는다.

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

| ACK[1:0] | 학습 자료의 해석 | 확인할 것 |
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

# 5. 헷갈리는 점

Rev 1.7 학습 표와 Rev 1.9 명령표의 00h 의미를 섞지 않는다.
응답 코드와 샘플링 Edge는 방향·판본 조건을 함께 읽는다.
아래 All-Call·명령표는 보유 Rev.1.7 해설의 학습 범위이며 후속판 적용 전 원문과 대조한다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C|I2C]]
- [[30. Notes/Protocol/Serial/SMBus|SMBus]]
- [[30. Notes/Protocol/Power Management/PMBus|PMBus]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Protocol/00_Protocol_Index|프로토콜 목차와 비교]]

# 7. 참고자료

- [[40_PDF/Power Management/SVID_Rev1_7_Protocol_Notes.pdf|기존 학습 PDF]]

그림은 개념을 설명하기 위해 새로 작성했다.
기존 학습 PDF와 공개 원문 규격은 근거의 성격이 다르다.
