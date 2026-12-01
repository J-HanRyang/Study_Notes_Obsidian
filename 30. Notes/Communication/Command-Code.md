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

![[_Attachment/notes-diagrams/read-word.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 칸은 왼쪽부터 전송 순서이고 Master/Slave는 구동 주체다. Master=Controller, Slave=Target이며 ACK 주체는 구간마다 바뀐다.
<!-- diagram-reading:end -->

주소는 장치를 선택하고 Cmd는 그 장치 안의 기능을 선택한다.
Read Word에서도 먼저 Write 방향으로 Cmd를 보내고 Sr 뒤 읽기 방향으로 바꾼다.


# 3. 동작과 사용

- 프로토콜은 전송 구조를, Command Code는 그 장치에서 수행할 기능을 나타낸다.




<!-- visual-operation:start -->
## 같은 바이트도 위치가 의미를 정한다

![[_Attachment/notes-diagrams/communication-command-code-operation.svg|550]]

주소 바이트와 Command Code는 둘 다 숫자로 보이지만 선택하는 대상이 다르다. 주소는 장치를, Command Code는 그 장치가 해석할 동작이나 항목을 고른다. 명령에 따라 뒤따르는 데이터 길이와 접근 방향도 달라진다.

I2C 자체는 모든 장치에 공통인 Register 지도를 정하지 않는다. SMBus의 전송 형식과 PMBus의 명령 의미, 개별 제품의 Register 지도를 구분해서 읽어야 한다.
<!-- visual-operation:end -->

# 4. 예시

PMBus VOUT_COMMAND=0x21은 목표 전압을 쓰는 명령 코드다.
0x21이 RTL 내부 SFR 주소와 같을 필요는 없다.

- Read Word에서 주소 다음 Cmd를 보낸 뒤 Sr로 읽기 방향을 시작한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

같은 0x10이 Target 주소의 일부로 등장한 경우와 Command 위치에 등장한 경우는 같은 의미가 아니다. 파형에서 START 이후의 위치와 R/W 방향을 먼저 찾고 명령표를 적용한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Quick·Send Byte·Receive Byte처럼 별도 Cmd 필드가 없는 형식도 있다.

- Slave Address와 다르며, 반드시 내부 Register의 물리 주소라는 뜻도 아니다.
- Quick/Send/Receive는 형식이 다르다.

# 6. 관련 노트

- [[30. Notes/Protocol/SMBus#대표 전송을 먼저 읽기|SMBus Word 형식]]
- [[30. Notes/Communication/Transaction|Transaction]]
- [[30. Notes/Communication/ARP|ARP]]
- [[30. Notes/Communication/PEC|PEC]]
- [[30. Notes/Communication/UDID|UDID]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
