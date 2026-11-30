---
tags:
  - uvm_object
  - uvm_component
  - hierarchy
  - constructor
  - phase
cssclasses:
  - notes-study-note
  - uvm-study-note
---

#uvm_object #uvm_component #hierarchy #constructor #phase

# **1. 소개**

- UVM의 데이터를 표현하는 객체와 검증 계층을 이루는 component는 생성 방식과 실행 책임이 다르다.
- Class 상속, component parent, factory context를 서로 구분해야 한다.

# **2. 구조와 흐름**

![uvm_object와 uvm_component 구조](../../_Attachment/uvm-book/chapter06.png)

# **3. 핵심 개념**

## **3.1. 이 장의 핵심**

UVM class는 크게 두 부류로 나눠 이해할 수 있다.

```text
uvm_object 계열
→ transaction과 sequence처럼 전달되거나 실행되는 대상

uvm_component 계열
→ testbench hierarchy를 구성하고 simulation 동안 역할을 수행하는 구성 요소
```

간단한 판단 기준은 다음과 같다.

- hierarchy 안에 고정된 위치가 필요한가?
- component의 parent가 필요한가?
- UVM phase scheduler가 method를 호출해야 하는가?
- transaction처럼 필요할 때 만들고 처리하는 대상인가?

### **Component도 상속상 uvm_object의 후손이다**

```text
uvm_object
├─ uvm_transaction → uvm_sequence_item → item/sequence 계열
└─ uvm_report_object → uvm_component → test/env/agent/driver 등
```

- 여기서 object 계열/component 계열이라는 실무 분류는 hierarchy와 phase 책임을 구분하는 표현이다.
- 상속상 완전히 독립된 두 뿌리가 아니다.
- `uvm_component`도 object 기능을 상속하지만 component 전체를 transaction처럼 clone해 hierarchy를 복제하는 용도로 사용하지 않는다.

## **3.2. `uvm_object` 계열**

![핵심 개념 그림 1](../../_Attachment/uvm-book/chapter06-concept1.png)

대표적인 object 계열 class는 다음과 같다.

```text
uvm_object
└─ uvm_transaction
   └─ uvm_sequence_item
      ├─ bus_item 같은 transaction
      └─ uvm_sequence_base
         └─ uvm_sequence
            └─ write_sequence 같은 sequence
```

- 상속 구조는 UVM 버전과 class 종류에 따라 더 세부적일 수 있다.
- 여기서는 sequence item과 sequence가 모두 `uvm_object` 계열이라는 점이 중요하다.

### **`uvm_sequence_item`**

한 번의 요청이나 전송을 표현하는 transaction의 기반 class다.

```systemverilog
class bus_item extends uvm_sequence_item;
  rand bit       write;
  rand bit [7:0] addr;
  rand bit [7:0] data;

  function new(string name = "bus_item");
    super.new(name);
  endfunction
endclass
```

- `bus_item`은 “무슨 동작을 할지”를 담는다.
- Protocol pin timing은 보통 driver가 담당한다.

### **`uvm_sequence`**

Transaction을 만들고 어떤 순서로 보낼지 표현하는 시나리오의 기반 class다.

```systemverilog
class write_sequence extends uvm_sequence #(bus_item);
  task body();
    // bus_item을 만들어 전송하는 시나리오
  endtask
endclass
```

- Sequence는 UVM class이지만 component hierarchy에 들어가지 않는다.
- 생성만으로 `body()`가 실행되는 것도 아니다.
- Sequence를 `start(sequencer)`해야 시나리오가 실행된다.

### **Object 계열 특징**

- component hierarchy에 속하지 않는다.
- component parent를 갖지 않는다.
- UVM phase scheduler가 `build_phase()`나 `run_phase()`를 자동 호출하지 않는다.
- 필요한 시점에 만들고 전달·처리할 수 있다.
- 이름이 있어도 component instance path가 생기지는 않는다.

### **Object create()의 parent 인수와 hierarchy**

```systemverilog
item = fifo_item::type_id::create("item", this);
```

- Object registry의 create()는 선택적으로 component를 받아 factory 검색 context에 사용할 수 있다.
- 이 인수가 object constructor의 parent가 되거나 object를 component hierarchy의 자식으로 등록하는 것은 아니다.
- Object의 new(name)과 component의 new(name,parent)를 구분한다.

## **3.3. `uvm_component` 계열**

![핵심 개념 그림 2](../../_Attachment/uvm-book/chapter06-concept2.png)

- 대표적인 component 계열 class는 다음과 같다.
- 아래 목록은 계열을 보여주기 위한 것으로 중간 상속 class를 생략했다.

```text
uvm_component
├─ uvm_test
├─ uvm_env
├─ uvm_agent
├─ uvm_sequencer
├─ uvm_driver
├─ uvm_monitor
├─ uvm_scoreboard
└─ uvm_subscriber
```

- 이 class들은 모두 component 계열이지만 서로가 모두 부모·자식 class인 것은 아니다.
- 각 class가 `uvm_component`를 바탕으로 서로 다른 역할을 제공한다.

### **Component hierarchy 예**

```text
uvm_test_top
└─ env
   ├─ agent
   │  ├─ sequencer
   │  ├─ driver
   │  └─ monitor
   └─ scoreboard
```

- 이 hierarchy는 component 생성 때 parent 관계를 전달하여 만든다.
- 생성된 driver는 agent 객체 아래에 배치된다.

Component는 보통 환경 구성 중 생성되어 simulation 동안 유지되고 phase에 참여한다.

### **UVM root와 test parent**

- 일반적인 run_test() 경로는 root 아래에 uvm_test_top을 만든다.
- Constructor에 parent=null을 전달하면 UVM component 기반 class가 root 아래의 최상위 component로 관리한다.
- 사용자 환경의 env, agent, driver는 각 생성된 부모 object를 전달한다.
- Root를 HDL top module과 혼동하지 않는다.

## **3.4. 상속 관계와 hierarchy 배치 관계**

![핵심 개념 그림 3](../../_Attachment/uvm-book/chapter06-concept3.png)

이 둘은 서로 다른 관계다.

### **Class 상속 관계**

```systemverilog
class bus_driver extends uvm_driver #(bus_item);
```

`extends`는 class 설계도 사이의 상속을 표현한다.

```text
bus_driver class → uvm_driver class의 기능을 상속
```

### **생성된 component의 부모·자식 관계**

```systemverilog
driver = bus_driver::type_id::create("driver", this);
```

- 이 코드가 agent 안에 있다면 `this`는 현재 agent 객체다.
- 생성된 driver component는 해당 agent의 자식으로 배치된다.

```text
bus_agent object
└─ bus_driver object
```

따라서 “driver가 agent 아래에 있다”는 사실만으로 driver class가 agent class를 상속하는 것은 아니다.

## **3.5. Constructor 인수 차이**

Object constructor는 보통 이름만 받는다.

```systemverilog
function new(string name = "bus_item");
  super.new(name);
endfunction
```

Component constructor는 이름과 parent를 받는다.

```systemverilog
function new(string name, uvm_component parent);
  super.new(name, parent);
endfunction
```

- `name`: 생성할 object 또는 component의 이름
- `parent`: hierarchy에서 component를 포함할 상위 component 객체

- Transaction에는 component hierarchy 위치가 없으므로 parent가 필요 없다.
- Driver, monitor, agent 등은 hierarchy에 놓여야 하므로 parent가 필요하다.

중요한 표현 차이:

```text
parent는 bus_env class 자체가 아니다.
parent는 실제로 생성된 bus_env 객체(this)다.
```

- 일반적인 run_test() 경로에서 test는 parent 인수로 `null`을 전달하고 UVM root 아래에 배치된다.
- 그 아래 component는 상위 component 객체를 parent로 받는다.

### **Constructor를 누가 언제 부르는가**

- Factory는 선택된 type의 constructor를 호출한다.
- Component의 constructor는 parent 관계를 만들고, build_phase()는 UVM scheduler가 나중에 호출해 하위 구조와 설정을 구성한다.
- Constructor, build_phase(), run_phase()를 같은 실행 단계로 생각하지 않는다.

## **3.6. 이름과 instance path**

Component 생성에서 class 이름과 instance 이름을 구분한다.

```systemverilog
bus_driver::type_id::create("driver", this);
```

```text
bus_driver → class type
"driver"   → 생성되는 component instance 이름
this       → parent component 객체
```

Environment의 경로가 `uvm_test_top.env`라면 위 driver의 경로는 다음과 같다.

```text
uvm_test_top.env.agent.driver
```

- 같은 parent 아래에 같은 instance 이름의 component를 중복 생성하면 경로가 충돌한다.
- 두 agent는 다른 이름을 사용해야 한다.

```systemverilog
agent0 = bus_agent::type_id::create("agent0", this);
agent1 = bus_agent::type_id::create("agent1", this);
```

Transaction object는 component hierarchy에 등록되지 않으므로 이름이 같아도 이 component 경로 충돌은 발생하지 않는다.

### **이름을 얻는 API**

- Component의 get_name()은 leaf 이름, get_full_name()은 component hierarchy의 전체 경로, get_type_name()은 class type 이름을 나타낸다.
- Factory/config/debug에 쓰는 경로와 class type 문자열은 서로 다른 기준이다.
- Object의 이름이나 sequence의 실행 context를 component의 구조적 parent-child 관계로 해석하지 않는다.

## **3.7. Phase와 실행 방식**

UVM은 component hierarchy에 있는 component의 phase method를 정해진 순서로 호출한다.

```text
build_phase()   → component 구성과 설정
connect_phase() → 통신 연결
run_phase()     → 시간에 따른 동작
```

- Driver와 monitor의 `run_phase()`는 UVM이 실행한다.
- Sequence는 component가 아니므로 `run_phase()`가 자동 호출되지 않는다.

```text
driver 생성
→ component hierarchy에 등록
→ UVM이 driver.run_phase() 호출

sequence 생성
→ 아직 시나리오는 실행되지 않음
→ sequence.start(sequencer)
→ sequence.body() 실행
```

Sequence의 `body()`는 component phase와 별개의 sequence 실행 method다.

## **3.8. 역할과 계열 한눈에 보기**

| Class 또는 대상 | 계열 | Hierarchy | 핵심 역할 |
|---|---|---:|---|
| `bus_item` | `uvm_object` | 없음 | transaction 한 건의 데이터 |
| `write_sequence` | `uvm_object` | 없음 | transaction 생성과 시나리오 순서 |
| `bus_sequencer` | `uvm_component` | 있음 | sequence 요청을 중재하고 item 전달 |
| `bus_driver` | `uvm_component` | 있음 | transaction을 pin 동작으로 변환 |
| `bus_monitor` | `uvm_component` | 있음 | 실제 pin을 관찰해 transaction 복원 |
| `bus_agent` | `uvm_component` | 있음 | 한 protocol의 구성 요소 묶음 |
| `bus_env` | `uvm_component` | 있음 | agent, scoreboard 등의 검증환경 구성 |
| `bus_test` | `uvm_component` | 있음 | 사용할 환경과 시나리오 선택 |
| `bus_scoreboard` | `uvm_component` | 있음 | expected와 actual 비교 |
| Coverage subscriber | `uvm_component` | 있음 | transaction을 받아 coverage 기록 |

# **4. 핵심 예제**

```systemverilog
// Component의 생성
drv = fifo_driver::type_id::create("drv", this);
// Object의 생성: this는 factory context
item = fifo_item::type_id::create("item", this);
// Sequence 실행
seq = write_sequence::type_id::create("seq");
seq.start(sqr);
```

- 같은 create 호출 모양이어도 registry 계열에 따라 parent의 의미가 다르다.
- Sequence의 실행에는 start가 추가로 필요하다.

![핵심 예제의 동작](../../_Attachment/uvm-book/chapter06-example.png)

# **5. 주의점**

- Component parent는 클래스 이름이 아니라 생성된 부모 객체다.
- Sequence에는 component phase가 자동 호출되지 않는다.
- UVM root와 HDL top module을 구분한다.

# **6. 핵심 정리**

- **실무적인 계열 구분**: Item·sequence는 object 계열, driver·monitor·env는 component 계열이다.  
  Component도 상속상 uvm_object의 후손이다.
- **Object 실행**: Object는 component hierarchy에 등록되지 않는다.  
  Sequence 생성만으로 body()가 실행되지 않으며 start()가 필요하다.
- **Component 계층**: Component는 name과 실제 parent 객체로 계층을 구성한다.  
  같은 부모 아래의 중복 instance 이름은 충돌한다.
- **Constructor**: Object의 new는 보통 name을 받고 component의 new는 name과 parent를 받는다.  
  Constructor와 build_phase는 별도 호출 시점이다.
- **상속과 배치**: extends는 타입 사이의 상속이다.  
  create("drv", this)는 생성된 component의 parent 관계를 정한다.
- **이름과 context**: get_name은 leaf 이름, get_full_name은 전체 경로다.  
  Object create의 parent 인수는 factory context이며 component 자식 등록이 아니다.

# **7. 확인 문제와 해설**

## **문제 1**

Driver가 agent 아래에 있으면 agent를 상속한 것인가?

- **해설:** 아니다.
- 포함 계층과 클래스 상속은 다르다.

## **문제 2**

Object create에 this를 넘기면 component 자식이 되는가?

- **해설:** 아니다.
- Factory 검색 context로 사용된다.

## **문제 3**

Sequence body는 언제 실행되는가?

**해설:** start() 등 sequence 실행 절차가 시작될 때다.

# 8. 관련 노트

- [[30. Notes/UVM/UVM 기초 5장 - UVM 개요와 전체 구조|UVM 기초 5장 - UVM 개요와 전체 구조]]
- [[30. Notes/UVM/UVM 기초 7장 - Factory와 Utility Macro|UVM 기초 7장 - Factory와 Utility Macro]]
