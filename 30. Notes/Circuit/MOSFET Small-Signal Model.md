---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

MOSFET Small-Signal Model은 DC 동작점 주변의 작은 전압·전류 변화를 선형 소자로 근사하는 모델이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/small-signal.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 종속 전류원 내부 화살표: g_m·v_gs 전류의 양의 기준 방향. v_gs가 음수이면 이 전류 성분은 기준 화살표와 반대가 된다.
<!-- diagram-reading:end -->

그림은 Body effect와 기생 capacitance를 생략한 저주파 포화 모델이다.
Drain-Source 사이에 g_m·v_gs 종속 전류원과 r_o를 병렬로 두고 Gate DC 입력 전류는 0으로 근사한다.


# 3. 동작과 사용

## 바이어스점 주변의 변화

- 소신호 모델은 정해진 바이어스점에서 작은 전압 변화가 만드는 전류 변화를 근사한다.
- 트랜스컨덕턴스 $g_m$은 $V_{DS}$를 고정했을 때 $V_{GS}$에 대한 드레인 전류의 기울기다.
- 장채널 NMOS에서 $V_{GS}>V_{TH}$이고 $V_{DS}≥V_{GS}-V_{TH}$이면 포화 영역이다.
- 포화 영역에서도 채널 길이 변조로 유효 채널이 짧아져 $V_{DS}$가 커질 때 전류가 조금 증가한다.
- 이 기울기의 역수가 소신호 출력 저항 $r_o$다.




<!-- visual-operation:start -->
## DC 동작점에서 작은 변화만 분리

![[_Attachment/notes-diagrams/circuit-mosfet-small-signal-model-operation.svg|550]]

대문자 ID와 VGS는 DC 동작점, 소문자 id와 vgs는 그 주변의 작은 변화를 나타낸다. 소신호 모델은 DC 전원을 모두 없애 실제 회로를 새로 만드는 과정이 아니라, 변화량끼리의 관계를 구하는 방법이다.

gm 항은 Gate 전압 변화의 영향이고 ro 항은 Drain 전압 변화의 영향이다. 입력이 커서 포화에서 차단이나 Triode로 넘어가면 같은 기울기를 계속 사용할 수 없다.
<!-- visual-operation:end -->

# 4. 예시

g_m=2 mS, v_gs=5 mV이면 v_ds 변화의 영향을 제외한 i_d 변화는 10 µA다.
r_o=100 kΩ이면 v_ds=0.1 V 변화가 추가로 약 1 µA를 만든다.



<!-- visual-example:start -->
## 예제를 읽는 순서

gm·vgs=10 µA이고 vds/ro=1 µA이며 두 변화가 같은 부호라면 id≈11 µA다. 원래 ID가 100 µA였다면 새 전류는 약 111 µA이지 11 µA가 아니다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

소신호 전압 v_gs와 DC 바이어스 V_GS를 구분한다.
큰 신호 스위칭이나 동작 영역이 바뀌는 조건에 같은 선형 모델을 적용하지 않는다.

# 6. 관련 노트

- [[30. Notes/Circuit/MOSFET|MOSFET]]
- [[30. Notes/Circuit/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Comparator|Comparator]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
