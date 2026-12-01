---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

RC Delay는 유한한 저항을 통해 capacitance를 충전·방전할 때 전압 변화가 지연되는 현상이다.

- RC 지연은 저항을 거쳐 커패시터를 충전하거나 방전할 때 전압이 서서히 변하면서 생기는 지연이다.
- 단일 저항과 커패시터의 시간상수는 $\tau = RC$이며 단위는 초다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/rc.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 아래 곡선: 입력 Step 뒤 Vout이 충전되는 시간 변화. τ 점선은 시간 기준이며 전류가 흐르는 경로가 아니다.
<!-- diagram-reading:end -->

위쪽은 직렬 R과 접지된 C의 1차 회로이고 아래쪽은 단위 입력 스텝에 대한 Vout이다.
τ=RC에서 63.2%, 약 0.693τ에서 50%에 도달한다.


# 3. 동작과 사용

## 파형 읽기

- 0 V에서 충전을 시작하면 $t=\tau$에서 최종 전압의 약 63%에 도달한다.
- 0 V를 향해 방전하면 $t=\tau$에서 초기 전압의 약 37%가 남는다.
- 이상적인 입력 스텝을 가정한 1차 RC에서 전압 변화폭의 50%에 도달하는 시간은 $\ln(2)RC \approx 0.69RC$다.
- $\tau$와 50% 도달 시간은 서로 다른 기준으로 재는 값이다.




<!-- visual-operation:start -->
## RC 충전: 문턱에 도달하기까지

![[_Attachment/notes-diagrams/circuit-rc-delay-operation.svg|550]]

저항을 통해 커패시터를 충전하면 전류는 처음에 크고 출력이 입력에 가까워질수록 작아진다. 그래서 출력 전압은 직선이 아니라 점점 완만해지는 지수 곡선으로 변한다.

시간상수 τ는 최종 전압 도달 시간이 아니다. τ에서 63.2%, 3τ에서 약 95%, 5τ에서 약 99.3%에 도달한다. 다음 회로가 어느 전압부터 HIGH로 받아들이는지에 따라 실제 논리 지연이 달라진다.
<!-- visual-operation:end -->

# 4. 예시

R=1 kΩ, C=10 pF이면 τ=10 ns이고 50% 지연은 약 6.93 ns다.

## 계산 예시

- 켜진 NMOS 세 개를 각각 $2\,\mathrm{k\Omega}$으로 근사하면 직렬 등가 저항은 $6\,\mathrm{k\Omega}$이다.
- 부하가 $10\,\mathrm{pF}$이면 $\tau = 6\,\mathrm{k\Omega} \times 10\,\mathrm{pF} = 60\,\mathrm{ns}$이다.
- 같은 근사 조건의 50% 도달 시간은 약 $41.6\,\mathrm{ns}$이다.
- 실제 셀에서는 MOSFET의 전류가 동작점에 따라 달라지므로 등가 저항 계산은 파형의 경향을 보는 데 쓴다.



<!-- visual-example:start -->
## 예제를 읽는 순서

R=10 kΩ, C=10 pF이면 τ=100 ns다. 0 V에서 충전할 때 50% 문턱까지는 −τ·ln(0.5)≈69.3 ns, 90%까지는 약 230 ns다. 같은 RC라도 문턱 기준을 먼저 정해야 시간을 비교할 수 있다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

RC는 지연의 경향을 파악하는 근사다.
MOSFET의 비선형 전류·입력 Slew·다단 배선 효과가 크면 상세 모델이 필요하다.

# 6. 관련 노트

- [[30. Notes/Circuit/CMOS Inverter|CMOS Inverter]]에서 출력 부하가 어떻게 충전되고 방전되는지 확인한다.
- [[30. Notes/Circuit/Propagation Delay|Propagation Delay]]
- [[30. Notes/Digital/Setup and Hold Time|Setup and Hold Time]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
