---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Clock Skew는 같은 기준 클록 에지가 서로 다른 Register에 도착하는 시간 차다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/timing.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 위쪽 화살표: Register 사이 데이터가 전달되는 방향. 아래 Setup/Hold 표시는 Capture Edge 전후의 안정 시간 구간이다.
<!-- diagram-reading:end -->

Launch FF의 출발 시각과 Capture FF의 수신 시각을 구분한다.
이 노트는 skew=t_capture−t_launch 부호를 사용한다.


# 3. 동작과 사용

## 정의와 부호

- 동일한 기준 에지가 두 레지스터에 도착하는 시간차를 clock skew라고 한다.
- 여기서는 `skew = capture clock 도착 시각 − launch clock 도착 시각`으로 정의한다.

## Setup과 Hold에 미치는 영향

- 같은 클록의 한 주기 경로에서 setup slack에는 skew를 더하고 hold slack에서는 skew를 뺀다.
- 수신 클록이 늦으면 다음 캡처 에지까지 시간이 늘고 기존 데이터를 유지해야 하는 구간도 늦게 끝난다.
- 수신 클록이 일찍 오면 setup 여유는 줄고 hold 여유는 늘어난다.




<!-- visual-operation:start -->
## 수신 클록이 늦게 도착하는 양의 Skew

![[_Attachment/notes-diagrams/digital-clock-skew-operation.svg|550]]

같은 주기의 기준 Clock Edge가 송신 FF와 수신 FF에 도착하는 시각 차이를 Skew로 정의한다. 부호를 먼저 적지 않으면 Setup과 Hold에 미치는 영향을 거꾸로 해석하기 쉽다.

수신 Clock을 늦추면 다음 에지까지 데이터가 도달할 시간은 늘지만, 현재 에지 뒤의 기존 데이터를 보존해야 하는 시간도 뒤로 밀린다. 한 조정이 Setup에 유리해도 Hold에는 불리할 수 있다.
<!-- visual-operation:end -->

# 4. 예시

Capture clock이 0.2 ns 늦으면 이 부호 정의에서 skew=+0.2 ns다.
단순 Setup 여유에는 유리하고 Hold 여유에는 불리하다.

## Hold 복습 예제

- 최소 데이터 지연 0.25 ns, hold 요구 0.10 ns에서 skew가 0이면 slack은 +0.15 ns다.
- 수신 클록이 0.20 ns 늦으면 hold slack은 `0.25 − 0.10 − 0.20 = −0.05 ns`다.
- 파형에서 출발 에지, 새 데이터의 최초 도착, 수신 에지 뒤 hold 종료 시점을 차례로 표시하면 부호를 검산할 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

송신 Clock이 0.10 ns, 수신 Clock이 0.25 ns에 도착하면 Skew는 +0.15 ns다. 같은 데이터 경로에서 다른 조건이 일정하면 Setup 여유는 0.15 ns 늘고 Hold 여유는 0.15 ns 줄어드는 방향이다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Jitter는 에지 시각의 시간적 변화이고 Skew는 관찰 지점 사이의 도착 차다.
STA 보고서의 부호·공통 경로 보정·Uncertainty 조건을 함께 읽는다.

# 6. 관련 노트

- [[30. Notes/Digital/Critical Path|Critical Path]]
- [[30. Notes/Digital/Setup and Hold Time|Setup and Hold Time]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
