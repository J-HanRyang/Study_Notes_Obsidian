---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

이 노트의 PSI는 Main/Sub PMIC 사이 Power Sequence Interface라는 학습 맥락을 가리키며 제품 명세로 정식 명칭을 확인해야 한다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/power-sequence.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 위쪽 화살표: Main이 보내는 시작 요청. 아래쪽 화살표: Sub가 돌려주는 준비·상태 응답.
<!-- diagram-reading:end -->

그림은 Main/Sub 사이 요청과 준비 확인을 나눈 개념 모델이다.
실제 신호 이름·극성·핀 수·SPMI 사용 여부를 확정한 연결도는 아니다.


# 3. 동작과 사용

## 현재 이해한 뜻

- 여기서 PSI는 Power Sequence Interface를 가리키며, 대상 제품에서 쓰는 정식 명칭은 제품 명세로 확인한다.
- Main PMIC와 Sub PMIC의 전원 순서를 맞추는 역할로 이해하고 질문했다.
- 실제 제품에서 쓰는 PSI의 정식 의미와 신호 구성은 대상 명세로 확정해야 한다.
- [[30. Notes/Protocol/SVI3|SVI3]]에서 학습한 전력 상태 변경 PSI 명령은 이 노트의 Power Sequence Interface와 다른 맥락이다.

## 먼저 확인할 구조

- Main과 Sub 중 어느 쪽이 시퀀스를 시작하는지 확인한다.
- 두 PMIC가 어떤 이벤트에서 다음 상태로 넘어가는지 확인한다.
- PSI가 [[30. Notes/Power/FAULT|FAULT]]와 같은 선을 쓰는지 별도 선을 쓰는지 확인한다.
- PSI가 SPMI 메시지인지 별도 핀 인터페이스인지 블록도와 핀 목록에서 확인한다.

## 읽을 자료의 순서

- 먼저 PMIC 연결도에서 실제 핀과 선을 찾는다.
- 다음으로 Power-up과 Power-down 상태도를 읽는다.
- 마지막으로 시퀀스 타이밍 표와 Fault 발생 시 분기를 대조한다.

## DV에서 확인할 것

- 시작 이벤트마다 Main/Sub PMIC의 기대 상태를 적는다.
- 정상 시작과 중간 Fault를 별도 시나리오로 만든다.
- Reset 이후 시퀀스 재시작 조건을 확인한다.
- 디지털 상태 신호로 확인할 수 있는 범위와 실제 전압 측정이 필요한 범위를 구분한다.




<!-- visual-operation:start -->
## Main/Sub PMIC 문맥을 먼저 확인

![[_Attachment/notes-diagrams/power-psi-operation.svg|550]]

이 노트의 PSI는 Main/Sub PMIC 사이의 Power Sequence Interface 문맥이다. SVI3의 Power State 관련 PSI 명령과 약자가 같더라도 같은 프로토콜이라고 해석하지 않는다.

그림은 역할 구분을 위한 개념도이며 아직 확인하지 않은 신호 수, 비트 배치, ACK 극성이나 Timeout을 확정한 사양이 아니다. 설명을 구체화하려면 해당 제품 명세의 신호 방향과 상태 전이표가 먼저 필요하다.
<!-- visual-operation:end -->

# 4. 예시

Main의 시작 요청 뒤 Sub의 Ready가 확인되어야 다음 Rail을 켜는 구조를 가정한다.
Sub Fault나 Ready 지연이 있으면 정해진 분기로 이동해야 한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

전원 Enable, 정상 완료, 오류 발생이라는 세 사건을 구분해 시나리오를 적는다. 실제 명령 코드와 응답 형식이 확인되기 전에는 임의의 바이트열을 정답으로 만들지 않는다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

SVI 계열에서 전력 상태를 뜻하는 PSI 명령과 이 노트의 시퀀스 인터페이스를 혼동하지 않는다.
미확정 제품 정보를 공통 표준처럼 일반화하지 않는다.

## 아직 확정하지 않은 것

- PSI와 SPMI의 물리적 관계.
- PSI의 신호 극성, 타이밍, 허용 지연.
- Main/Sub 사이 Fault 전달 및 복구 순서.

# 6. 관련 노트

- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/PWM|PWM]]
- [[30. Notes/Power/CCM|CCM]]
- [[30. Notes/Power/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)

제품별 핀·지연·보호 정책의 근거는 대상 DUT 명세다.
