---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Source Follower는 Gate 입력의 변화를 Source 출력으로 전달하는 Common-Drain 증폭기다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/follower.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: I_BIAS 내부 화살표: Source에서 아래로 흐르는 바이어스 전류.
<!-- diagram-reading:end -->

Drain을 VDD에 연결하고 Source에 바이어스 전류원을 둔다.
출력 Source가 올라가면 V_GS가 줄어 전류 증가를 억제하는 국소 피드백이 생긴다.


# 3. 동작과 사용

## 입력 전압을 따라가는 출력

- 게이트로 입력하고 소스에서 출력을 얻는 공통 드레인 증폭기다.
- 소스 전압이 오르면 게이트와 소스 사이의 전압이 줄어 전류 증가를 억제한다.
- 전압 이득은 보통 1보다 작고 출력 저항은 낮아 전압 버퍼로 쓴다.




<!-- visual-operation:start -->
## Source가 오르면 VGS는 작아진다

![[_Attachment/notes-diagrams/circuit-source-follower-operation.svg|550]]

Drain은 전원 쪽에 두고 Source에서 출력을 읽는다. Gate가 올라간 직후에는 VGS가 커져 더 큰 전류가 흐르지만, Source가 따라 올라가면서 VGS 증가를 일부 상쇄한다.

이 국부 음의 피드백 때문에 전압 이득은 보통 1보다 작다. 출력이 입력을 따른다고 해서 두 전압이 같거나, 입력보다 높은 전압까지 자유롭게 올라갈 수 있다는 뜻은 아니다.
<!-- visual-operation:end -->

# 4. 예시

Body effect와 r_o를 무시하면 A_v≈g_m R_L/(1+g_m R_L)이다.
g_m R_L=9이면 소신호 이득은 약 0.9다.
출력 DC 전압은 보통 입력보다 V_GS만큼 낮지만 이 전압차는 고정 상수가 아니다.



<!-- visual-example:start -->
## 예제를 읽는 순서

같은 바이어스에서 Gate가 10 mV 올라가고 Source가 8 mV 올라갔다면 VGS의 변화는 2 mV다. 전압 이득은 0.8이며 DC의 VGS 전압 강하와 이 작은 변화의 비율은 별개다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

전압 이득이 1보다 작아도 입력을 덜 부하시키고 출력을 더 낮은 임피던스로 구동할 수 있다.
입력·출력 범위는 바이어스와 공급 전압으로 제한된다.

# 6. 관련 노트

- [[30. Notes/Circuit/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]
- [[30. Notes/Circuit/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Comparator|Comparator]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
