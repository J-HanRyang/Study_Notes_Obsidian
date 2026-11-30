---
type: term
domain: Digital
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Gray Code는 연속한 코드 사이에서 한 비트만 바뀌도록 값을 표현하는 인코딩이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/gray.svg|1100]]

한 칸씩 증가하는 Binary 포인터와 대응 Gray 포인터의 변화 비트를 비교한다.
송신 측에서 Gray 값을 Register에 저장한 뒤 수신 측으로 동기화한다.

# 3. 동작과 사용

## 변환

- Binary-reflected Gray Code는 인접한 수 사이에서 한 비트만 바뀌도록 인코딩한다.
- 변환식은 `gray = binary ^ (binary >> 1)`이다.
- 이진수 `0111 → 1000`은 네 비트가 바뀌지만 Gray 표현은 `0100 → 1100`으로 한 비트만 바뀐다.

## FIFO 포인터

- 송신 도메인에서 한 칸씩 움직이는 포인터의 Gray 값을 레지스터에 저장한 뒤 비트별 동기화기를 거쳐 전달한다.
- 연속 전이가 수신 입력에서 겹치지 않도록 경로 지연과 비트 사이 도착 편차를 제약한다.
- 느린 수신 클록은 중간 포인터 값을 건너뛸 수 있으므로 이벤트 개수 복원에 이 값만 사용하면 안 된다.

# 4. 예시

| Binary | Gray |
|---|---|
| 0110 | 0101 |
| 0111 | 0100 |
| 1000 | 1100 |
| 1001 | 1101 |

# 5. 헷갈리는 점

소스가 여러 칸을 한 번에 점프하면 한 비트 전이 가정이 성립하지 않을 수 있다.
비트별 배선 지연과 Skew 제약도 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC/CDC|CDC]]
- [[30. Notes/Digital/CDC/Metastability|Metastability]]
- [[30. Notes/Digital/CDC/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/CDC/Handshake CDC|Handshake CDC]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
