---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Propagation Delay는 입력의 기준 전압 통과부터 대응하는 출력의 기준 전압 통과까지 걸리는 시간이다.

- Propagation Delay는 입력 변화가 출력에 전달되는 데 걸리는 시간이다.
- 입력과 출력이 각각 기준 전압을 통과한 두 시점의 차로 측정하며 간단한 파형 예제에서는 각 신호의 50% 지점을 쓴다.
- $t_{PHL}$은 출력이 HIGH에서 LOW로 바뀌는 전파 지연이고 $t_{PLH}$는 반대 방향의 전파 지연이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/delay.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: t_PHL 가로 화살표: 입력 50%부터 출력 50%까지의 시간차. 전류 방향과 출력 한 신호의 Fall Time은 별개의 양이다.
<!-- diagram-reading:end -->

입력 상승이 출력 하강으로 전달되는 인버터 예시다.
입력 50%와 출력 50% 사이가 t_PHL이고 한 출력의 10~90% 이동은 Rise/Fall Time이다.


# 3. 동작과 사용

## Rise Time과 Fall Time

- Rise Time과 Fall Time은 한 신호가 두 전압 기준 사이를 이동하는 시간이다.
- 예를 들어 상승 시간은 출력의 10%에서 90%까지 걸린 시간으로 측정할 수 있다.
- 입력 Slew, 출력 부하, 배선 기생 성분과 셀 구동 능력이 전파 지연에 영향을 준다.
- 실제 측정 기준은 데이터시트나 셀 라이브러리에서 확인한다.




<!-- visual-operation:start -->
## 같은 신호의 에지 시간과 경로 지연

![[_Attachment/notes-diagrams/circuit-propagation-delay-operation.svg|550]]

입력과 출력의 기준 전압 통과 시각 차이가 전파 지연이다. 그림은 비반전 경로의 지연을 한 칸으로 표현했으며 실제 측정에서는 두 신호의 지정된 임계점을 찾는다.

출력 하나에서 10%부터 90%까지 올라가는 시간은 상승 시간이다. 입력에서 출력까지의 시간과 한 출력 에지 자체의 시간을 구분해야 느린 입력 때문인지 큰 부하 때문인지 원인을 좁힐 수 있다.
<!-- visual-operation:end -->

# 4. 예시

입력 50%가 2 ns, 출력 50%가 2.8 ns이면 해당 전파 지연은 0.8 ns다.

## 여러 게이트를 거치는 예시

- 한 경로에서 AND 지연이 40 ps이고 이어지는 OR 지연이 25 ps라면 고정 지연을 가정했을 때 합은 65 ps다.
- 실제 타이밍 분석에서는 이전 셀의 출력 Slew와 배선·부하가 다음 셀의 지연에 반영된다.
- 병렬 경로는 각 경로의 도착 시각을 비교해 [[30. Notes/Digital/Critical Path|Critical Path]]를 찾는다.



<!-- visual-example:start -->
## 예제를 읽는 순서

입력 50%가 2.0 ns, 출력 50%가 2.8 ns면 지연은 0.8 ns다. 출력 10%가 2.4 ns, 90%가 3.2 ns라면 상승 시간도 우연히 0.8 ns지만 서로 다른 두 측정이다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

서로 다른 신호 사이의 Propagation Delay와 한 신호 자체의 전환 시간을 섞지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/RC Delay|RC Delay]]
- [[30. Notes/Digital/Setup and Hold Time|Setup and Hold Time]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
