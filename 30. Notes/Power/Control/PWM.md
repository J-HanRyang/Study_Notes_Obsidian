---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

PWM은 펄스 폭을 조절해 한 주기 안의 ON 비율을 바꾸는 Pulse Width Modulation이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/pwm.svg|1100]]

같은 주기에서 30%와 60% Duty를 비교했다.
전력 회로는 펄스의 전압 평균만 읽는 대신 인덕터와 커패시터에 에너지를 저장·전달한다.

# 3. 동작과 사용

- 전력 변환에서는 스위칭을 조절해 인덕터의 에너지 저장·전달에 영향을 준다.

# 4. 예시

동일한 입력과 이상적 CCM Buck에서 Duty를 30%에서 60%로 올리면 정상상태 출력 목표도 커질 수 있다.
이는 회로·부하·제어 제한을 만족하는 조건의 예다.

- 주기 10 µs에서 ON 3 µs라면 듀티비는 30%다.

# 5. 헷갈리는 점

주파수를 바꾸는 PFM과 구분한다.
PWM 핀, 실제 Gate 파형, SW 노드 파형은 지연·극성·Dead Time 때문에 같지 않을 수 있다.

- PWM 신호의 평균 전압과 컨버터 실제 출력이 항상 같은 것은 아니다.
- 회로 구조와 제어가 개입한다.

# 6. 관련 노트

- [[30. Notes/Power/Converters/Buck|Buck]]
- [[30. Notes/Power/Converters/Boost|Boost]]
- [[30. Notes/Power/Converters/Buck-Boost|Buck-Boost]]
- [[30. Notes/Power/Control/Duty-Cycle|Duty Cycle]]
- [[30. Notes/Power/Control/VR Controller|VR Controller]]
- [[30. Notes/Power/Control/CCM|CCM]]
- [[30. Notes/Power/Control/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
