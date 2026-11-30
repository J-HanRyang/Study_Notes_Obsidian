---
type: index
---

# 프로토콜

[[30. Notes/00_Notes_Index|전체 목차]] · [[30. Notes/Communication/00_Index|통신 용어 목차]]

## 어떤 문제를 해결하는가

| 분야 | 프로토콜 | 읽을 관점 |
|---|---|---|
| 보드의 공유 직렬 버스 | [[30. Notes/Protocol/Serial/I2C|I2C]] | Open-Drain·주소·바이트·ACK와 중재 |
| 시스템 관리 | [[30. Notes/Protocol/Serial/SMBus|SMBus]] | 공통 전송 형식·PEC·Timeout·ARP |
| 전원 설정·상태 관리 | [[30. Notes/Protocol/Power Management/PMBus|PMBus]] | 명령 의미·수치 형식·PAGE·Fault |
| 동적 전압 제어 | [[30. Notes/Protocol/Power Management/AVSBus|AVSBus]] · [[30. Notes/Protocol/Power Management/SVI3|SVI3]] · [[30. Notes/Protocol/Power Management/SVID|SVID]] | 목표값·응답·Telemetry·제어권 |
| SoC 내부 연결 | [[30. Notes/Protocol/AMBA/AMBA|AMBA]] | Interconnect·Bridge·주변장치 접근 |
| 주변장치 Register | [[30. Notes/Protocol/AMBA/APB|APB]] | SETUP·ACCESS·PREADY·PSTRB |
| Pipeline 전송 | [[30. Notes/Protocol/AMBA/AHB-Lite|AHB-Lite]] | 주소/데이터 대응·HREADY·Burst |

## 프로토콜에서 용어 찾기

| 읽는 노트 | 연결되는 용어 |
|---|---|
| I2C·SMBus 응답 | [[30. Notes/Communication/Response/ACK|ACK]] · [[30. Notes/Communication/Response/NACK|NACK]] · [[30. Notes/Communication/Framing/Transaction|Transaction]] · [[30. Notes/Communication/Framing/Repeated-START|Repeated-START]] |
| 공유선 동작 | [[30. Notes/Circuit/IO/Open-Drain|Open-Drain]] · [[30. Notes/Circuit/IO/Pull-Up|Pull-Up]] · [[30. Notes/Circuit/IO/High-Impedance|High-Impedance]] · [[30. Notes/Communication/Bus Control/Arbitration|Arbitration]] |
| Clock·상태·복구 | [[30. Notes/Communication/Bus Control/Clock-Stretching|Clock-Stretching]] · [[30. Notes/Communication/Bus Control/Clock-Synchronization|Clock-Synchronization]] · [[30. Notes/Communication/Bus Control/Bus-Busy|Bus-Busy]] · [[30. Notes/Communication/Bus Control/tBUF|tBUF]] · [[30. Notes/Communication/Bus Control/Bus-Recovery|Bus-Recovery]] |
| SMBus 관리 | [[30. Notes/Communication/SMBus/Command-Code|Command-Code]] · [[30. Notes/Communication/SMBus/PEC|PEC]] · [[30. Notes/Communication/SMBus/ARP|ARP]] · [[30. Notes/Communication/SMBus/UDID|UDID]] |

## 읽는 순서

I2C → SMBus → PMBus는 공유선과 관리 규칙을 차례로 쌓는 순서다.
AVSBus·SVI3·SVID는 전압 제어 목적이 겹치더라도 별도 신호·프레임을 사용한다.
AMBA는 SoC 내부 인터페이스 계열로 별도의 학습 흐름에서 읽는다.

ACK 같은 용어의 원본 노트는 Communication에 한 번만 저장한다.
프로토콜 노트와 이 목차는 링크로 같은 노트에 연결한다.
