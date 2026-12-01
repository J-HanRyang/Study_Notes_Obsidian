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

![[_Attachment/notes-diagrams/pec.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 칸은 CRC에 포함되는 바이트 순서와 각 바이트의 송신 주체다. 마지막 PEC까지 받은 뒤 Master가 NACK하여 읽기를 마친다.
<!-- diagram-reading:end -->

주소 바이트와 Cmd·데이터는 계산에 들어가고 START·STOP·ACK 비트는 제외된다.
결합 Read는 Sr 뒤 Read 주소까지 포함해 누적한다.


# 3. 동작과 사용

- 주소/RW를 포함한 전송 바이트에 다항식 0x07을 적용한다.
- START/STOP·ACK 비트는 계산에서 제외한다.




<!-- visual-operation:start -->
## 전송 바이트열에서 CRC 바이트를 계산

![[_Attachment/notes-diagrams/communication-pec-operation.svg|550]]

PEC는 데이터 바이트를 더한 단순 합계가 아니라 SMBus의 CRC-8 검사다. ACK 비트와 START·STOP 같은 버스 조건은 CRC 입력 바이트가 아니며, Combined Read에서는 앞쪽 Write 주소와 Command도 계산 범위에 포함될 수 있다.

같은 데이터라도 주소 R/W나 Command가 다르면 PEC가 달라질 수 있다. 오류 검출 성공은 전송 바이트열의 검사 결과이고 명령 실행이나 물리 출력의 정확성을 단독으로 보증하지 않는다.
<!-- visual-operation:end -->

# 4. 예시

입력 바이트 54 10 55 34 12에 다항식 0x07, 초기값 0, 비반사, 최종 XOR 0을 적용하면 PEC=0x25다.

- Read Word에 PEC가 있으면 Hi에도 ACK하고 PEC를 받은 뒤 마지막 NACK한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

Read Word의 검사 입력을 Addr+W → Command → Addr+R → Low Byte → High Byte 순으로 적어 본다. 중간 ACK/NACK는 넣지 않고, 수신 PEC 자체를 기대 PEC 계산용 입력 데이터와 혼동하지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

PEC가 붙은 Read는 마지막 데이터에도 ACK하고 PEC 뒤에 NACK한다.
마지막 NACK 자체가 PEC 오류 보고는 아니다.

- 마지막 Read NACK가 PEC 오류라는 뜻은 아니다.
- Quick Command·Host Notify에는 PEC 형식이 없다.

# 6. 관련 노트

- [[30. Notes/Protocol/SMBus#PEC를 붙이면 달라지는 것|PEC 형식과 입력 순서]]
- [[30. Notes/Communication/ARP|ARP]]
- [[30. Notes/Communication/UDID|UDID]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
