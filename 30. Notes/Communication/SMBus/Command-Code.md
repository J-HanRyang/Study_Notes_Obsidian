---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

SMBus Command Code는 대상 장치에서 수행할 기능을 지정하는 1바이트 값이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/read-word.svg|1100]]

주소는 장치를 선택하고 Cmd는 그 장치 안의 기능을 선택한다.
Read Word에서도 먼저 Write 방향으로 Cmd를 보내고 Sr 뒤 읽기 방향으로 바꾼다.

# 3. 동작과 사용

- 프로토콜은 전송 구조를, Command Code는 그 장치에서 수행할 기능을 나타낸다.

# 4. 예시

PMBus VOUT_COMMAND=0x21은 목표 전압을 쓰는 명령 코드다.
0x21이 RTL 내부 SFR 주소와 같을 필요는 없다.

- Read Word에서 주소 다음 Cmd를 보낸 뒤 Sr로 읽기 방향을 시작한다.

# 5. 헷갈리는 점

Quick·Send Byte·Receive Byte처럼 별도 Cmd 필드가 없는 형식도 있다.

- Slave Address와 다르며, 반드시 내부 Register의 물리 주소라는 뜻도 아니다.
- Quick/Send/Receive는 형식이 다르다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/SMBus#대표 전송을 먼저 읽기|SMBus Word 형식]]
- [[30. Notes/Communication/Framing/Transaction|Transaction]]
- [[30. Notes/Communication/SMBus/ARP|ARP]]
- [[30. Notes/Communication/SMBus/PEC|PEC]]
- [[30. Notes/Communication/SMBus/UDID|UDID]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
