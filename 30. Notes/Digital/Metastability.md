---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Metastability는 FF가 입력 타이밍 조건을 만족하지 못해 출력이 안정된 논리값에 도달하는 시간이 길어질 수 있는 현상이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/metastability-structure.svg|550]]

첫 FF에 발생할 수 있는 불안정성이 다음 단계까지 전파될 확률을 낮추기 위해 안정화 시간을 확보한다.
소비 로직은 마지막 FF의 출력을 사용한다.

# 3. 동작과 사용

## 발생 조건

- 입력이 수신 클록의 setup·hold 구간에서 변하면 플립플롭 출력이 안정된 논리값에 도달하는 시간이 길어질 수 있다.

## 2-FF Synchronizer

- 첫 플립플롭이 비동기 입력을 받고 두 번째 플립플롭이 다음 수신 에지에서 첫 단계 출력을 샘플링한다.
- 첫 단계 출력은 두 번째 단계로만 보내고 소비 로직은 마지막 단계 출력을 사용한다.
- 두 단계 사이의 배선 지연이 길어지면 첫 단계가 안정화될 시간이 줄어든다.

## MTBF 읽기

- MTBF는 동기화 실패 사이의 평균 시간을 추정한 값이다.
- 같은 소자 조건에서 안정화 시간이 늘면 MTBF가 증가하고 입력 전이율이나 수신 클록 주파수가 높아지면 감소한다.
- 디지털 시뮬레이션으로는 아날로그 안정화 시간을 재현하기 어려워 CDC 구조와 배치 조건도 확인한다.




<!-- visual-operation:start -->
## 샘플링 경계의 변화와 안정화 시간

![[_Attachment/notes-diagrams/digital-metastability-operation.svg|550]]

입력이 수신 Clock Edge의 Setup·Hold 창 근처에서 바뀌면 첫 FF가 0 또는 1로 안정되는 시간이 길어질 수 있다. 위 도식의 흔들리는 선은 확률적인 아날로그 안정화 현상을 개념적으로 표현한 것이며 실제 전압 파형이나 고정 지연을 뜻하지 않는다.

두 번째 FF는 다음 수신 에지에서 첫 FF의 결과를 받는다. 두 FF 사이 배선·Setup 시간 등을 빼고 남는 시간이 안정화 여유이며, 소비 로직은 첫 FF를 직접 쓰지 않고 마지막 FF 출력을 사용한다.
<!-- visual-operation:end -->

# 4. 예시

수신 주기를 길게 하거나 두 FF 사이 배선을 짧게 해 안정화 시간을 늘리면 같은 소자 조건에서 MTBF가 개선된다.



<!-- visual-example:start -->
## 예제를 읽는 순서

2-FF를 넣고도 첫 단계 Q를 여러 로직에 분기하면 불안정성을 그대로 퍼뜨릴 수 있다. 구조 검사에서는 첫 단계의 Fan-out, 단계 사이의 조합 논리 유무와 배치 거리를 함께 확인한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

2-FF는 확률을 낮추는 구조이며 Metastability를 수학적으로 0으로 만들지는 않는다.
일반 RTL 파형의 X 검출만으로 아날로그 실패 확률을 검증할 수 없다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC|CDC]]
- [[30. Notes/Digital/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/Handshake CDC|Handshake CDC]]
- [[30. Notes/Digital/Gray Code|Gray Code]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
