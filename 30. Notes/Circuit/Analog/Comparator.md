---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Comparator는 두 입력 전압의 크기를 비교해 HIGH 또는 LOW 판정으로 바꾸는 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/comparator.svg|1100]]

+ 입력에 Vin, − 입력에 Vref를 넣은 비반전 비교기다.
Vin>Vref이면 HIGH, Vin<Vref이면 LOW로 읽는 이상적인 극성을 표시했다.

# 3. 동작과 사용

## 임계값 판정

- 비교기는 두 입력의 전압 차이 부호에 따라 출력을 전환한다.
- 입력 오프셋은 실제 전환 전압을 이동시키고 전파 지연은 입력 교차와 출력 전환 사이에 시간차를 만든다.
- 윈도 비교기는 상한과 하한을 각각 비교해 전압이 허용 범위 안에 있는지 판정한다.

# 4. 예시

Vref=1.2 V일 때 Vin을 1.1 V에서 1.3 V로 올리면 출력은 LOW에서 HIGH로 전환된다.
실제로는 Offset과 Propagation Delay 때문에 전환점과 시점이 이동한다.

# 5. 헷갈리는 점

OP AMP를 개방 루프로 사용한 회로와 전용 Comparator는 속도·복귀·입력 범위 특성이 다르다.
출력이 Open-Drain인지 Push-Pull인지에 따라 풀업 필요 여부가 달라진다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/Hysteresis|Hysteresis]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
