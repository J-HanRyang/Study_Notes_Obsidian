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

![[_Attachment/notes-diagrams/follower.svg|1100]]

Drain을 VDD에 연결하고 Source에 바이어스 전류원을 둔다.
출력 Source가 올라가면 V_GS가 줄어 전류 증가를 억제하는 국소 피드백이 생긴다.

# 3. 동작과 사용

## 입력 전압을 따라가는 출력

- 게이트로 입력하고 소스에서 출력을 얻는 공통 드레인 증폭기다.
- 소스 전압이 오르면 게이트와 소스 사이의 전압이 줄어 전류 증가를 억제한다.
- 전압 이득은 보통 1보다 작고 출력 저항은 낮아 전압 버퍼로 쓴다.

# 4. 예시

Body effect와 r_o를 무시하면 A_v≈g_m R_L/(1+g_m R_L)이다.
g_m R_L=9이면 소신호 이득은 약 0.9다.
출력 DC 전압은 보통 입력보다 V_GS만큼 낮지만 이 전압차는 고정 상수가 아니다.

# 5. 헷갈리는 점

전압 이득이 1보다 작아도 입력을 덜 부하시키고 출력을 더 낮은 임피던스로 구동할 수 있다.
입력·출력 범위는 바이어스와 공급 전압으로 제한된다.

# 6. 관련 노트

- [[30. Notes/Circuit/Analog/MOSFET Small-Signal Model|MOSFET Small-Signal Model]]
- [[30. Notes/Circuit/Analog/OP AMP|OP AMP]]
- [[30. Notes/Circuit/Analog/Comparator|Comparator]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
