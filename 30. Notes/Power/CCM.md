---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

CCM은 인덕터 전류가 주기 전체에 걸쳐 이어지는 Continuous Conduction Mode다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/conduction.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 세로축 i_L은 인덕터 전류, 가로축은 시간이다. CCM은 0보다 큰 전류가 이어지고 DCM은 0 유지 구간이 있다.
<!-- diagram-reading:end -->

위쪽 CCM 파형은 i_L의 최솟값이 0보다 크다.
아래쪽 DCM 파형은 전류가 0에 도달한 뒤 한동안 0을 유지한다.
단방향 전류의 이상적인 주기 파형을 비교한 그림이다.


# 3. 동작과 사용

- 기본 단방향 컨버터에서는 한 주기에서 인덕터 전류의 최솟값이 0보다 크다.
- 이상적인 Buck·Boost 변환비를 사용할 때 CCM 정상상태 가정을 함께 확인한다.




<!-- visual-operation:start -->
## 전류의 최솟값이 0보다 크다

![[_Attachment/notes-diagrams/power-ccm-operation.svg|550]]

CCM은 스위치의 ON/OFF가 아니라 인덕터 전류가 한 주기 내내 끊기지 않는 동작 조건이다. 스위치가 OFF인 동안에도 다이오드나 동기 MOSFET을 통해 인덕터 전류가 이어진다.

전류 리플의 크기와 평균 부하 전류를 함께 보아야 한다. 같은 회로라도 부하가 작아지면 최솟값이 0에 닿아 경계에 도달할 수 있다. 동기식 강제 PWM에서는 음전류 허용 여부를 별도로 확인한다.
<!-- visual-operation:end -->

# 4. 예시

인덕터 전류가 1 A와 3 A 사이에서 삼각파로 변하면 평균 2 A이며 주기 내내 0보다 크므로 CCM이다.

- 부하가 충분히 큰 Buck 컨버터에서는 인덕터 전류가 주기 내내 흐를 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

삼각 전류의 평균이 2 A, 피크 대 피크 리플이 1 A이면 최솟값은 1.5 A로 양수다. 비동기 Buck의 예에서 평균이 0.5 A까지 낮아지면 같은 리플 가정의 최솟값이 0 A가 되어 경계에 이른다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

강제 동기 동작에서 음전류가 흐르는 조건은 이 단방향 예시와 구분한다.

- 전류가 경계에서 순간적으로 0에 닿는 상태와 0에 머무는 구간이 있는 [[30. Notes/Power/DCM|DCM]]은 구분한다.
- 동기식 컨버터의 역전류 허용 여부는 별도의 동작 조건이다.

# 6. 관련 노트

- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/Boost|Boost]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/PWM|PWM]]
- [[30. Notes/Power/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
