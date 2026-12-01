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

![[_Attachment/notes-diagrams/gray.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 각 열은 한 번 증가한 포인터 값이며 오른쪽 열이 다음 값이다. 수신 Clock은 중간 값을 건너뛸 수 있으므로 이벤트 Counter와 다르다.
<!-- diagram-reading:end -->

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




<!-- visual-operation:start -->
## 연속 값의 변화 비트를 줄인다

![[_Attachment/notes-diagrams/digital-gray-code-operation.svg|550]]

Gray 변환은 G=B XOR (B>>1)이다. 연속된 카운터 상태 사이에서 한 비트만 달라져 수신측이 여러 전이 비트를 서로 다른 주기에 보는 위험을 줄인다.

Gray라는 이름만으로 CDC가 완성되지는 않는다. 동기화 FF, 전이 비트들 사이의 배선 지연 제한, 리셋과 비교 로직이 함께 필요하며 여러 카운트가 건너뛰는 일반 데이터 전송에 그대로 적용할 수는 없다.
<!-- visual-operation:end -->

# 4. 예시

| Binary | Gray |
|---|---|
| 0110 | 0101 |
| 0111 | 0100 |
| 1000 | 1100 |
| 1001 | 1101 |



<!-- visual-example:start -->
## 예제를 읽는 순서

Binary 011 XOR 001 = Gray 010, Binary 100 XOR 010 = Gray 110이다. 두 Gray 값을 XOR하면 100이므로 변화 비트가 한 개임을 확인할 수 있다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

소스가 여러 칸을 한 번에 점프하면 한 비트 전이 가정이 성립하지 않을 수 있다.
비트별 배선 지연과 Skew 제약도 필요하다.

# 6. 관련 노트

- [[30. Notes/Digital/CDC|CDC]]
- [[30. Notes/Digital/Metastability|Metastability]]
- [[30. Notes/Digital/Pulse CDC|Pulse CDC]]
- [[30. Notes/Digital/Handshake CDC|Handshake CDC]]

# 7. 참고자료

- [TI Metastability](https://www.ti.com/lit/an/scza004a/scza004a.pdf)
