---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Handshake CDC는 송신 요청과 수신 확인을 동기화해 한 건의 데이터 전달 완료를 서로 확인하는 방식이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/handshake.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: REQ↑·ACK↑는 각 신호가 LOW에서 HIGH로 바뀌는 사건이다. REQ↓·ACK↓는 HIGH에서 LOW로 바뀌는 사건이다.
<!-- diagram-reading:end -->

4-phase 예에서 REQ 상승, ACK 상승, REQ 하강, ACK 하강을 순서대로 처리한다.
제어만 각각 동기화하고 데이터는 캡처가 끝날 때까지 안정되게 유지한다.


# 3. 동작과 사용

## 한 건의 전송

- 송신 측은 데이터를 안정시킨 뒤 REQ를 올리고 수신 측은 동기화된 REQ를 보고 데이터를 캡처한 뒤 ACK를 올린다.
- 송신 측은 동기화된 ACK를 확인해 REQ를 내리고 수신 측은 REQ 해제를 확인해 ACK를 내린다.
- 송신 측이 ACK 해제까지 확인하면 다음 4-phase 전송을 시작할 수 있다.
- 각 제어 신호는 수신하는 쪽 클록으로 동기화하며 데이터는 수신 캡처와 유지 시간 조건을 만족해야 한다.

## Busy와 처리량

- 전송 도중 도착한 다음 이벤트 하나는 pending 비트로 기억할 수 있다.
- Pending이 이미 1일 때 추가 이벤트까지 세려면 카운터나 큐가 필요하다.
- 100 ns마다 도착하고 한 건에 120 ns가 걸리면 초당 입력 1,000만 건이 처리량 약 833만 건을 넘는다.
- 이 속도가 지속되면 유한한 버퍼도 가득 차므로 송신을 늦추거나 처리량을 높여야 한다.




<!-- visual-operation:start -->
## 요청을 유지하고 응답을 기다린다

![[_Attachment/notes-diagrams/digital-handshake-cdc-operation.svg|550]]

그림은 4-phase 레벨 Handshake의 개념 순서다. 송신측이 데이터를 안정시킨 뒤 req를 올리고 수신측의 ack가 돌아올 때까지 새 데이터로 바꾸지 않는다. req와 ack는 각각 반대 도메인으로 동기화해야 한다.

요청 상승, 응답 상승, 요청 하강, 응답 하강이 한 건의 왕복을 만든다. 그림의 칸은 인과 순서를 나타내며 서로 다른 클록의 동일 주기를 뜻하지 않는다. data 유지 행의 HIGH는 논리 데이터 1이 아니라 보존 구간이다.
<!-- visual-operation:end -->

# 4. 예시

송신자가 DATA=0x5A를 고정하고 REQ를 올린다.
수신자가 동기화된 REQ를 보고 DATA를 캡처한 뒤 ACK를 올리면 송신자가 전송 완료를 알 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

이전 요청의 ack가 아직 돌아오지 않았는데 데이터 버스를 덮어쓰면 수신측이 어느 요청의 데이터인지 보장하기 어렵다. Busy 동안의 새 요청은 대기·큐 저장·거절 중 정해진 정책으로 처리한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

REQ만 동기화했다고 DATA의 정착 시간과 일관성이 자동 보장되지는 않는다.
Busy 중 새 요청을 덮어쓰지 않도록 Backpressure나 Pending 정책이 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC|CDC]]
- [[30. Notes/Digital/Metastability|Metastability]]
- [[30. Notes/Digital/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/Gray Code|Gray Code]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
