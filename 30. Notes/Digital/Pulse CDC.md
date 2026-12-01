---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Pulse CDC는 다른 클록 도메인으로 짧은 이벤트를 손실·중복 없이 전달하기 위한 구조와 조건이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/pulse-cdc.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 점선: 수신 Clock의 상승 Sampling Edge. Pulse가 두 점선 사이에서만 존재하면 샘플링되지 않을 수 있다.
<!-- diagram-reading:end -->

수신 상승 에지 사이에만 존재하는 짧은 Pulse는 관찰되지 않을 수 있다.
Pulse를 늘리거나 Toggle·Handshake로 사건을 저장한 뒤 수신 도메인에서 복원한다.


# 3. 동작과 사용

## 펄스가 사라지는 예

- 100 MHz 수신 클록의 상승 에지는 10 ns 간격이다.
- 4 ns에 올라 7 ns에 내려오는 Fault 펄스는 0 ns와 10 ns 두 에지에서 모두 LOW로 보인다.
- 첫 단계가 HIGH를 한 번도 보지 못하면 2-FF 동기화기의 마지막 출력도 LOW로 유지된다.

## 포착 조건

- Pulse stretching은 펄스를 늘려 목적지 에지가 유효 구간에 들어오도록 한다.
- 최소 펄스 폭은 가장 느린 수신 클록, 위상, setup·hold 여유를 포함해 정한다.
- Event latch는 이벤트를 기록해 수신 확인까지 유지하며 clear와 새 이벤트가 겹칠 때의 우선순위가 필요하다.
- 연속 이벤트 개수가 중요하면 한 비트에 두 이벤트가 합쳐지는 상황을 검증한다.




<!-- visual-operation:start -->
## 수신 Edge 사이에서 펄스가 사라지는 예

![[_Attachment/notes-diagrams/digital-pulse-cdc-operation.svg|550]]

수신 FF는 Clock Edge에서만 입력을 샘플링한다. 두 상승 에지 사이에서만 HIGH였다가 사라진 짧은 펄스는 완전히 놓칠 수 있다. 2-FF를 더해도 첫 FF가 한 번도 포착하지 못한 이벤트를 되살릴 수는 없다.

이벤트를 놓치면 안 되는 경우 펄스 확장, Toggle 전달, Handshake 등으로 표현을 바꾼다. Toggle 방식도 수신측이 확인하기 전에 두 번 바뀌면 원래 값으로 돌아가므로 이벤트 간격 조건이 필요하다.
<!-- visual-operation:end -->

# 4. 예시

수신 에지가 0·10·20 ns이고 입력 Pulse가 4~7 ns이면 샘플은 모두 LOW다.



<!-- visual-example:start -->
## 예제를 읽는 순서

수신 상승 에지가 10 ns와 30 ns인데 펄스가 15~20 ns에만 존재하면 두 에지 모두 LOW를 샘플링한다. 송신 펄스 폭과 상대 위상 조건을 함께 바꾸어 검증한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Toggle도 두 번 토글된 상태가 수신 전에 원상복귀하면 이벤트를 잃을 수 있다.
최소 이벤트 간격과 Reset 초기값의 관계가 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC|CDC]]
- [[30. Notes/Digital/Metastability|Metastability]]
- [[30. Notes/Digital/Handshake CDC|Handshake CDC]]
- [[30. Notes/Digital/Gray Code|Gray Code]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
