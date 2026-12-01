---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

NAND는 AND 결과를 반전하며 모든 입력이 HIGH일 때만 LOW를 출력하는 논리 게이트다.

- NAND는 AND 결과를 반전한 논리 게이트다.
- 2입력 NAND의 출력은 $Y=\overline{AB}$이며 두 입력이 모두 HIGH일 때만 LOW다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/nand.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: A·B는 각 PMOS/NMOS의 Gate 입력 이름이다. 소자 옆 D·S는 Drain·Source이며 출력선과 구분해 읽는다.
<!-- diagram-reading:end -->

2입력 CMOS NAND의 위쪽 PMOS는 병렬이고 아래쪽 NMOS는 직렬이다.
A와 B Gate는 같은 이름의 PMOS·NMOS에 각각 연결한다.


# 3. 동작과 사용

## CMOS 구조

- Pull-down의 NMOS 두 개는 직렬로 연결하여 두 입력이 모두 HIGH일 때 GND 경로를 만든다.
- Pull-up의 PMOS 두 개는 병렬로 연결하여 하나 이상의 입력이 LOW이면 VDD 경로를 만든다.
- 예를 들어 A=1, B=0이면 NMOS B가 꺼져 방전 경로가 끊기고 PMOS B가 켜져 출력이 HIGH가 된다.




<!-- visual-operation:start -->
## NAND: 방전하려면 두 NMOS가 모두 ON

![[_Attachment/notes-diagrams/circuit-nand-operation.svg|550]]

출력을 LOW로 만드는 경로부터 추적하면 진리표를 외우지 않아도 동작을 설명할 수 있다. 직렬 NMOS 중 하나라도 꺼지면 방전 경로가 끊기고, 그 LOW 입력에 대응하는 PMOS가 병렬 충전 경로를 만든다.

출력이 바뀌는 순간에는 부하 커패시터를 충전하거나 방전해야 한다. NMOS 직렬 스택은 방전 저항과 내부 노드 전하에 영향을 주므로 진리표가 같아도 전파 지연은 입력 조건별로 달라질 수 있다.
<!-- visual-operation:end -->

# 4. 예시

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## 지연과 복습

- 출력이 내려갈 때 켜진 NMOS들을 직렬로 지나므로 같은 크기의 단일 NMOS 경로보다 등가 저항이 커질 수 있다.
- 각 NMOS를 $2\,\mathrm{k\Omega}$으로 근사한 3입력 NAND와 $10\,\mathrm{pF}$ 부하에서는 [[30. Notes/Circuit/RC Delay|RC 시간상수]]가 60 ns다.
- 입력이 세 개로 늘었을 때 어느 입력 조합에서만 방전 경로가 완성되는지 그려 본다.



<!-- visual-example:start -->
## 예제를 읽는 순서

3입력 NAND에서 110은 LOW 출력 조건이 아니다. 마지막 NMOS가 꺼져 있기 때문이다. 111이 되었을 때만 세 소자가 이어진 GND 경로가 완성된다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

NMOS 직렬 경로를 켜려면 모든 입력이 HIGH여야 한다.
스택 수가 증가하면 등가 저항뿐 아니라 내부 노드 capacitance도 영향을 준다.

# 6. 관련 노트

- [[30. Notes/Circuit/NOR|NOR]]의 Pull-up과 Pull-down 배치를 비교한다.
- [[30. Notes/Circuit/CMOS Inverter|CMOS Inverter]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
