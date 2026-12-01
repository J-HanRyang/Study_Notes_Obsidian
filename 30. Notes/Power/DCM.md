---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

DCM은 주기 중 인덕터 전류가 0에 도달하고 0으로 유지되는 구간이 생기는 Discontinuous Conduction Mode다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/conduction.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 세로축 i_L은 인덕터 전류, 가로축은 시간이다. CCM은 0보다 큰 전류가 이어지고 DCM은 0 유지 구간이 있다.
<!-- diagram-reading:end -->

DCM에는 전류 증가, 감소, 0 유지의 세 구간이 있다.
전류가 0에 한 번 닿기만 하는 경계 전도는 별도로 구분한다.


# 3. 동작과 사용

- 같은 회로와 입력 조건에서도 부하가 가벼워지면 DCM으로 전환될 수 있다.
- DCM에서는 CCM에서 쓰는 단순 변환비를 그대로 적용하지 않는다.




<!-- visual-operation:start -->
## DCM: 0 A에 머무는 세 번째 구간

![[_Attachment/notes-diagrams/power-dcm-operation.svg|550]]

DCM에서는 인덕터 전류가 증가하는 구간, 감소해 0에 도달하는 구간, 0에 머무는 구간이 한 주기에 나타난다. 비동기식이나 역전류를 차단하는 동작에서 부하가 가벼워질 때 흔히 관찰한다.

0 A 구간이 생기면 CCM에서 사용한 두 상태만의 시간 비율과 변환비를 그대로 적용할 수 없다. 출력은 듀티뿐 아니라 인덕턴스, 주파수와 부하의 영향을 받는다. 강제 PWM 동기식의 음전류 구간과도 구분한다.
<!-- visual-operation:end -->

# 4. 예시

가벼운 부하에서 인덕터 전류가 0 A→1 A→0 A로 변한 뒤 다음 ON까지 0 A를 유지하면 DCM이다.

- 부하 전류가 작을 때 인덕터에 저장된 에너지가 다음 스위칭 주기 전에 모두 전달될 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

전류가 0 A에서 1 A까지 올라간 뒤 다시 0 A로 내려오고 다음 주기까지 0.4 µs 쉬면 DCM이다. 0을 순간적으로 통과하는 경계 상태와 일정 시간 머무는 상태를 파형에서 나누어 본다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

전류 평균이 0이라는 뜻이 아니다.
CCM 변환비를 그대로 대입하면 부하 의존성을 놓친다.

- 경계에서 0에 잠깐 닿기만 하면 DCM의 0 유지 구간과 다르다.
- 강제 동기 동작의 역전류는 별도로 확인한다.

# 6. 관련 노트

- [[30. Notes/Power/CCM|CCM]]
- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/Boost|Boost]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/PWM|PWM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
