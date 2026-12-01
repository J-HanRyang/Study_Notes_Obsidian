---
type: term
domain: Power
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Boost는 인덕터에 저장한 에너지를 입력과 함께 출력에 전달해 입력보다 높은 양의 DC 전압을 만드는 승압 컨버터다.

- Boost는 입력보다 높은 양의 출력 전압을 만드는 DC-DC 변환 구조다.
- 인덕터에 저장한 에너지를 입력 전원과 함께 출력으로 전달한다.

# 2. 구조와 그림

**Q ON 회로**

![[_Attachment/notes-diagrams/boost-on.svg|550]]

**Q OFF 회로**

![[_Attachment/notes-diagrams/boost-off.svg|550]]

L은 Vin과 SW 사이, Q는 SW와 GND 사이, 다이오드는 SW에서 출력 방향으로 연결된다.
ON 그림은 Q가 도통할 때 Vin → L → Q → GND로 인덕터 전류가 증가하는 상태다.
이때 D는 차단되고 출력 부하는 C가 공급한다.

OFF 그림은 Q가 차단될 때 Vin → L → D → 부하 → GND로 전류가 흐르는 상태다.

화살표는 관습적인 전류의 방향이며 전자 이동 방향과 반대다.
ON/OFF는 Q의 상태이고, 두 그림은 인덕터 전류가 0보다 큰 CCM 구간을 가정한다.

# 3. 동작과 사용

## 기본 회로

- 기본 비동기 Boost는 `Vin → 인덕터 → SW 노드`로 연결된다.
- SW 노드에서 스위치는 GND 쪽으로, 다이오드는 출력 쪽으로 연결된다.
- 출력 커패시터는 스위치 ON 동안 부하를 공급한다.

## 한 주기의 동작

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/power-boost-operation.svg|550]]

Q가 켜져 있을 때 인덕터에 Vin이 걸려 전류가 증가하고 다이오드는 차단된다. 이 구간에서 출력 커패시터가 부하에 에너지를 공급한다. Q가 꺼지면 인덕터와 입력이 함께 다이오드를 통해 출력에 에너지를 전달한다.

정상 CCM에서는 인덕터 전류가 주기 끝에 처음 값으로 돌아오므로 ON 증가량과 OFF 감소량이 같아야 한다. 스위치를 켠 구간에 곧바로 출력으로 에너지가 전달된다고 읽으면 동작을 거꾸로 해석하게 된다.
<!-- visual-operation:end -->



| 상태 | 에너지 이동 | 인덕터 전류 |
|---|---|---|
| ON | 입력 → 인덕터 → 스위치 → GND | 증가 |
| OFF | 입력과 인덕터 → 다이오드 → 출력 | 감소 |

- ON 동안 출력 다이오드는 차단된다.
- OFF 동안 인덕터 전류를 유지하려고 SW 노드 전압이 올라간다.
- [[30. Notes/Power/CCM|CCM]]의 이상적인 정상상태에서 출력 전압은 $V_o=V_{in}/(1-D)$다.
- $D$는 [[30. Notes/Power/Duty-Cycle|Duty Cycle]]이다.

## 전력과 실제 출력

- 인덕터가 에너지를 새로 만드는 것은 아니다.
- 손실을 무시할 수 없다면 출력 전력은 입력 전력보다 작다.
- 전압을 높일수록 같은 출력 전력에 필요한 입력 전류가 커질 수 있다.
- 듀티를 1에 가깝게 한다고 실제 출력 전압이 무한히 커지지는 않는다.


# 4. 예시

Vin=5 V, D=0.5인 이상적 CCM이면 Vout=10 V다.
출력 10 W와 효율 90%라면 입력 전류는 약 10/(0.9×5)=2.22 A다.


<!-- visual-example:start -->
## 예제를 읽는 순서

Vin=5 V, Vo=10 V, D=0.5, L=10 µH, 주기 2 µs인 이상적 예다. ON 1 µs에 0.5 A 증가하고 OFF 1 µs에 0.5 A 감소한다. 출력 전류와 인덕터 평균 전류는 같은 값이 아니다.
<!-- visual-example:end -->

## 복습

- ON과 OFF에서 출력에 에너지를 공급하는 경로는 각각 무엇인가?
- 전압을 높이면서 입력 전류가 커질 수 있는 이유는 무엇인가?


<!-- visual-worked:start -->
## 전류 변화량을 파형과 연결

![[_Attachment/notes-diagrams/boost-worked.svg|550]]

세로축은 주기 시작 전류 대비 변화량이며 실제 0 A가 아니다. 이 이상적 CCM 예에서는 1 µs 동안 0.5 A 증가하고 다음 1 µs 동안 같은 양이 감소한다.
<!-- visual-worked:end -->

# 5. 헷갈리는 점

입력에서 출력으로 다이오드 경로가 남으므로 스위치 OFF만으로 출력 절연이 보장되지 않는다.

- 스위치 ON 때 인덕터 전류가 증가해도 그 순간 부하를 주로 공급하는 것은 출력 커패시터다.
- [[30. Notes/Power/DCM|DCM]]에서는 CCM 변환비를 그대로 적용하지 않는다.
- 시동·부하 변화와 정상상태 수식을 구분한다.

# 6. 관련 노트

- [[30. Notes/Power/Buck|Buck]]은 입력보다 낮은 출력을 만든다.
- [[30. Notes/Power/Buck-Boost|Buck-Boost]]는 출력 극성을 먼저 확인해야 한다.
- [[30. Notes/Power/DrMOS|DrMOS]]

# 7. 참고자료

- [TI Power topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
