---
type: term
domain: Communication
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

I2C Clock Synchronization은 여러 Controller의 Clock 구동을 실제 공유 SCL 파형에 맞추는 과정이다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/stretch.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: Release=1은 능동 HIGH 구동이 아니라 출력 해제 의도다. 모든 장치가 해제해야 실제 SCL이 HIGH가 된다.
<!-- diagram-reading:end -->

LOW 구간은 모든 송신자가 해제해야 끝나고 HIGH 구간은 하나라도 LOW를 시작하면 끝난다.
그림의 해제 의도와 실제 선을 비교하면 동기화의 전기적 근거를 볼 수 있다.


# 3. 동작과 사용

- 누군가 LOW를 유지하면 SCL은 LOW다.
- 모두 해제하면 HIGH가 되고, 누군가 다시 LOW로 끌면 HIGH가 끝난다.




<!-- visual-operation:start -->
## 여러 Controller가 만든 SCL의 합성

![[_Attachment/notes-diagrams/communication-clock-synchronization-operation.svg|550]]

Open-Drain SCL에서 LOW는 어느 장치 하나만 구동해도 유지되지만 HIGH는 모두가 해제해야 형성된다. 여러 Controller가 실제 핀을 관측하면서 전송할 때 LOW 구간은 가장 늦게 해제한 장치의 영향을 받는다.

HIGH가 시작된 뒤에는 먼저 다음 LOW를 구동하는 장치가 HIGH를 끝낸다. Clock 동기화는 Clock 길이를 맞추는 과정이고 SDA 중재는 어느 전송이 계속되는지 결정하는 과정이다.
<!-- visual-operation:end -->

# 4. 예시

LOW 요구가 각각 5 µs·7 µs이면 공유 LOW는 긴 쪽의 영향을 받는다.
HIGH 요구가 각각 4 µs·3 µs이면 짧은 쪽이 다음 LOW를 시작할 수 있다.

- 일반적으로 가장 긴 LOW 시간과 가장 짧은 HIGH 시간이 버스 파형에 반영된다.



<!-- visual-example:start -->
## 예제를 읽는 순서

두 Controller의 LOW 유지 요구가 각각 4 µs와 6 µs라면 함께 시작한 LOW는 이상적으로 6 µs까지 이어진다. 각 출력 파형을 따로 보는 것과 실제 SCL 합성 파형을 보는 것을 구분한다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

Target 처리 대기인 Stretching과 Controller 사이 Clock 정렬은 목적이 다르다.

- Target의 처리 대기를 위한 Stretching과 목적이 다르다.
- 결과 Duty가 50%일 필요는 없다.

# 6. 관련 노트

- [[30. Notes/Protocol/I2C#Clock Stretching과 Clock 동기화|동기화 동작]]
- [[30. Notes/Communication/Clock-Stretching|Clock Stretching]]
- [[30. Notes/Protocol/SMBus|SMBus]]
- [[30. Notes/Communication/Arbitration|Arbitration]]
- [[30. Notes/Communication/Bus-Recovery|Bus-Recovery]]

# 7. 참고자료

- [NXP UM10204 Rev 7.0](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
