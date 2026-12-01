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

![[_Attachment/notes-diagrams/arp.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: ARP 절차의 진행 순서. 돌아가는 화살표는 남은 장치를 식별·할당하는 반복이다.
<!-- diagram-reading:end -->

ARP Master는 UDID를 읽어 통신 주소와 연결한다.
UDID와 7-bit 주소는 길이·수명·용도가 서로 다르다.


# 3. 동작과 사용

- 주소를 배정할 대상을 고르는 데 사용하며 7-bit Slave Address와 역할이 다르다.




<!-- visual-operation:start -->
## 장치 식별값과 현재 주소

![[_Attachment/notes-diagrams/communication-udid-operation.svg|550]]

UDID는 ARP에서 장치를 구분할 때 사용하는 식별 정보다. 현재 SMBus 주소와 같은 종류의 번호가 아니므로 주소를 새로 할당하더라도 주소와 식별 정보의 대응을 따로 추적한다.

식별값의 구성과 유일성 조건은 ARP 규격 및 장치 구현을 따른다. 모든 I2C 장치가 UDID를 제공하거나 임의의 고정 주소 장치를 ARP로 재주소화할 수 있는 것은 아니다.
<!-- visual-operation:end -->

# 4. 예시

주소를 A에서 B로 바꿔도 같은 UDID를 통해 그 장치를 식별하는 관계를 유지할 수 있다.

- Get UDID 응답으로 장치를 식별하고 Assign Address에 해당 UDID를 넣는다.



<!-- visual-example:start -->
## 예제를 읽는 순서

장치 A와 B의 초기 주소가 같아도 서로 다른 UDID로 식별될 수 있다. 주소 할당 뒤에는 UDID A→주소 X, UDID B→주소 Y의 대응을 검증하고 응답한 순서를 장치 정체성과 혼동하지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

UDID 안의 제조사·제품·부가 식별 필드는 규격에 따라 해석한다.
UDID 전체를 단순한 7-bit 주소 확장으로 보지 않는다.

- 통신 주소나 단순한 장치 모델 번호와 같지 않다.
- 구성 필드와 식별 방식은 규격 및 장치 구현을 확인한다.

# 6. 관련 노트

- [[30. Notes/Communication/ARP|ARP]]
- [[30. Notes/Protocol/SMBus#ARP, ARA, Host Notify|주소와 장치 식별]]
- [[30. Notes/Communication/PEC|PEC]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
