---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

UDID는 SMBus ARP에서 장치 식별에 사용하는 128-bit Unique Device Identifier다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/arp.svg|1100]]

ARP Master는 UDID를 읽어 통신 주소와 연결한다.
UDID와 7-bit 주소는 길이·수명·용도가 서로 다르다.

# 3. 동작과 사용

- 주소를 배정할 대상을 고르는 데 사용하며 7-bit Slave Address와 역할이 다르다.

# 4. 예시

주소를 A에서 B로 바꿔도 같은 UDID를 통해 그 장치를 식별하는 관계를 유지할 수 있다.

- Get UDID 응답으로 장치를 식별하고 Assign Address에 해당 UDID를 넣는다.

# 5. 헷갈리는 점

UDID 안의 제조사·제품·부가 식별 필드는 규격에 따라 해석한다.
UDID 전체를 단순한 7-bit 주소 확장으로 보지 않는다.

- 통신 주소나 단순한 장치 모델 번호와 같지 않다.
- 구성 필드와 식별 방식은 규격 및 장치 구현을 확인한다.

# 6. 관련 노트

- [[30. Notes/Communication/SMBus/ARP|ARP]]
- [[30. Notes/Protocol/Serial/SMBus#ARP, ARA, Host Notify|주소와 장치 식별]]
- [[30. Notes/Communication/SMBus/PEC|PEC]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
