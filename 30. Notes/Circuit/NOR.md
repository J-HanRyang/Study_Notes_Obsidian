---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

NOR는 OR 결과를 반전하며 모든 입력이 LOW일 때만 HIGH를 출력하는 논리 게이트다.

- NOR는 OR 결과를 반전한 논리 게이트다.
- 2입력 NOR의 출력은 $Y=\overline{A+B}$이며 두 입력이 모두 LOW일 때만 HIGH다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/nor.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: PMOS 직렬 경로는 A와 B가 모두 LOW일 때 도통한다. NMOS 병렬 경로는 하나만 HIGH여도 출력에서 GND로 연결된다.
<!-- diagram-reading:end -->

2입력 CMOS NOR의 위쪽 PMOS는 직렬이고 아래쪽 NMOS는 병렬이다.
입력 하나만 HIGH여도 출력에서 GND로 가는 경로가 생긴다.


# 3. 동작과 사용

## CMOS 구조

- Pull-down의 NMOS 두 개는 병렬로 연결하여 하나 이상의 입력이 HIGH이면 GND 경로를 만든다.
- Pull-up의 PMOS 두 개는 직렬로 연결하여 두 입력이 모두 LOW일 때 VDD 경로를 만든다.
- 예를 들어 A=1, B=0이면 NMOS A가 켜져 출력이 LOW가 되고 PMOS A가 꺼져 충전 경로가 끊긴다.
- 3입력 NOR는 NMOS 세 개를 병렬로 연결하고 PMOS 세 개를 직렬로 연결한다.




<!-- visual-operation:start -->
## NOR: 어느 NMOS 하나만 ON이어도 방전

![[_Attachment/notes-diagrams/circuit-nor-operation.svg|550]]

NOR는 NAND와 반대로 NMOS가 병렬, PMOS가 직렬이다. 입력 하나가 HIGH이면 그 NMOS가 바로 GND 경로를 만들고 같은 입력의 PMOS는 충전 경로를 끊는다.

출력을 HIGH로 올리려면 모든 입력이 LOW여야 한다. 직렬 PMOS를 통해 출력 커패시터를 충전하므로 입력 수가 늘면 상승 경로의 저항과 내부 노드 영향도 함께 생각한다.
<!-- visual-operation:end -->

# 4. 예시

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

## 지연과 복습

- 출력이 올라갈 때 켜진 PMOS들을 직렬로 지나므로 같은 크기의 단일 PMOS 경로보다 등가 저항이 커질 수 있다.
- 실제 상승 지연은 PMOS 크기와 출력 부하의 영향도 받는다.
- 3입력 NOR에서 입력 하나만 HIGH여도 출력이 방전되는 이유를 전류 경로로 설명해 본다.



<!-- visual-example:start -->
## 예제를 읽는 순서

3입력 NOR에서 001은 출력 0이다. 마지막 입력의 NMOS 하나가 켜지는 것으로 충분하다. 000일 때만 세 PMOS가 모두 이어져 출력이 1이 된다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

NAND와 NOR는 Pull-up과 Pull-down의 직렬·병렬 배치가 반대다.
상승·하강 지연도 같다고 가정하지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/NAND|NAND]]에서는 NMOS 쪽에 직렬 경로가 생긴다.
- [[30. Notes/Circuit/CMOS Inverter|CMOS Inverter]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
