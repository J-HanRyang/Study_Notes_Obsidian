---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Repeated START는 STOP으로 버스를 놓지 않고 다시 START 조건을 만드는 동작이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/read-word.svg|1100]]

명령·포인터를 Write한 뒤 Sr와 Read 주소를 보내는 결합 전송을 표시했다.
Sr 뒤에는 주소와 R/W를 다시 보낸다.

# 3. 동작과 사용

- 버스 점유를 이어가면서 주소나 읽기·쓰기 방향을 다시 지정한다.

# 4. 예시

EEPROM의 Register 포인터를 지정한 다음 Sr로 방향을 바꾸어 데이터를 읽을 수 있다.
포인터 길이와 STOP 허용 여부는 장치 명세가 정한다.

- Register 선택 Write 뒤 Sr, Read 주소를 보내 데이터를 읽는다.

# 5. 헷갈리는 점

Sr가 데이터 방향만 뒤집는 단일 비트라고 생각하지 않는다.
Read 주소 바이트와 응답 구간이 새로 필요하다.

- Sr 뒤에도 주소가 필요하다.
- 데이터 중 HIGH-HIGH를 본 것과 새 START를 검출한 것은 다르다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#Register 읽기 예시|Register Read]]
- [[30. Notes/Protocol/Serial/SMBus#대표 전송을 먼저 읽기|Read Word]]
- [[30. Notes/Communication/Framing/Transaction|Transaction]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
