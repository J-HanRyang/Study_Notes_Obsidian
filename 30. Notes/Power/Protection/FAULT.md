---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

FAULT는 PMIC의 이상을 외부에 알리는 신호 또는 상태를 뜻하며 구체적인 극성과 원인은 제품이 정한다.

- 이 노트의 FAULT는 PMIC가 이상 상태를 알리기 위해 사용하는 신호와 그 후속 동작을 가리킨다.
- 어떤 이상을 FAULT로 분류하는지는 대상 PMIC의 명세에 따른다.
- [[30. Notes/Power/Protection/OCP|OCP]]는 과전류를 감지하고 보호하는 내부 조건이며 FAULT 핀은 이를 알리는 출력일 수 있다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/open-drain.svg|1100]]

그림은 여러 PMIC가 Active-low Open-Drain FAULT#를 공유하는 경우에도 적용된다.
각 NMOS의 LOW 구동 의도와 실제 공유선 전압을 따로 관찰한다.

# 3. 동작과 사용

## Open-Drain과의 관계

- FAULT 출력이 Open-Drain이라면 출력단은 보통 LOW 구동과 해제 상태를 가진다.
- 실제 선의 HIGH 상태는 풀업 경로가 만든다.
- 여러 장치가 한 선을 공유할 때 한 장치가 LOW를 구동하면 선은 LOW가 된다.
- FAULT의 전기적 연결은 [[30. Notes/Circuit/IO/Open-Drain|Open-Drain]]을 참고한다.
- Open-Drain이라는 사실만으로 FAULT 발생 조건이나 복구 동작까지 알 수는 없다.

## 제품 명세에서 확인할 것

- FAULT의 극성과 Reset 직후 상태를 확인한다.
- Main/Sub PMIC 중 누가 FAULT를 구동하고 누가 관찰하는지 확인한다.
- 주장 조건, 해제 조건, 지연 시간을 확인한다.
- FAULT 이후 출력 레일과 [[30. Notes/Power/Control/PSI|PSI]] 상태가 어떻게 변하는지 확인한다.

## DV에서 확인할 것

- 정상 동작 중 예기치 않은 FAULT가 발생하지 않는지 본다.
- 각 이상 조건에서 기대한 장치가 FAULT를 주장하는지 본다.
- 공유선이라면 각 장치의 구동 의도와 실제 선 값을 구분해 관찰한다.
- Fault 해제와 재시도 후 상태 전이가 명세에 맞는지 확인한다.
- [[30. Notes/Protocol/Power Management/PMBus|PMBus]] Status가 있다면 핀 FAULT와 상태 레지스터의 관계를 따로 확인한다.

# 4. 예시

PMIC A가 Fault를 해제해도 B가 계속 FAULT#를 주장하면 공유선은 LOW다.
A의 내부 상태만으로 보드의 Fault 해제를 판정하면 안 된다.

# 5. 헷갈리는 점

모든 FAULT 핀이 Open-Drain 또는 Active-low인 것은 아니다.
상태 Clear와 실제 이상 원인의 소멸, 보호 해제는 별도로 정의될 수 있다.

# 6. 관련 노트

- [[30. Notes/Power/Protection/OCP|OCP]]
- [[30. Notes/Protocol/Power Management/PMBus|PMBus]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)

제품별 핀·지연·보호 정책의 근거는 대상 DUT 명세다.
