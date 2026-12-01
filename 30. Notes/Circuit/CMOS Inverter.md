---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

CMOS Inverter는 PMOS Pull-up과 NMOS Pull-down을 조합해 입력 논리값을 반전하는 회로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/inverter.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: PMOS와 NMOS의 Gate는 Vin에, Drain은 Vout에 연결된다. 동그라미는 PMOS Gate 표시이며 화살표가 아니다.
<!-- diagram-reading:end -->

PMOS Source는 VDD, NMOS Source는 GND에 놓인다.
두 Gate를 Vin에 함께 연결하고 두 Drain의 접점을 Vout으로 사용한다.
C_L은 배선과 다음 단의 입력이 만드는 출력 부하다.


# 3. 동작과 사용

## 뜻과 구조

- CMOS 인버터는 입력의 논리값을 뒤집는 회로다.
- 위쪽 PMOS는 VDD와 출력을 연결하는 Pull-up이고 아래쪽 NMOS는 출력과 GND를 연결하는 Pull-down이다.
- 두 [[30. Notes/Circuit/MOSFET|MOSFET]]의 Gate는 같은 입력에 연결되고 Drain이 만나는 곳이 출력이다.

## 입력을 바꿨을 때

- 입력이 LOW면 PMOS가 켜져 출력 부하를 충전하고 출력이 HIGH로 올라간다.
- 입력이 HIGH면 NMOS가 켜져 출력 부하를 방전하고 출력이 LOW로 내려간다.
- 입력이 중간 전압을 통과할 때 두 소자가 동시에 켜지는 구간이 생길 수 있다.
- 출력 부하의 충전과 방전에는 시간이 걸리므로 입력과 출력 파형의 에지 사이에 지연이 생긴다.

## VTC 읽기

- VTC는 입력 전압에 따른 정상상태 출력 전압을 그린 Voltage Transfer Characteristic이다.
- 가로축은 입력 전압이고 세로축은 출력 전압이다.
- 인버터의 스위칭점 $V_M$은 VTC와 $V_{out}=V_{in}$이 만나는 점이다.
- [[30. Notes/Circuit/Noise Margin|Noise Margin]] 계산에는 입력 판정 한계인 $V_{IL}$과 $V_{IH}$ 및 출력 보장 범위가 필요하다.




<!-- visual-operation:start -->
## 입력과 반대가 되는 출력

![[_Attachment/notes-diagrams/circuit-cmos-inverter-operation.svg|550]]

입력 LOW에서는 PMOS가 출력 커패시터를 충전하고 NMOS는 꺼진다. 입력 HIGH에서는 PMOS가 꺼지고 NMOS가 커패시터를 방전한다. 그림은 정상 논리값의 관계를 보여주며, 실제 에지의 지연과 상승·하강 곡선은 생략했다.

부하 커패시터가 커지면 같은 전류로 전압을 바꾸는 데 더 오래 걸린다. 출력이 논리값을 바꾸는 과정은 단순한 기호 반전이 아니라 전하를 옮기는 과정이다.
<!-- visual-operation:end -->

# 4. 예시

Vin=LOW에서는 PMOS가 C_L을 충전하고 Vin=HIGH에서는 NMOS가 방전한다.
출력이 전환되는 동안에는 부하 충·방전 전류와 두 소자의 순간 동시 도통 전류가 생길 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

Vin을 LOW에서 HIGH로 바꿀 때 관찰할 순서는 NMOS 도통, 출력 전하 방전, Vout의 LOW 도달이다. PMOS가 켜진다고 해석하면 전류 경로와 출력 극성이 뒤바뀐다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

입력 HIGH를 PMOS ON으로 읽지 않는다.
PMOS는 Source보다 Gate가 충분히 낮을 때 켜진다.

# 6. 관련 노트

- [[30. Notes/Circuit/RC Delay|RC Delay]]에서 충전과 방전의 시간상수를 확인한다.
- [[30. Notes/Circuit/NAND|NAND]]
- [[30. Notes/Circuit/NOR|NOR]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
