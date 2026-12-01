---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

ARP는 지원하는 SMBus 장치를 UDID로 식별하고 통신 주소를 할당·관리하는 Address Resolution Protocol이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/arp.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: ARP 절차의 진행 순서. 돌아가는 화살표는 남은 장치를 식별·할당하는 반복이다.
<!-- diagram-reading:end -->

Prepare 뒤 Get UDID의 응답 중재로 하나를 식별하고 해당 UDID를 지정해 주소를 할당한다.
대상 상태에 따라 반복하며 장치가 새 주소로 접근되는지 확인한다.


# 3. 동작과 사용

- UDID 응답 중재로 장치를 식별한 뒤 UDID를 지정해 주소를 할당한다.
- ARP 과정에서는 PEC가 필수다.




<!-- visual-operation:start -->
## 주소 충돌을 장치 식별로 풀기

![[_Attachment/notes-diagrams/communication-arp-operation.svg|550]]

ARP는 SMBus 장치의 주소를 관리하는 절차다. 같은 기본 주소를 가진 장치들을 기존 주소만으로 구분할 수 없으므로 UDID와 ARP 절차를 이용해 장치를 식별한다. 그림은 절차의 개념 순서이며 세부 명령 비트열은 생략했다.

주소 할당은 모든 I2C 장치에 자동 적용되는 일반 기능이 아니다. ARP 지원 여부와 전원·리셋 뒤의 주소 유지 조건을 장치별로 구분한다.
<!-- visual-operation:end -->

# 4. 예시

주소가 아직 정해지지 않은 ARP 지원 장치 두 개를 차례로 식별해 각각 다른 사용 가능한 주소를 할당한다.

- Prepare to ARP → Get UDID → Assign Address를 반복한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

동일한 초기 주소의 ARP 지원 장치 두 개가 연결되었다면 첫 장치에 주소를 할당한 뒤 나머지 장치를 찾는 흐름을 추적한다. 주소가 달라졌다는 사실과 장치의 UDID가 바뀌었다는 주장은 다르다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

ARP 응답 중재는 규정된 절차다.
Non-ARP 고정 주소 장치의 충돌을 자동으로 해결하지는 않는다.

- 고정 주소 장치 모두가 지원하는 것은 아니다.
- Non-ARP 장치의 주소 충돌을 자동 해결하지 못한다.

# 6. 관련 노트

- [[30. Notes/Protocol/SMBus#ARP, ARA, Host Notify|ARP 흐름]]
- [[30. Notes/Communication/UDID|UDID]]
- [[30. Notes/Communication/PEC|PEC]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SMBus 3.0](https://www.smbus.org/specs/SMBus_3_0_20141220.pdf)
