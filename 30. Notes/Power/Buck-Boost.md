---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Buck-Boost는 출력 전압 크기를 입력보다 높이거나 낮출 수 있는 컨버터 계열이다.

- Buck-Boost는 입력보다 높거나 낮은 크기의 출력을 얻을 수 있는 DC-DC 변환 구조의 이름이다.
- 이름만 보고 출력의 극성을 정할 수는 없다.
- 반전형과 비반전형의 회로와 제어를 나눠 읽는다.

# 2. 구조와 그림

**Q ON 회로**

![[_Attachment/notes-diagrams/buckboost-on.svg|550]]

**Q OFF 회로**

![[_Attachment/notes-diagrams/buckboost-off.svg|550]]

그림은 기본 반전형이다.
Q는 Vin과 SW 사이, L은 SW와 GND 사이이고 다이오드의 Anode가 음의 출력, Cathode가 SW에 연결된다.
ON 그림은 Q가 도통할 때 Vin → Q → L → GND로 인덕터에 에너지를 저장하는 상태다.
이때 D는 차단되고 부하는 C가 공급한다.

OFF 그림은 Q가 차단될 때 GND → 부하 → 음의 출력 Vout → D → L → GND로 전류가 흐르는 상태다.

화살표는 관습적인 전류의 방향이며 전자 이동 방향과 반대다.
ON/OFF는 Q의 상태이고, 두 그림은 인덕터 전류가 0보다 큰 CCM 구간을 가정한다.
출력 커패시터의 양극은 GND 쪽이다.

# 3. 동작과 사용

## 기본 반전형

- ON 동안 인덕터에 에너지가 저장되고 출력 커패시터가 부하를 공급한다.
- OFF 동안 인덕터의 전압 극성이 바뀌고 저장된 에너지가 출력으로 이동한다.
- 공통 GND에 대한 출력 전압의 극성은 음수다.
- 이상적인 [[30. Notes/Power/CCM|CCM]] 정상상태에서는 $V_o=-D V_{in}/(1-D)$다.
- $D$는 [[30. Notes/Power/Duty-Cycle|Duty Cycle]]이다.

| $V_{in}=5\,V$일 때 $D$ | 이상적인 반전형 출력 |
|---|---|
| 0.25 | 약 −1.67 V |
| 0.50 | −5 V |
| 0.75 | −15 V |

- 이 계산은 소자 손실과 최대 전류, 듀티 제한을 무시한다.

## 비반전형

- 4-switch 비반전형은 입력과 출력 쪽 스위치 브리지 사이에 인덕터를 둔다.
- 입력이 출력보다 높으면 Buck, 낮으면 Boost 방식으로 제어할 수 있다.
- 전환 구간의 세부 제어는 사용하는 IC에 따라 달라진다.
- 반전형의 $-D/(1-D)$ 식을 비반전형에 그대로 대입하지 않는다.

## 파형과 조건

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/power-buck-boost-operation.svg|550]]

이 노트의 기본 회로는 출력 극성이 반대인 반전형이다. ON에서 인덕터에 에너지를 저장하고 OFF에서 다이오드를 통해 출력으로 전달한다. 전류의 기준 방향은 회로 그림의 iL 화살표와 일치시켜 읽는다.

출력은 음전압이지만 크기 |Vo|를 사용하면 Volt-second 평형이 Vin·D=|Vo|·(1−D)로 보인다. 출력 부호를 빼먹거나 비반전 4-switch 구조의 상세 전류 경로와 섞지 않는다.
<!-- visual-operation:end -->



- 인덕터 전류의 증가·감소 구간을 스위치 상태와 함께 본다.
- [[30. Notes/Power/DCM|DCM]]에서는 부하와 인덕턴스, 주파수도 변환비에 영향을 준다.
- 출력 [[30. Notes/Power/Ripple|Ripple]]과 시동 Overshoot는 다른 현상이다.
- 효율이 $\eta$이면 평균 전력의 크기는 $P_o=\eta P_{in}$이다.


# 4. 예시

Vin=5 V, D=0.5인 이상적 CCM 반전형이면 Vout=−5 V다.
이는 4-switch 비반전형의 출력 극성이나 Duty 관계를 뜻하지 않는다.


<!-- visual-example:start -->
## 예제를 읽는 순서

Vin=12 V, D=0.4인 이상적 CCM 반전형이면 Vo=−8 V다. L=10 µH, 주기 2 µs에서 ON 0.8 µs의 증가량은 0.96 A, OFF 1.2 µs의 감소량도 0.96 A다.
<!-- visual-example:end -->

## 복습

- 현재 회로의 출력이 양수인지 음수인지 먼저 판단할 수 있는가?
- ON과 OFF 동안 인덕터 전류 경로를 그릴 수 있는가?
- CCM 식을 적용할 수 없는 조건을 말할 수 있는가?


<!-- visual-worked:start -->
## 반전형의 전류 변화량 예제

![[_Attachment/notes-diagrams/buckboost-worked.svg|550]]

세로축은 주기 시작 전류 대비 변화량이다. ON 0.8 µs의 +0.96 A와 OFF 1.2 µs의 −0.96 A가 상쇄된다. 출력 전압은 −8 V지만 인덕터 전류의 기준 방향을 임의로 뒤집지 않는다.
<!-- visual-worked:end -->

# 5. 헷갈리는 점

회로 이름만으로 출력 부호를 결정하지 않는다.
반전형 출력의 GND 기준과 커패시터 극성을 반드시 확인한다.

# 6. 관련 노트

- [[30. Notes/Power/Buck|Buck]]과 [[30. Notes/Power/Boost|Boost]]의 에너지 경로를 먼저 비교한다.
- [[30. Notes/Power/DrMOS|DrMOS]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
