---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Noise Margin은 송신 출력 전압과 수신 입력 판정 기준 사이에 남는 잡음 허용 여유다.

- Noise Margin은 앞단 출력에 잡음이 더해져도 뒷단 입력이 같은 논리값으로 판단할 수 있는 전압 여유다.
- $V_{OL(max)}$는 출력 LOW의 최대 보장값이고 $V_{OH(min)}$는 출력 HIGH의 최소 보장값이다.
- $V_{IL(max)}$는 입력 LOW로 해석되는 최대 전압이고 $V_{IH(min)}$는 입력 HIGH로 해석되는 최소 전압이다.
- 두 입력 기준 사이의 전압은 수신기의 논리 판단이 보장되지 않는 구간이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/noise.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 세로 화살표 NM_H·NM_L: 전압 차이로 나타낸 잡음 여유. 전류 방향이나 시간 흐름을 나타내는 화살표가 아니다.
<!-- diagram-reading:end -->

왼쪽은 출력 보장 LOW/HIGH, 오른쪽은 입력 허용 LOW/HIGH 범위다.
같은 높이의 전압 기준을 비교해 LOW와 HIGH 여유를 각각 읽는다.


# 3. 동작과 사용

## VTC에서 읽는 법

- [[30. Notes/Circuit/CMOS Inverter|CMOS Inverter]]의 전형적인 VTC에서 전이 구간 양쪽의 기울기 $-1$인 점을 각각 $V_{IL}$과 $V_{IH}$로 잡을 수 있다.
- 제품이나 셀을 확인할 때는 사용할 조건에서 명세가 보장하는 입출력 전압을 적용한다.
- 연결하는 두 소자가 다르면 출력 기준은 앞단에서 가져오고 입력 기준은 뒷단에서 가져온다.




<!-- visual-operation:start -->
## 송신 보장값과 수신 한계 사이의 여유

![[_Attachment/notes-diagrams/circuit-noise-margin-operation.svg|550]]

HIGH에서는 송신기의 가장 낮은 보장 HIGH와 수신기의 최소 HIGH 요구값을 비교한다. LOW에서는 수신기가 LOW로 받아들이는 상한과 송신기의 가장 높은 보장 LOW를 비교한다.

모두 한 소자의 대표값에서 가져오는 것이 아니라, 실제 연결하는 송신기와 수신기의 보장 조건을 짝지어야 한다. 부하 전류·전원·온도 조건도 그 보장값에 포함된다.
<!-- visual-operation:end -->

# 4. 예시

V_OL(max)=0.4 V, V_IL(max)=0.8 V이면 NM_L=0.4 V다.
V_OH(min)=3.0 V, V_IH(min)=2.3 V이면 NM_H=0.7 V다.

## 계산 예시

- LOW의 여유는 $NM_L=V_{IL(max)}-V_{OL(max)}$이다.
- HIGH의 여유는 $NM_H=V_{OH(min)}-V_{IH(min)}$이다.
- $V_{OH(min)}=3.0\,\mathrm V$이고 $V_{IH(min)}=2.3\,\mathrm V$이면 HIGH의 여유는 0.7 V다.
- $V_{OL(max)}=0.4\,\mathrm V$이고 $V_{IL(max)}=0.8\,\mathrm V$이면 LOW의 여유는 0.4 V다.



<!-- visual-example:start -->
## 예제를 읽는 순서

0.4 V의 LOW에 +0.3 V 잡음이 더해져도 0.7 V이므로 예시 수신 한계 0.8 V 안에 있다. +0.5 V가 더해진 0.9 V는 보장된 LOW 범위를 벗어나며 곧바로 HIGH라고 판정할 수는 없다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

스위칭점 V_M과 입력 보장값 V_IL·V_IH는 다른 개념이다.
앞단의 출력 기준과 뒷단의 입력 기준을 함께 사용한다.

# 6. 관련 노트

- [[30. Notes/Circuit/CMOS Inverter|CMOS Inverter]]
- [[30. Notes/Circuit/NAND|NAND]]
- [[30. Notes/Circuit/NOR|NOR]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
