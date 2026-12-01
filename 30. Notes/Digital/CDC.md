---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

CDC는 서로 다른 클록 도메인 사이로 신호나 데이터를 전달하는 Clock Domain Crossing 경로다.

- Clock Domain Crossing은 한 클록에서 생성한 신호를 다른 클록에서 샘플링하는 경로다.
- 비동기 클록은 에지 간 위상이 고정되지 않아 송신 신호가 수신 에지 근처에서 바뀔 수 있다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/cdc.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: FF 사이 화살표: 논리 신호가 수신 도메인으로 전달되는 방향. 아래 공통 배선은 두 FF를 구동하는 수신 Clock이다.
<!-- diagram-reading:end -->

수신 클록으로 동작하는 FF 두 개를 직렬로 연결한 단일 비트 동기화 예다.
긴 상태 신호에 적합하며 모든 CDC를 이 구조로 해결하지는 않는다.


# 3. 동작과 사용

## 신호에 맞는 전달 방식

- [[30. Notes/Digital/Metastability|Metastability]]
- [[30. Notes/Digital/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/Handshake CDC|Handshake CDC]]
- [[30. Notes/Digital/Gray Code|Gray Code]]

- 충분히 오래 유지되는 단일 비트 상태는 수신 도메인의 동기화기를 거쳐 사용한다.
- 짧은 이벤트는 폭과 최소 간격을 보고 Pulse CDC나 수신 확인이 있는 Handshake CDC를 선택한다.
- 한 덩어리로 읽어야 하는 데이터는 각 비트가 같은 전송에 속한다는 조건까지 보장해야 한다.
- 연속 데이터의 순서와 임시 저장이 모두 필요하면 비동기 FIFO를 사용한다.




<!-- visual-operation:start -->
## 신호의 의미에 따라 전달 구조 선택

![[_Attachment/notes-diagrams/digital-cdc-operation.svg|550]]

클록 주파수만 다르다는 사실보다 수신측이 어떤 정보를 놓치면 안 되는지가 중요하다. 레벨 하나, 이벤트 한 번, 여러 비트의 데이터 묶음은 각각 다른 전달 계약을 가진다.

여러 비트를 개별 2-FF로 통과시키면 비트마다 다른 수신 주기에 바뀔 수 있다. 송신측에 없었던 조합이 보일 수 있으므로 데이터 묶음의 유효 시점과 보존 시간을 함께 설계한다.
<!-- visual-operation:end -->

# 4. 예시

100 MHz에서 만든 Enable이 80 MHz 도메인으로 넘어갈 때 충분히 오래 유지되는 단일 비트라면 수신 도메인의 동기화기를 사용할 수 있다.



<!-- visual-example:start -->
## 예제를 읽는 순서

이진 카운터가 0111에서 1000으로 바뀔 때 네 비트가 함께 변한다. 각 비트의 관측 주기가 달라지면 중간 조합이 보일 수 있다. FIFO 포인터에는 Gray 코드와 동기화, 데이터에는 저장 구조를 조합한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

여러 비트를 각각 2-FF에 넣으면 서로 다른 시점의 비트가 합쳐질 수 있다.
데이터 일관성이 필요하면 Handshake나 Async FIFO 등 별도 구조가 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/Metastability|Metastability]]
- [[30. Notes/Digital/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/Handshake CDC|Handshake CDC]]
- [[30. Notes/Digital/Gray Code|Gray Code]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
