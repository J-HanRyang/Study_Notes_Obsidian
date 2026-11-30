# Design Verification / UVM 실습 홈

SystemVerilog와 UVM을 이용한 설계 검증 학습 프로젝트입니다.
각 프로젝트 폴더 안에 DUT, Testbench, 검증 문서와 학습 기록을 함께 보관합니다.

## 시작 문서

- [[30. Notes/UVM/00_UVM_Index|UVM 기초 교재]]: SystemVerilog 문법부터 Callback과 RAL까지의 설명과 예제
- [[20_HW/Design_Verification/01_Sync_FIFO/README|01_Sync_FIFO 프로젝트]]: 첫 실습의 상태와 파일
- [[20_HW/Design_Verification/00_Environment/README|실행 환경 확인]]: 로컬 SystemVerilog·UVM smoke test


## 프로젝트 구성 원칙

```text
프로젝트명/
├─ README.md     # 프로젝트 목표, 구조와 실행 방법
├─ rtl/          # 검증 대상 DUT
├─ tb/           # Testbench 또는 UVM 코드
└─ docs/         # 검증 계획, 디버깅 기록과 회고
```

## 프로젝트

- [[20_HW/Design_Verification/01_Sync_FIFO/README|01 - Sync FIFO 검증]]
- [[20_HW/Design_Verification/02_Async_FIFO/README|02 - Async FIFO 검증]]

## UVM 학습 자료

- [[30. Notes/SystemVerilog/UVM 기초 1장 - 객체지향 문법|1장 - 객체지향 복습]]
- [[30. Notes/SystemVerilog/UVM 기초 2장 - 데이터 구조와 프로세스 통신|2장 - 데이터 구조와 프로세스 통신]]
- [[30. Notes/SystemVerilog/UVM 기초 3장 - Randomization과 Constraint|3장 - Randomization과 Constraint]]
- [[30. Notes/SystemVerilog/UVM 기초 4장 - Interface와 Simulation Timing|4장 - Interface와 Simulation Timing]]
- [[30. Notes/UVM/UVM 기초 5장 - UVM 개요와 전체 구조|5장 - UVM 개요와 전체 구조]]
- [[30. Notes/UVM/UVM 기초 6장 - uvm_object와 uvm_component|6장 - uvm_object와 uvm_component]]

## UVM 실행

RTL 문법과 기본 SystemVerilog Testbench는 Icarus Verilog로 확인합니다.
UVM 실습은 VS Code에서 코드를 편집하고, WSL Ubuntu 터미널에서 Verilator 5.052와 UVM 2020.3.1로 빌드·실행합니다. UVM smoke test 실행을 확인했으며, FIFO 검증 통과 여부는 별도로 확인합니다.

## 사용 방법

1. 프로젝트의 `README.md`에서 검증 목표와 진행 상황을 확인합니다.
2. `rtl/`에 검증 대상 DUT를 보관합니다.
3. `tb/`에 SystemVerilog 또는 UVM 검증 환경을 작성합니다.
4. `docs/`에 검증 계획, 결과와 디버깅 기록을 정리합니다.

> [!note] 시뮬레이터 범위
> Icarus Verilog는 SystemVerilog 기초 문법과 RTL/Testbench 연습에 적합합니다.
> 클래스 기반 UVM은 로컬 Verilator와 UVM 라이브러리로 실행합니다. Icarus 실행과 UVM 실행 결과는 구분합니다.
