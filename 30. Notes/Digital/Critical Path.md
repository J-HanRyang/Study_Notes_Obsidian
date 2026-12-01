---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Critical Path는 주어진 타이밍 제약에서 Slack이 가장 작은 경로다.

- Critical Path는 지정된 타이밍 조건에서 여유가 가장 작은 경로다.
- 같은 클록 조건의 단순한 레지스터 간 예제에서는 총 Setup 요구 시간이 가장 긴 경로가 클록 주기를 제한한다.
- 레지스터 간 경로는 `Launch Register → 조합논리와 배선 → Capture Register` 순서로 읽는다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/timing.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 위쪽 화살표: Register 사이 데이터가 전달되는 방향. 아래 Setup/Hold 표시는 Capture Edge 전후의 안정 시간 구간이다.
<!-- diagram-reading:end -->

클록 출발 뒤 t_CQ, 조합논리·배선 지연을 거쳐 수신 입력에 데이터가 도착한다.
다음 수신 에지 전 t_setup만큼 먼저 안정되어야 한다.


# 3. 동작과 사용

## Setup 조건

- 같은 클록의 한 주기 경로에서 Skew와 Uncertainty를 제외하면 $T_{clk(min)}=t_{CQ}+t_{logic}+t_{setup}$이다.
- $t_{CQ}$는 출발 레지스터의 Clock-to-Q 지연이다.
- $t_{logic}$은 조합논리와 배선의 [[30. Notes/Circuit/Propagation Delay|전파 지연]]을 합친 값이다.
- Setup Slack은 데이터가 도착해야 하는 시각에서 실제 도착 시각을 뺀 값이다.
- Setup Slack이 음수면 주어진 조건에서 Setup 위반이다.
- Hold는 데이터가 너무 일찍 바뀌지 않는지 별도의 조건으로 확인한다.
- [[30. Notes/Digital/Setup and Hold Time|Setup과 Hold]]의 최소 지연 식에 [[30. Notes/Digital/Clock Skew|Clock Skew]]를 반영하면 수신 클록이 늦어질 때의 hold 여유를 계산할 수 있다.




<!-- visual-operation:start -->
## 한 주기 안의 최대 지연 예산

![[_Attachment/notes-diagrams/digital-critical-path-operation.svg|550]]

Setup 검사는 데이터가 다음 수신 에지 전에 충분히 일찍 도착하는지 본다. FF 내부 출발 지연, 조합·배선 지연, 수신 FF Setup 요구를 합쳐 한 주기의 예산과 비교한다.

Critical Path는 단순히 게이트 개수가 가장 많은 경로라는 뜻이 아니다. 실제 셀 특성, 입력 Slew, 부하와 배선 때문에 같은 논리 단계 수에서도 지연이 달라진다. Hold의 최소 지연 경로는 별도 검사다.
<!-- visual-operation:end -->

# 4. 예시

T=10 ns, t_CQ=1 ns, t_logic=7 ns, t_setup=1 ns이면 Skew와 Uncertainty를 제외한 Setup Slack은 1 ns다.

## 계산 예시

- 클록 주기가 10 ns이고 $t_{CQ}=1\,\mathrm{ns}$, $t_{logic}=7\,\mathrm{ns}$, $t_{setup}=1\,\mathrm{ns}$이면 Setup Slack은 $10-(1+7+1)=1\,\mathrm{ns}$이다.
- 같은 경로의 조합논리 지연이 9 ns로 늘면 Setup Slack은 $-1\,\mathrm{ns}$가 된다.
- 실제 STA 결과에서는 적용한 클록 제약과 Skew, Uncertainty 및 동작 조건을 함께 확인한다.



<!-- visual-example:start -->
## 예제를 읽는 순서

주기 1 ns, tCQ=0.1 ns, Setup=0.1 ns, Uncertainty=0.1 ns, Skew=0이면 조합·배선에 남는 예산은 0.7 ns다. 해당 경로가 0.8 ns라면 Setup Slack은 −0.1 ns다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

게이트 수가 가장 많다는 이유만으로 Critical Path로 정하지 않는다.
서로 다른 클록·예외·주기 제약을 고려한 Slack으로 비교한다.

# 6. 관련 노트

- [[30. Notes/Digital/Clock Skew|Clock Skew]]
- [[30. Notes/Digital/Setup and Hold Time|Setup and Hold Time]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
