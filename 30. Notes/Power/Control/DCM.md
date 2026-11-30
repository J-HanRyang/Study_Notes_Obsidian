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

![[_Attachment/notes-diagrams/conduction.svg|1100]]

DCM에는 전류 증가, 감소, 0 유지의 세 구간이 있다.
전류가 0에 한 번 닿기만 하는 경계 전도는 별도로 구분한다.

# 3. 동작과 사용

- 같은 회로와 입력 조건에서도 부하가 가벼워지면 DCM으로 전환될 수 있다.
- DCM에서는 CCM에서 쓰는 단순 변환비를 그대로 적용하지 않는다.

# 4. 예시

가벼운 부하에서 인덕터 전류가 0 A→1 A→0 A로 변한 뒤 다음 ON까지 0 A를 유지하면 DCM이다.

- 부하 전류가 작을 때 인덕터에 저장된 에너지가 다음 스위칭 주기 전에 모두 전달될 수 있다.

# 5. 헷갈리는 점

전류 평균이 0이라는 뜻이 아니다.
CCM 변환비를 그대로 대입하면 부하 의존성을 놓친다.

- 경계에서 0에 잠깐 닿기만 하면 DCM의 0 유지 구간과 다르다.
- 강제 동기 동작의 역전류는 별도로 확인한다.

# 6. 관련 노트

- [[30. Notes/Power/Control/CCM|CCM]]
- [[30. Notes/Power/Converters/Buck|Buck]]
- [[30. Notes/Power/Converters/Boost|Boost]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Power/Control/PWM|PWM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
