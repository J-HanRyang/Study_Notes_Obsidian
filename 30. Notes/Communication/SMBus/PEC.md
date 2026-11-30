---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

PEC는 SMBus 전송 바이트들로 CRC-8을 계산해 붙이는 Packet Error Code다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/pec.svg|1100]]

주소 바이트와 Cmd·데이터는 계산에 들어가고 START·STOP·ACK 비트는 제외된다.
결합 Read는 Sr 뒤 Read 주소까지 포함해 누적한다.

# 3. 동작과 사용

- 주소/RW를 포함한 전송 바이트에 다항식 0x07을 적용한다.
- START/STOP·ACK 비트는 계산에서 제외한다.

# 4. 예시

입력 바이트 54 10 55 34 12에 다항식 0x07, 초기값 0, 비반사, 최종 XOR 0을 적용하면 PEC=0x25다.

- Read Word에 PEC가 있으면 Hi에도 ACK하고 PEC를 받은 뒤 마지막 NACK한다.

# 5. 헷갈리는 점

PEC가 붙은 Read는 마지막 데이터에도 ACK하고 PEC 뒤에 NACK한다.
마지막 NACK 자체가 PEC 오류 보고는 아니다.

- 마지막 Read NACK가 PEC 오류라는 뜻은 아니다.
- Quick Command·Host Notify에는 PEC 형식이 없다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/SMBus#PEC를 붙이면 달라지는 것|PEC 형식과 입력 순서]]
- [[30. Notes/Communication/SMBus/ARP|ARP]]
- [[30. Notes/Communication/SMBus/UDID|UDID]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
