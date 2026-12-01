---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Setup/Hold Time은 FF 입력이 샘플링 에지 전후로 안정되어야 하는 시간 조건이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/timing.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 위쪽 화살표: Register 사이 데이터가 전달되는 방향. 아래 Setup/Hold 표시는 Capture Edge 전후의 안정 시간 구간이다.
<!-- diagram-reading:end -->

Setup은 캡처 에지 이전의 안정 구간이고 Hold는 이후의 안정 구간이다.
최대 경로 지연은 Setup에, 최소 경로 지연은 Hold에 관련된다.


# 3. 동작과 사용

## 샘플링 구간

- 수신 플립플롭의 입력은 유효 클록 에지 전 setup 시간부터 에지 후 hold 시간까지 안정되어야 한다.
- Setup 분석은 가장 늦게 도착하는 데이터가 다음 캡처 에지에 맞는지 확인한다.
- Hold 분석은 같은 에지에서 출발한 새 데이터가 기존 값을 너무 일찍 바꾸는지 확인한다.

## Slack 계산

- 같은 주파수의 단일 주기 경로에서 skew와 uncertainty를 제외하면 setup slack은 `T − tCQ(max) − tpath(max) − tsetup`이다.
- 같은 조건에서 hold slack은 `tCQ(min) + tpath(min) − thold`이다.
- 최소 데이터 지연이 0.25 ns이고 hold 요구가 0.10 ns이면 hold 여유는 0.15 ns다.
- 클록 주기를 늘리면 setup 여유가 늘지만 같은 에지를 기준으로 계산한 hold 여유는 그대로다.




<!-- visual-operation:start -->
## 한 샘플링 Edge 앞뒤의 안정 구간

![[_Attachment/notes-diagrams/digital-setup-and-hold-time-operation.svg|550]]

Setup은 수신 Clock Edge 직전, Hold는 직후에 데이터가 안정되어야 하는 요구다. 둘은 같은 신호의 상승·하강 시간이나 한 Clock 주기 전체와 같지 않다.

Setup은 보통 다음 에지까지의 최대 데이터 지연, Hold는 현재 에지 이후의 최소 데이터 지연과 연결된다. Clock 주기를 늘리면 Setup은 나아질 수 있지만 같은 에지의 Hold 위반은 자동으로 해결되지 않는다.
<!-- visual-operation:end -->

# 4. 예시

최소 t_CQ+t_path=0.25 ns, t_hold=0.10 ns, skew=0이면 Hold Slack=0.15 ns다.



<!-- visual-example:start -->
## 예제를 읽는 순서

샘플링 에지가 10 ns, Setup 1 ns, Hold 0.5 ns라면 이 예의 데이터는 9~10.5 ns 동안 안정되어야 한다. 8 ns나 11 ns의 변화와 9.8 ns의 변화를 구분해 본다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

클록 주기를 늘리면 일반적인 단일 주기 Setup 여유는 개선되지만 같은 에지의 Hold 위반은 해결되지 않는다.

# 6. 관련 노트

- [[30. Notes/Digital/Critical Path|Critical Path]]
- [[30. Notes/Digital/Clock Skew|Clock Skew]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
