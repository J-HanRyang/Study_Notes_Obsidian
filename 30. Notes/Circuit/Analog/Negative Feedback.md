---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Negative Feedback은 출력 일부를 입력에서 빼서 오차를 줄이는 되먹임 구조다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/feedback.svg|1100]]

합산점의 +에는 기준값, −에는 β배 된 출력이 들어간다.
출력이 커지면 오차가 줄어 출력 증가를 억제하는 방향으로 동작한다.

# 3. 동작과 사용

## 출력 오차를 줄이는 과정

- 출력의 일부를 입력으로 되돌려 기준값과의 차이를 줄인다.
- 개방 루프 이득을 $A$, 피드백 계수를 $β$라 하면 폐루프 이득은 $A/(1+Aβ)$다.
- 레귤레이터의 상단 저항이 $R_t$, 하단 저항이 $R_b$이면 정상 조절 상태에서 $V_{out}≈V_{ref}(1+R_t/R_b)$가 된다.

# 4. 예시

A=1000, β=0.1이면 폐루프 이득은 1000/101≈9.90이다.
Aβ가 충분히 클 때 1/β=10에 가까워진다.

# 5. 헷갈리는 점

DC에서 음의 피드백이어도 주파수별 위상 지연이 누적되면 안정성을 잃을 수 있다.
큰 개방 루프 이득 하나만으로 좋은 과도응답을 보장하지 않는다.

# 6. 관련 노트

- [[30. Notes/Power/Control/Loop Stability|Loop Stability]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/Comparator|Comparator]]
- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
