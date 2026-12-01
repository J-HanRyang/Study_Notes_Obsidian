---
type: term
domain: Memory
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

DRAM은 접근 트랜지스터와 저장 capacitance의 전하로 비트를 표현하는 휘발성 메모리다.

- DRAM은 커패시터에 저장된 전하로 비트 상태를 표현하는 휘발성 메모리다.
- 대표적인 Cell은 접근 트랜지스터와 커패시터를 사용한다.
- 전하가 시간이 지나며 줄어들기 때문에 Refresh가 필요하다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/dram.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: BL에서 Sense amplifier로 향한 화살표: 읽기 감지 신호 전달. Cell 전류의 전체 방향이나 Write 동작의 방향을 뜻하지 않는다.
<!-- diagram-reading:end -->

1T1C Cell에서 WL이 접근 트랜지스터를 켜면 BL과 저장 노드가 연결된다.
작은 저장 전하 변화는 Sense amplifier가 증폭하고 읽은 뒤 복원한다.


# 3. 동작과 사용

## SRAM과 구분

- DRAM은 높은 저장 밀도를 얻기 좋지만 Refresh와 복잡한 접근 순서가 필요하다.
- [[30. Notes/Memory/SRAM|SRAM]]은 일반적으로 Refresh 없이 전원이 있는 동안 상태를 유지한다.
- 두 메모리 모두 전원을 잃으면 일반적으로 데이터도 사라진다.

## 읽기 흐름

- Controller는 필요한 Row를 열기 위해 ACTIVATE를 보낸다.
- 열린 Row에서 Column을 지정해 READ 또는 WRITE를 수행한다.
- 다음 Row 접근을 준비할 때 PRECHARGE가 필요할 수 있다.
- 실제 명령 순서와 허용되는 연속 동작은 사용하는 DRAM 규격을 따른다.

## Timing과 Refresh

- `tRCD`는 ACTIVATE 뒤 READ/WRITE까지 필요한 간격이다.
- `tRP`는 PRECHARGE 뒤 다음 ACTIVATE까지 필요한 간격이다.
- Refresh는 Cell의 전하 손실을 보완한다.
- Refresh 중 일반 접근을 어떻게 제한하는지는 장치와 Controller 규격으로 확인한다.
- Self-Refresh는 장치가 저전력 상태에서 데이터 유지를 맡는 동작으로 공부했다.

## DV에서 확인할 것

- Controller가 너무 빠른 명령을 내보내지 않는지 확인한다.
- 필요한 명령을 지나치게 지연하지 않는지도 확인한다.
- ACTIVATE, READ/WRITE, PRECHARGE의 순서와 타이밍을 검사한다.
- Refresh 요구가 일반 접근과 겹칠 때의 중재를 검사한다.
- 정확한 시간값과 예외는 대상 DRAM 규격 및 Controller 명세에서 가져온다.




<!-- visual-operation:start -->
## 활성화한 Row에서 읽고 다시 닫기

![[_Attachment/notes-diagrams/memory-dram-operation.svg|550]]

셀의 작은 전하를 Sense Amplifier가 감지하고 복원한다. Row를 여는 단계와 열린 Row에서 Column 데이터를 전달하는 단계는 별개이므로 주소만 넣자마자 항상 같은 지연으로 데이터가 나오는 단순 RAM과 다르다.

읽기가 셀 전하에 영향을 주고 누설도 있으므로 복원과 Refresh가 필요하다. 그림은 기본적인 명령 의존 순서이며 구체적인 tRCD·tRP·tRAS 값은 DRAM 세대와 속도 등급에 따라 달라진다.
<!-- visual-operation:end -->

# 4. 예시

닫힌 Row의 데이터를 읽을 때 ACTIVATE 뒤 t_RCD를 만족하고 READ한다.
다른 Row로 넘어가기 위해 PRECHARGE가 필요한 경우 t_RP도 지켜야 한다.


<!-- visual-example:start -->
## 예제를 읽는 순서

이미 열린 Row의 다른 Column을 읽는 경우와 다른 Row를 읽으려고 PRECHARGE 후 ACTIVATE하는 경우를 비교한다. 같은 READ 요청이라도 현재 Bank 상태에 따라 앞에 필요한 절차가 달라진다.
<!-- visual-example:end -->

## 복습 질문

- DRAM에 Refresh가 필요한 이유는 무엇인가?
- Row를 연 뒤 READ까지 기다려야 하는 이유는 무엇인가?
- Refresh가 밀릴 때 Controller는 어떤 상태를 관찰해야 하는가?


# 5. 헷갈리는 점

Refresh와 Read 뒤 복원은 관련되지만 같은 명령을 뜻하지 않는다.
정확한 타이밍 값은 DRAM 세대·Speed bin·온도 조건에 따라 정한다.

# 6. 관련 노트

- [[30. Notes/Memory/SRAM|SRAM]]

# 7. 참고자료

- [Micron Memory FAQ](https://www.micron.com/sales-support/sales/faqs)
