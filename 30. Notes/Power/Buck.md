---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Buck은 스위치와 인덕터·커패시터로 입력보다 낮은 양의 DC 전압을 만드는 강압 컨버터다.

- Buck은 입력보다 낮은 양의 출력 전압을 만드는 DC-DC 변환 구조다.
- 스위칭으로 인덕터에 에너지를 저장하고 부하에 전달한다.

# 2. 구조와 그림

**Q ON 회로**

![[_Attachment/notes-diagrams/buck-on.svg|550]]

**Q OFF 회로**

![[_Attachment/notes-diagrams/buck-off.svg|550]]

그림은 비동기 Buck이며 다이오드의 Anode는 GND, Cathode는 SW다.
ON 그림은 Q가 도통할 때 Vin → Q → L → 부하 → GND로 흐르는 전류를 보여준다.

OFF 그림은 Q가 차단돼도 GND → D → L → 부하 → GND로 이어지는 전류를 보여준다.

화살표는 관습적인 전류의 방향이며 전자 이동 방향과 반대다.
ON/OFF는 Q의 상태이고, 두 그림은 인덕터 전류가 0보다 큰 CCM 구간을 가정한다.
C와 부하는 출력과 GND 사이에 병렬로 연결된다.

# 3. 동작과 사용

## 기본 회로

- 기본 비동기 Buck의 전력 경로는 `Vin → 스위치 → SW 노드 → 인덕터 → Vout`이다.
- 스위치가 꺼진 동안에도 인덕터 전류가 흐를 수 있도록 다이오드 경로가 필요하다.
- 출력 커패시터는 출력 전압의 주기적인 변동을 완화한다.
- 동기식 Buck은 다이오드 경로 대신 Low-side MOSFET을 사용하며 [[30. Notes/Power/DrMOS|DrMOS]]가 두 MOSFET과 Gate Driver를 묶을 수 있다.

## 한 주기의 동작

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/power-buck-operation.svg|550]]

스위치가 ON이면 인덕터 양단에 Vin−Vo가 걸려 전류가 증가한다. OFF에서는 다이오드나 동기 정류 소자가 전류 경로를 이어 주고 인덕터 전압이 −Vo가 되어 전류가 감소한다. OFF를 전류가 0인 상태로 읽으면 안 된다.

출력 평균이 일정한 정상상태에서는 주기마다 늘어난 전류와 줄어든 전류가 같아진다. 그 Volt-second 평형에서 Vo=D·Vin이 나온다. 아래 파형은 0 A 위에서 움직이는 CCM의 개념도다.
<!-- visual-operation:end -->



| 상태 | 인덕터 전류 경로 | 인덕터 전압 | 전류 변화 |
|---|---|---|---|
| ON | Vin → 스위치 → 인덕터 → 부하 | $V_{in}-V_o$ | 증가 |
| OFF | GND → 다이오드 → 인덕터 → 부하 | $-V_o$ | 감소 |

- OFF여도 인덕터는 부하에 전류를 계속 공급한다.
- [[30. Notes/Power/CCM|CCM]]의 이상적인 정상상태에서 인덕터 전압의 주기 평균은 0이다.
- 이 조건에서 출력 전압은 $V_o=D V_{in}$이다.
- $D$는 [[30. Notes/Power/Duty-Cycle|Duty Cycle]]이다.

## 파형을 볼 때

- 인덕터 전류가 주기 내내 0보다 크면 CCM이다.
- 인덕터 전류가 0에 도달해 머무는 구간이 있으면 [[30. Notes/Power/DCM|DCM]]이다.
- DCM에서는 출력이 듀티만으로 정해지지 않는다.
- 출력의 [[30. Notes/Power/Ripple|Ripple]]과 시동 과도응답은 구분한다.


# 4. 예시

Vin=12 V, D=0.25인 이상적 CCM이면 Vout=3 V다.
L=10 µH, f=500 kHz라면 ON 0.5 µs 동안 Δi_L=(12−3)×0.5 µs/10 µH=0.45 A다.


<!-- visual-example:start -->
## 예제를 읽는 순서

12 V를 3 V로 낮추는 이상적 Buck에서 D=0.25다. 500 kHz, L=10 µH라면 ON 0.5 µs에 0.45 A 증가하고 OFF 1.5 µs에 0.45 A 감소한다. 이 계산으로 ON/OFF 경사와 주기 평형을 함께 확인한다.
<!-- visual-example:end -->

## 복습

- ON과 OFF에서 인덕터 전류 경로를 각각 그릴 수 있는가?
- OFF 때 부하에 에너지를 공급하는 경로를 설명할 수 있는가?
- 같은 듀티에서도 CCM과 DCM의 결과가 달라지는 이유는 무엇인가?


<!-- visual-worked:start -->
## 전류 변화량을 파형과 연결

![[_Attachment/notes-diagrams/buck-worked.svg|550]]

세로축은 주기 시작 전류를 뺀 변화량이다. 따라서 그림의 0은 실제 인덕터 전류 0 A가 아니다. ON 0.5 µs의 +0.45 A와 OFF 1.5 µs의 −0.45 A가 상쇄된다.
<!-- visual-worked:end -->

# 5. 헷갈리는 점

평균 출력이 3 V여도 SW 노드는 0 V 근처와 Vin 근처 사이를 전환한다.
출력 전압과 SW 파형을 혼동하지 않는다.

- 스위치를 끈다고 인덕터 전류가 즉시 0이 되지는 않는다.
- 이상적인 $V_o=D V_{in}$ 식을 손실이 있는 모든 동작에 그대로 적용하지 않는다.
- 부하와 제어 루프가 바뀌면 실제 출력도 달라질 수 있다.

# 6. 관련 노트

- [[30. Notes/Power/Boost|Boost]]는 입력보다 높은 출력을 만든다.
- [[30. Notes/Power/Buck-Boost|Buck-Boost]]는 반전형과 비반전형 구조를 구분해야 한다.
- [[30. Notes/Power/DrMOS|DrMOS]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
