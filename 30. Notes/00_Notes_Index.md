---
type: index
---

# Notes 목차

짧은 개념을 확인하는 **용어 노트**, 전송 전체를 설명하는 **프로토콜 노트**, 여러 개념을 엮는 **장별 교재**로 읽는다.
원본 노트는 개념을 기준으로 한 곳에 두고 다른 분야에서는 링크로 연결한다.

## 분야별로 찾기

| 분야 | 목차 | 구성 |
|---|---|---|
| Circuit | [[30. Notes/Circuit/00_Index|회로 목차]] | Devices · Analog · Logic · IO · Timing |
| Power | [[30. Notes/Power/00_Index|전력 목차]] | Converters · Control · Protection |
| Communication | [[30. Notes/Communication/00_Index|통신 용어 목차]] | Response · Framing · Bus Control · SMBus |
| Protocol | [[30. Notes/Protocol/00_Protocol_Index|프로토콜 목차]] | Serial · Power Management · AMBA |
| Digital | [[30. Notes/Digital/00_Index|디지털 설계 목차]] | CDC · Timing |
| Memory | [[30. Notes/Memory/00_Index|메모리 목차]] | SRAM · DRAM |
| SystemVerilog | [[30. Notes/SystemVerilog/00_Index|SystemVerilog 목차]] | Package · UVM 기초 1~4장 |
| UVM | [[30. Notes/UVM/00_UVM_Index|UVM 교재 목차]] | 전체 읽기 순서와 5~16장 |

## 처음 읽을 흐름

- **회로 기초:** [[MOSFET]] → [[CMOS Inverter]] → [[NAND]]·[[NOR]] → [[RC Delay]]·[[Noise Margin]].
- **아날로그:** [[BJT]]·[[MOSFET]] → [[Current Mirror]]·[[Differential Pair]] → [[OP AMP]]·[[Comparator]].
- **전력단:** [[Buck]]·[[Boost]]·[[Buck-Boost]] → [[CCM]]·[[DCM]] → [[PWM]]·[[VR Controller]]·[[DrMOS]] → [[OCP]]·[[FAULT]].
- **공유 버스:** [[Open-Drain]]·[[Pull-Up]] → [[I2C]] → [[ACK]]·[[NACK]]·[[Arbitration]] → [[SMBus]]·[[PEC]]·[[ARP]].
- **AMBA:** [[AMBA]] → [[APB]] → [[AHB-Lite]].
- **디지털 타이밍:** [[Setup and Hold Time]] → [[Clock Skew]]·[[Critical Path]] → [[CDC]]·[[Metastability]] → [[Pulse CDC]]·[[Handshake CDC]]·[[Gray Code]].

## 노트를 읽는 방법

용어와 프로토콜은 뜻 → 구조와 그림 → 동작과 사용 → 예시 → 헷갈리는 점 → 관련 노트 → 참고자료 순서다.
회로는 단자·전원·GND·출력을 먼저 찾고 입력 조건에 따라 전류 경로를 따라간다.
파형은 구동 주체·수락 Edge·완료 Edge를 구분한다.
SVG 그림은 확대해도 선명하게 볼 수 있으며 본문 아래에 읽는 방법을 적었다.

[[30. Notes/01_Writing_Guide|작성 기준과 참고자료 범위]]
