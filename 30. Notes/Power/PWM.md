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

![[_Attachment/notes-diagrams/pwm.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: T 위의 가로 화살표: 한 주기의 시간 구간. HIGH 폭이 t_ON이며, 전류 이동 방향을 나타내지 않는다.
<!-- diagram-reading:end -->

같은 주기에서 30%와 60% Duty를 비교했다.
전력 회로는 펄스의 전압 평균만 읽는 대신 인덕터와 커패시터에 에너지를 저장·전달한다.


# 3. 동작과 사용

- 전력 변환에서는 스위칭을 조절해 인덕터의 에너지 저장·전달에 영향을 준다.




<!-- visual-operation:start -->
## 같은 주파수에서 펄스 폭만 변경

![[_Attachment/notes-diagrams/power-pwm-operation.svg|550]]

PWM은 스위치를 얼마나 오래 켜는지 바꾸어 평균 에너지 전달을 조절한다. 그림은 매 네 칸마다 한 주기를 반복하며 좁은 펄스와 넓은 펄스의 주파수는 같다. HIGH가 ON에 대응하는 단순 예다.

PWM 신호 자체가 평평한 아날로그 출력 전압인 것은 아니다. 전력단과 인덕터·커패시터가 에너지를 저장·전달하고 제어 루프가 출력 오차에 따라 듀티를 바꾼다.
<!-- visual-operation:end -->

# 4. 예시

동일한 입력과 이상적 CCM Buck에서 Duty를 30%에서 60%로 올리면 정상상태 출력 목표도 커질 수 있다.
이는 회로·부하·제어 제한을 만족하는 조건의 예다.

- 주기 10 µs에서 ON 3 µs라면 듀티비는 30%다.



<!-- visual-example:start -->
## 예제를 읽는 순서

500 kHz에서 D를 25%에서 75%로 바꾸면 ON 시간은 0.5 µs에서 1.5 µs로 늘어난다. 다만 출력 변화는 전력 토폴로지, 부하와 제어 조건까지 함께 보아야 한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

주파수를 바꾸는 PFM과 구분한다.
PWM 핀, 실제 Gate 파형, SW 노드 파형은 지연·극성·Dead Time 때문에 같지 않을 수 있다.

- PWM 신호의 평균 전압과 컨버터 실제 출력이 항상 같은 것은 아니다.
- 회로 구조와 제어가 개입한다.

# 6. 관련 노트

- [[30. Notes/Power/Buck|Buck]]
- [[30. Notes/Power/Boost|Boost]]
- [[30. Notes/Power/Buck-Boost|Buck-Boost]]
- [[30. Notes/Power/Duty-Cycle|Duty Cycle]]
- [[30. Notes/Power/VR Controller|VR Controller]]
- [[30. Notes/Power/CCM|CCM]]
- [[30. Notes/Power/DCM|DCM]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
