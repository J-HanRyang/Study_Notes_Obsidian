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

![[_Attachment/notes-diagrams/handshake.svg|1100]]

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

# 4. 예시

송신자가 DATA=0x5A를 고정하고 REQ를 올린다.
수신자가 동기화된 REQ를 보고 DATA를 캡처한 뒤 ACK를 올리면 송신자가 전송 완료를 알 수 있다.

# 5. 헷갈리는 점

REQ만 동기화했다고 DATA의 정착 시간과 일관성이 자동 보장되지는 않는다.
Busy 중 새 요청을 덮어쓰지 않도록 Backpressure나 Pending 정책이 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC/CDC|CDC]]
- [[30. Notes/Digital/CDC/Metastability|Metastability]]
- [[30. Notes/Digital/CDC/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/CDC/Gray Code|Gray Code]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
