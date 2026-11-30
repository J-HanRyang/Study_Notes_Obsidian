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

![[_Attachment/notes-diagrams/nor.svg|1100]]

2입력 CMOS NOR의 위쪽 PMOS는 직렬이고 아래쪽 NMOS는 병렬이다.
입력 하나만 HIGH여도 출력에서 GND로 가는 경로가 생긴다.

# 3. 동작과 사용

## CMOS 구조

- Pull-down의 NMOS 두 개는 병렬로 연결하여 하나 이상의 입력이 HIGH이면 GND 경로를 만든다.
- Pull-up의 PMOS 두 개는 직렬로 연결하여 두 입력이 모두 LOW일 때 VDD 경로를 만든다.
- 예를 들어 A=1, B=0이면 NMOS A가 켜져 출력이 LOW가 되고 PMOS A가 꺼져 충전 경로가 끊긴다.
- 3입력 NOR는 NMOS 세 개를 병렬로 연결하고 PMOS 세 개를 직렬로 연결한다.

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

# 5. 헷갈리는 점

NAND와 NOR는 Pull-up과 Pull-down의 직렬·병렬 배치가 반대다.
상승·하강 지연도 같다고 가정하지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/Logic/NAND|NAND]]에서는 NMOS 쪽에 직렬 경로가 생긴다.
- [[30. Notes/Circuit/Logic/CMOS Inverter|CMOS Inverter]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
