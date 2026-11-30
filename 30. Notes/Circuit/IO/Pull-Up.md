---
type: term
domain: Circuit
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

Pull-Up은 신호선이 능동 구동되지 않을 때 전원 쪽의 기본 전압을 만들어 주는 경로다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/open-drain.svg|1100]]

R_P가 신호선과 VDD 사이에 있고 LOW 구동 소자와 버스 capacitance가 부하가 된다.
이 그림의 저항 풀업은 전류 제한과 RC 상승 시간을 동시에 결정한다.

# 3. 동작과 사용

- 저항 풀업은 LOW 때의 전류와 HIGH로 상승하는 속도 사이에서 값을 정한다.

# 4. 예시

VDD=3.3 V, R_P=4.7 kΩ, V_OL≈0 V이면 LOW 구동 전류는 약 0.70 mA다.
같은 4.7 kΩ 풀업이 두 개면 합성 저항은 2.35 kΩ이 되어 전류는 약 두 배가 된다.

- I2C의 SDA와 SCL에는 각각 풀업 경로가 있다.
- 보드마다 저항이 있으면 병렬 합성값을 본다.

# 5. 헷갈리는 점

내부 약한 Pull-up만으로 빠른 버스의 상승 시간 조건을 만족한다고 가정하지 않는다.
저항 최솟값은 Sink 능력, 최댓값은 상승 시간·누설 조건의 영향을 받는다.

- 작을수록 무조건 좋은 저항이 아니다.
- Sink 전류 한계와 버스 정전용량을 함께 확인한다.

# 6. 관련 노트

- [[30. Notes/Protocol/Serial/I2C#풀업과 데이터 검사|I2C 풀업 계산]]
- [[30. Notes/Circuit/IO/Open-Drain|Open-Drain]]
- [[30. Notes/Circuit/IO/Push-Pull|Push-Pull]]

# 7. 참고자료

- [ADI Electronics textbook](https://wiki.analog.com/university/courses/electronics/text/electronics-toc)
