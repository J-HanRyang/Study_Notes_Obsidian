---
type: term
domain: SystemVerilog
tags:
  - term
cssclasses:
  - notes-study-note
---

# 1. 뜻

SystemVerilog Package는 공유 타입·상수·함수·클래스 선언을 이름 공간으로 묶는 언어 구조다.

# 2. 구조와 그림

![[_Attachment/notes-diagrams/package.svg|550]]

<!-- diagram-reading:start -->
그림 읽기: 화살표: 공통 타입 선언을 Main/Sub가 참조하는 관계. 실행 순서나 데이터 Transaction이 흐르는 경로가 아니다.
<!-- diagram-reading:end -->

Common package의 타입을 Main/Sub package가 함께 참조한다.
Package 정의를 먼저 컴파일하고 사용자 package·module을 뒤에 컴파일한다.


# 3. 동작과 사용

## 하는 일

- SystemVerilog Package는 여러 파일이 공유하는 타입, 상수, 함수와 클래스의 선언을 한 이름 아래 모은다.
- 패키지 안의 선언은 `common_pkg::cfg_t`처럼 소속을 붙여 쓰거나 `import`로 현재 스코프에서 쓸 수 있다.

## import와 include

- `import common_pkg::cfg_t;`는 이미 선언된 `cfg_t` 이름을 현재 스코프에 가져온다.
- `import common_pkg::*;`는 그 패키지의 이름을 필요할 때 찾을 후보로 추가한다.
- 두 패키지에 같은 이름이 있으면 `main_pkg::ID`처럼 소속을 지정해 충돌을 피한다.
- `include`는 전처리기가 해당 위치에 파일의 텍스트를 삽입하는 지시문이다.
- 패키지 안에서 클래스 파일을 `include`하면 삽입된 클래스는 그 패키지에 소속된다.
- 같은 클래스 파일을 두 패키지에 각각 `include`하면 `a_pkg::agent`와 `b_pkg::agent`라는 별개의 타입이 생긴다.
- `.sv`와 `.svh`의 구분은 관리 관례이며 파일에 들어 있는 선언과 컴파일 방식에 따라 적절한 위치가 달라진다.
- 독립된 `module`, `interface`, `package` 선언은 패키지 본문 밖에 둔다.

## main과 sub가 공통 타입을 쓸 때

<!-- visual-operation:start -->
**동작 그림**

![[_Attachment/notes-diagrams/systemverilog-systemverilog-package-operation.svg|550]]

그림의 화살표는 Runtime 데이터 전송이 아니라 컴파일 의존 순서다. 공통 타입을 먼저 선언하고 그 타입을 사용하는 패키지와 모듈을 뒤에 둔다. 순환 의존성이 생기면 공유 선언이나 Test의 책임을 분리해야 한다.

import는 선언된 이름을 현재 범위에서 찾게 하고 include는 소스 텍스트를 삽입한다. 같은 클래스 소스를 두 패키지에 각각 넣으면 이름이 같아도 소속이 다른 두 타입이 생긴다.
<!-- visual-operation:end -->



- `main_pkg`와 `sub_pkg`가 같은 `common_pkg::cfg_t`를 참조하면 TB가 동일한 타입을 양쪽에 전달할 수 있다.
- 예제의 TB는 패키지 소속을 직접 적어서 타입과 함수의 출처를 드러낸다.

```systemverilog
// common_pkg.sv
package common_pkg;
  typedef struct packed {
    logic [7:0] address;
  } cfg_t;
endpackage

// main_pkg.sv
package main_pkg;
  import common_pkg::cfg_t;

  function automatic cfg_t default_cfg();
    cfg_t cfg;
    cfg.address = 8'h10;
    return cfg;
  endfunction
endpackage

// sub_pkg.sv
package sub_pkg;
  import common_pkg::cfg_t;

  function automatic bit accepts(cfg_t cfg);
    return cfg.address == 8'h10;
  endfunction
endpackage

// tb.sv
module tb;
  common_pkg::cfg_t cfg;
  initial begin
    cfg = main_pkg::default_cfg();
    assert (sub_pkg::accepts(cfg));
  end
endmodule
```

- 파일 목록의 기본 순서는 `common_pkg.sv → main_pkg.sv·sub_pkg.sv → tb.sv`다.
- `main_pkg`가 `cfg_t`를 import한 사실만으로 TB의 `import main_pkg::*;`에 그 이름이 자동으로 전달되지는 않는다.
- 중간 패키지가 공통 이름을 공개해야 할 때는 명시적으로 import한 이름에 `export common_pkg::cfg_t;`를 적용할 수 있다.
- main과 sub가 서로를 import해야 하는 구조가 생기면 공유 선언이 어느 패키지로 빠져야 의존성이 한 방향이 되는지 먼저 확인한다.

## 클래스 파일과 전처리 조건 관리

- 예를 들어 `dv_pkg.sv`를 파일 목록에서 컴파일하고 내부의 `driver.svh`는 그 패키지 안에서 한 번만 포함한다.
- `include`를 찾는 경로는 파일 검색에 쓰이며 패키지 선언의 컴파일 순서와 별개다.
- Include Guard는 같은 전처리 문맥에서 파일 텍스트가 반복 삽입되는 것을 막는 용도다.
- Guard 이름은 파일별로 고유하게 정하고 같은 패키지가 파일 목록에 중복 등록됐는지도 별도로 확인한다.
- `ifdef`가 `include`나 `import` 대상을 바꾸면 빌드 옵션과 최종 선택된 파일을 함께 기록한다.
- 타입을 찾지 못하면 파일 목록, 패키지 선언 순서, 해당 스코프의 `import` 순으로 확인한다.
- 이름이 충돌하면 선언 위치와 포함 경로를 확인하고 사용할 패키지 소속을 명시한다.

## 4.1. TB와 Sequence의 순환 의존성 풀기

- 공통 타입은 types_pkg에 두고 설정 클래스는 필요한 타입을 가져오는 cfg_pkg에 둔다.
- tb_pkg가 환경과 virtual sequencer를 정의하면 tb_seq_pkg가 그 타입을 가져와 시나리오를 작성할 수 있다.
- tb_pkg 안의 test가 다시 tb_seq_pkg의 sequence를 생성하면 서로 상대 패키지를 먼저 컴파일해야 하는 순환이 생긴다.
- test를 별도 test_pkg로 옮긴 예의 컴파일 순서는 `types_pkg → cfg_pkg → tb_pkg → tb_seq_pkg → test_pkg`다.

## 4.2. 타입 이름과 입력 데이터

```systemverilog
module decoder(input def::ins iw, output logic selected);
  assign selected = iw.a;
endmodule
```

- def::ins는 구조체 타입이고 iw는 모듈 인스턴스가 실제로 받는 값이다.
- 타입을 import하면 선언에서 ins라는 짧은 이름을 쓸 수 있으며 필드는 iw.a로 읽는다.


# 4. 예시

common_pkg::cfg_t를 양쪽이 참조하면 같은 타입이다.
같은 class 소스를 서로 다른 두 package에 include하면 소속이 다른 별도 타입이 된다.



<!-- visual-example:start -->
## 예제를 읽는 순서

main_pkg와 sub_pkg가 모두 common_pkg::cfg_t를 쓰면 TB도 같은 타입의 값을 양쪽으로 전달할 수 있다. 각각 따로 선언한 구조나 클래스가 우연히 필드 이름이 같다는 것과 동일한 타입이라는 것은 다르다.
<!-- visual-example:end -->

# 5. 헷갈리는 점

import는 이름 조회 범위를 지정하고 include는 소스 텍스트를 삽입한다.
순환 의존성을 import 순서 조정만으로 해결하려 하지 않는다.

# 6. 관련 노트

- [[30. Notes/SystemVerilog/UVM 기초 1장 - 객체지향 문법|객체·타입과 Handle]]
- [[30. Notes/UVM/UVM 기초 10장 - Config DB와 Virtual Interface|Config DB와 Virtual Interface]]

# 7. 참고자료

- [[30. Notes/SystemVerilog/UVM 기초 1장 - 객체지향 문법|객체와 타입 학습]]
- 문법 세부 기준: 사용하는 IEEE 1800 SystemVerilog LRM의 Package 및 name resolution 절.
