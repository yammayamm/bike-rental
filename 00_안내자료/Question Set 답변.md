# Question Set 답변

> 예시 시스템(OOO)은 프로젝트 주제인 **자전거 대여 시스템(Bike Rental)** 으로 가정했다.

---

## 1. Use Case

**Q. Use case model이란?**
시스템이 외부 액터(사용자·외부 시스템)에게 제공하는 기능을 *액터의 목표(goal)* 관점에서 기술한 모델이다. Use case diagram(액터-유스케이스 관계)과 각 use case의 텍스트 명세(사전/사후조건, 주 시나리오, 대안·예외 흐름)로 구성된다. 요구사항을 이해관계자와 소통하기 위한 도구다.

**Q. 액터의 목표가 왜 중요한가?**
Use case는 "시스템이 무엇을 하는가"가 아니라 "액터가 시스템으로 무엇을 달성하려 하는가"를 기준으로 도출된다. 목표가 있어야 use case의 범위와 완료 시점이 정해지고, 사용자에게 가치 있는 기능만 남으며, 우선순위 결정과 테스트 기준(목표 달성 여부)이 명확해진다.

**Q. Use case의 precondition이란? (Useful case?)**
Use case 시작 전에 반드시 참이어야 하는 조건이다(예: "대여: 사용자가 로그인했고 결제수단이 등록되어 있다"). 시스템은 이를 검사하지 않고 *보장된 것으로 가정*하며, 흐름의 시작점을 명확히 하고 중복 검증을 줄여 준다. 반대로 postcondition은 성공 종료 후 보장되는 상태(예: "대여 기록이 생성되고 자전거 상태가 '대여 중'이다")다.

```mermaid
flowchart LR
  P["Precondition<br/>(시작 전 이미 참)<br/>로그인됨, 결제수단 등록됨"] --> M["주 시나리오<br/>QR 스캔 → 조건 확인 → 잠금 해제"] --> Q["Postcondition<br/>(성공 후 보장)<br/>대여 기록 생성, 자전거 '대여 중'"]
```

**Q. "Use case diagram을 functional decomposition에 쓰지 말라"는 의미는?**
Use case를 기능을 잘게 쪼개는 계층(WBS) 도구로 쓰면 "로그인 → 아이디 입력 → 비밀번호 검사"처럼 액터에게 가치 없는 작은 단위가 되고, include/extend 남용으로 다이어그램이 설계 구조처럼 변질된다. Use case는 액터 목표 단위의 외부 관점 요구 모델이지, 내부 모듈/기능 분해(설계)가 아니다.

```mermaid
flowchart LR
  subgraph good["O 액터 목표 단위 (올바름)"]
    U1((이용자)) --> A1([자전거 대여])
    U1 --> A2([자전거 반납])
  end
  subgraph bad["X 기능 분해 (잘못됨)"]
    U2((이용자)) --> B1([로그인])
    B1 --> B2([아이디 입력])
    B1 --> B3([비밀번호 검사])
  end
```
> 오른쪽은 이용자가 "아이디 입력"을 목표로 앱을 켜지 않는다는 점에서 use case가 아니다.

---

## 2. QA Scenario

**Q. 품질 속성을 기술하는 6가지 요소는?**
1. **Source of stimulus** – 자극을 일으키는 주체
2. **Stimulus** – 시스템에 도달하는 사건
3. **Artifact** – 자극을 받는 시스템/부분
4. **Environment** – 자극이 발생하는 상황(정상, 과부하 등)
5. **Response** – 시스템의 반응
6. **Response measure** – 반응을 검증할 측정 기준

```mermaid
flowchart LR
  S["① Source<br/>누가"] -->|"② Stimulus<br/>무엇을 일으키면"| A
  subgraph E["④ Environment: 어떤 상황에서"]
    A["③ Artifact<br/>시스템의 어느 부분이"]
  end
  A -->|"⑤ Response<br/>어떻게 반응하고"| R["⑥ Response measure<br/>얼마나 잘 (측정값)"]
```

**Q. Performance QAS 예시**
- Source: 사용자 1,000명(모바일 앱)
- Stimulus: 출근 시간대에 동시에 자전거 대여 요청
- Artifact: 대여 서비스
- Environment: 정상 운영, 피크 부하
- Response: 요청을 처리하고 잠금 해제 명령 전송
- Response measure: 95% 요청이 2초 이내 응답, 처리량 초당 100건 이상

**Q. QAS와 constraint의 차이**
- **QAS**: 달성 *정도*를 측정하는 품질 목표. 설계 결정 방식은 열려 있고, 여러 대안 중 tactic을 선택해 만족시킨다(트레이드오프 대상).
- **Constraint**: 이미 정해진 설계 결정으로, 협상 불가능하며 선택지를 제거한다(예: "Java 사용", "AWS에 배포", "기존 결제 API 사용"). 측정 대상이 아니라 준수 여부만 따진다.

---

## 3. Architectural Driver & Architecture Design

**Q. Architecture driver란?**
아키텍처 설계 결정에 가장 큰 영향을 주는 요구사항 집합이다. 보통 ① 핵심 기능(significant use case), ② 품질 속성 시나리오(QAS), ③ 제약조건(constraints), ④ 비즈니스 목표/아키텍처 관심사로 이루어진다.

**Q. 자전거 대여 시스템의 driver 예시**
- 기능: 대여/반납, 실시간 자전거 위치 조회, 결제
- QAS: 피크 시 대여 요청 2초 이내 응답(성능), 서버 장애 시 30초 내 복구(가용성), 새 결제수단 추가 시 1인일 이내 변경(수정용이성)
- 제약: 기존 PG사 API 사용, 모바일 앱(iOS/Android) 지원
- 비즈니스 목표: 빠른 출시, 도시 단위 확장

**Q. Driver가 설계에 반영됐음을 어떻게 보장하나?**
- Driver 우선순위화 후 각 driver를 만족시키는 pattern/tactic을 선택하고 근거를 기록(추적성 매트릭스 driver ↔ 설계 결정 ↔ 뷰/요소)
- 여러 뷰에서 반영 위치를 문서화
- 프로토타입·분석·시뮬레이션으로 검증, ATAM 같은 아키텍처 평가 수행

우리 보고서 기준 추적 예시 (Driver → Tactic → View):
```mermaid
flowchart LR
  D1["QA-01<br/>서버 장애 시 대여·반납 유지"] --> T1["N+1 Redundant Spare<br/>Ping/Echo<br/>거래 상태 DB 외부화"] --> V1["Deployment View<br/>처리 서버 4대 + 로드밸런서"]
  D2["QA-04<br/>장비 고장 신속 탐지"] --> T2["Heartbeat<br/>Exception 통보"] --> V2["Structure View<br/>대여소 Gateway 감시"]
  D3["QA-05<br/>피크 시 신속 대여"] --> T3["Caching<br/>(저장 시 갱신)"] --> V3["Deployment View<br/>현황 캐시 서버 2대"]
```

**Q. Kruchten's 4+1 views**
- **Logical view**: 기능 요구를 만족하는 클래스/패키지 구조 (최종 사용자 관점)
- **Process view**: 동시성, 스레드/프로세스, 성능·가용성 (통합 관점)
- **Development view**: 소스 모듈, 레이어, 패키지 구성 (개발자 관점)
- **Physical view**: 하드웨어 노드에의 소프트웨어 배치 (시스템 엔지니어 관점)
- **+1 Scenarios (use case view)**: 위 4개 뷰를 묶고 검증하는 핵심 시나리오

```mermaid
flowchart TB
  L["Logical view<br/>무엇을 하나 (기능)<br/>최종 사용자"]
  D["Development view<br/>코드를 어떻게 나누나<br/>개발자"]
  P["Process view<br/>실행 중 어떻게 동작하나<br/>통합 담당"]
  Ph["Physical view<br/>어느 서버에 올리나<br/>시스템 엔지니어"]
  S(("+1<br/>Scenarios"))
  S --- L
  S --- D
  S --- P
  S --- Ph
```
> 가운데 시나리오(예: "자전거 대여")를 네 뷰에 하나씩 따라가 보며 뷰들이 서로 맞는지 검증한다.

---

## 4. CMU View Types (Views and Beyond)

- **Module views**: 구현 단위(모듈, 클래스, 레이어) 간 정적 구조. 스타일: decomposition, uses, layered, generalization. 유지보수성·수정용이성 분석에 쓰임.
- **Component & Connector (C&C) views**: 실행 시점의 컴포넌트(프로세스, 서비스, DB)와 커넥터(RPC, 큐, 프로토콜). 스타일: client-server, pipe-and-filter, publish-subscribe, SOA. 성능·가용성 분석.
- **Allocation views**: 소프트웨어 요소를 비소프트웨어 환경(하드웨어, 개발조직, 파일 구조)에 매핑. 스타일: deployment, implementation, work assignment.

```mermaid
flowchart LR
  M["Module view<br/>코드가 어떻게 나뉘나? (정적)<br/>예: 패키지, 레이어"]
  C["C&C view<br/>실행 중 누가 누구와 통신하나? (동적)<br/>예: 서버, DB, REST, 큐"]
  Al["Allocation view<br/>어디에 놓이나 / 누가 만드나?<br/>예: 서버 배치, 팀 배정"]
  M -->|"실행되면"| C -->|"배치하면"| Al
```
> 우리 보고서의 Structure View(컴포넌트 + «REST» 인터페이스)는 C&C 성격, Deployment View는 Allocation(deployment) 성격이다.

**Q. 보고서의 Structure view, Behavior view, Deployment view는 각각 무엇인가?**
세 뷰는 같은 시스템을 서로 다른 질문으로 바라본 설계 표현이다. 한 뷰만으로는 설계 전체를 설명할 수 없어서, 관점을 나눠 그린 뒤 QA와 연결해 검증한다.

- **Structure view (구조 뷰)**: *"시스템은 어떤 구성요소로 이루어지고, 그 요소들은 어떤 인터페이스로 연결되나?"* 시스템을 구성하는 컴포넌트(서버, Gateway, DB 등)와 컴포넌트 사이의 인터페이스(«REST» 등)를 정적으로 보여 준다. 우리 보고서에서는 first level까지만 그리며, 위임(delegation) 커넥터는 표시하지 않는다. 예: 대여소 Gateway가 장비연계 서버를 통해 감시되는 구조(QA-04).
- **Behavior view (동작 뷰)**: *"구성요소들이 실제 유스케이스를 수행할 때 어떤 순서로 상호작용하나?"* 구조 뷰의 요소들이 시나리오(유스케이스)에 따라 메시지를 주고받는 흐름을 보여 준다. 여러 C&C 뷰를 유스케이스 기준으로 묶은 것에 가깝다. 우리 보고서에서는 QA와 가장 많이 관련된 UC-01(대여), UC-02(반납), UC-04를 골라 그렸다(Q51 참고).
- **Deployment view (배치 뷰)**: *"소프트웨어 구성요소가 어떤 물리/가상 노드(서버, 장비)에 올라가나?"* Allocation view의 한 형태로, 구성요소를 하드웨어 노드에 대응시킨다. 우리 보고서에서는 처리 서버 4대, 로드밸런서, 현황 캐시 서버 2대 등 노드 배치와 이중화 구성을 보여 준다(QA-01, QA-05와 연결).

| 뷰 | 질문 | 주로 보는 것 | 분류(CMU) | 우리 보고서 예 | 연결 QA |
|---|---|---|---|---|---|
| Structure | 무엇으로 이루어졌나? | 구성요소, 인터페이스 | C&C | 대여소 Gateway, «REST» 인터페이스 | QA-04 |
| Behavior | 어떤 순서로 협력하나? | 유스케이스별 메시지 흐름 | C&C (시나리오 기준) | UC-01 대여, UC-02 반납, UC-04 | QA-01·02·03·04·05 |
| Deployment | 어디에 올라가나? | 구성요소 ↔ 노드 매핑, 노드 수 | Allocation | 처리 서버 4대 + LB, 캐시 서버 2대 | QA-01, QA-05 |

```mermaid
flowchart LR
  ST["Structure view<br/>무엇으로 이루어졌나<br/>(컴포넌트 + 인터페이스)"] -->|"요소의 협력을 시나리오로"| BE["Behavior view<br/>어떤 순서로 협력하나<br/>(UC-01·02·04 흐름)"]
  BE -->|"요소를 노드에 배치"| DE["Deployment view<br/>어디에 올라가나<br/>(서버·LB·캐시 노드)"]
  ST -.->|"같은 요소를 참조"| DE
```
> 세 뷰는 같은 요소를 공유한다. 예를 들어 Structure view의 "처리 서버"는 Behavior view에서 대여 요청을 받는 참여자이고, Deployment view에서는 4대의 노드로 배치된다. 뷰 사이의 요소 이름이 일치해야 설계가 맞는 것이다.

---

## 5. Architectural Patterns

**Q. Architectural pattern이란?**
반복되는 아키텍처 문제에 대해 검증된 해결 구조를 요소·관계·제약으로 기술한 것이다. 시스템 전체(또는 큰 부분)의 구조를 결정한다.

**Q. 예시와 장점**
- **Layered**: 계층 간 의존을 단방향으로 제한 → 관심사 분리, 수정 용이, 계층별 교체/재사용.
- **Client-Server**: 서비스와 소비자 분리 → 서버 자원 공유, 독립 확장.
- **Microservices**: 독립 배포 서비스 → 확장성, 장애 격리, 팀 자율성.
- **Publish-Subscribe / Event-driven**: 느슨한 결합, 확장 용이.

**Q. MVC의 핵심과 레이어 배정**
핵심은 **UI(View)와 도메인 데이터/로직(Model)을 분리**하고 Controller가 입력을 받아 둘을 중재하는 것이다. 같은 모델에 여러 View를 붙이고, 모델 변경은 Observer로 View에 알린다.
레이어 배정 예: Presentation 레이어 = View + Controller, Business(Domain) 레이어 = Model(도메인 로직), Data 레이어 = 영속화/Repository. (웹에서는 Controller가 Presentation, Model은 Service+Domain으로 보기도 한다.)

```mermaid
flowchart LR
  User((사용자)) -->|"① 입력"| C[Controller]
  C -->|"② 상태 변경 요청"| M[Model]
  M -.->|"③ 변경 통지 (Observer)"| V[View]
  V -->|"④ 데이터 조회"| M
  V -->|"⑤ 화면 갱신"| User
```

---

## 6. Tactics

**Q. Tactic이란?**
특정 품질 속성의 응답을 제어하기 위한 설계 결정(기법)이다. 품질 속성 자극에 대한 응답을 개선하는 가장 작은 단위의 아키텍처 선택이다.

**Q. Tactic과 pattern의 차이**
- Pattern은 여러 설계 결정과 구조를 묶은 패키지(구조·책임·상호작용 포함, 여러 품질에 영향·트레이드오프 내재).
- Tactic은 *단일 품질 속성*에 초점을 둔 개별 결정이며 pattern보다 작다. Pattern은 여러 tactic을 포함해 구현한다(예: Layered는 modifiability의 "semantic coherence", "intermediary" tactic 포함).

```mermaid
flowchart TB
  P["Pattern: Layered<br/>(큰 구조 패키지)"] --> T1["Tactic: semantic coherence<br/>(관련 책임끼리 한 레이어)"]
  P --> T2["Tactic: intermediary<br/>(레이어가 중간 다리 역할)"]
  P --> T3["Tactic: restrict dependencies<br/>(아래 방향으로만 의존)"]
```

**Q. Performance tactics 예**
- 요구 제어: 요청 우선순위, 처리 빈도 제한, 큐 크기 제한
- 자원 관리: 동시성 도입, 캐싱, 복제, 자원 증설
- 자원 중재: 스케줄링 정책, 로드밸런싱
- 예: 대여 가능 자전거 목록 캐싱, 읽기 전용 복제 DB

**Q. Availability tactics 예**
- 장애 탐지: ping/echo, heartbeat, exception, 모니터
- 장애 복구: active/passive redundancy, rollback, retry, 재시작
- 장애 예방: 트랜잭션, 프로세스 모니터링, 예측

**Q. 장애 유형(fault/failure types)은?**
Availability QAS의 *stimulus*에 쓰는 분류다. "무엇이 어떻게 잘못됐나"에 따라 탐지 tactic이 달라진다.

| 유형 | 뜻 (쉽게) | 우리 시스템 예 | 탐지·대응 |
|---|---|---|---|
| **Omission (누락)** | 와야 할 응답·메시지가 오지 않음 | 대여소 Gateway의 Heartbeat가 끊김, 결제 대행사가 응답 없이 끊김(결과 불확실) | Heartbeat 3분 무응답 → '통신 장애'(QA-04). 결과 불명 건은 조회 후 재요청(QA-02) |
| **Crash (중단)** | 구성요소가 멈춰 그 뒤로 계속 응답 없음(omission이 이어지는 상태) | 처리 서버 1대가 다운 | 로드밸런서 ping 2초×2회 실패 → 제외, 다른 서버가 거래진행기록으로 이어받음(QA-01) |
| **Timing (시간 오류)** | 응답은 오지만 너무 늦거나(late) 너무 이름(early) | 결제 대행사 응답이 5초 넘게 걸림 | 타임아웃 + Circuit Breaker로 연속 실패 시 30초 요청 중단(QA-02) |
| **Response (응답 오류)** | 응답은 제때 오지만 값이 틀림 | 잠금장치가 '잠김'이라 보고했지만 실제로 안 잠김, 결제 승인 금액 불일치 | 잠금상태조회로 다시 확인, 일일 대사로 결제 기록 비교 |

- 포함 관계: **Crash ⊂ Omission ⊂ Timing ⊂ Response**라고도 한다. 뒤로 갈수록 범위가 넓고 탐지가 어렵다. Crash는 "아예 대답 없음"이라 ping/heartbeat로 쉽게 잡히지만, Response 오류는 대답은 정상처럼 보여서 값 비교(voting, 대사, 재확인)가 필요하다.
- 더 넓게는 **Byzantine(임의) 장애**도 있다. 일부러 또는 무작위로 틀린 값을 보내는 경우로, 여러 대의 결과를 다수결(voting)로 비교해야 잡힌다. 우리 설계 범위 밖이다.
- 면접 답변 예: "QA-01의 stimulus는 처리 서버 1대의 crash, QA-04는 Gateway의 omission이라 각각 ping/echo와 heartbeat를 썼습니다. 결제 대행사의 느린 응답은 timing 장애라서 타임아웃과 Circuit Breaker로 막았습니다."

```mermaid
flowchart LR
  C["Crash<br/>멈춤"] --> O["Omission<br/>응답 없음"] --> T["Timing<br/>늦음·이름"] --> R["Response<br/>값이 틀림"]
  C -.- d1["ping/echo, heartbeat"]
  T -.- d2["timeout, Circuit Breaker"]
  R -.- d3["재확인, 대사, voting"]
```

**Q. Modifiability tactics 예**
목표는 "변경이 생겼을 때 고쳐야 하는 모듈 수와 비용을 줄이는 것"이다. 4가지 범주로 나눈다.

| 범주 | Tactic | 뜻 (쉽게) | 우리 설계 예 |
|---|---|---|---|
| 모듈 크기 축소 | Split module | 큰 모듈을 작게 쪼개 한 번에 고칠 범위를 줄인다 | 대여처리·반납처리·예약처리·현황관리를 따로 둠 |
| 응집도 증가 | Increase semantic coherence | 같은 이유로 바뀌는 책임끼리 한 모듈에 모은다 | 접근통제를 개인정보 서버 한곳에 모음(QA-03), 데이터 접근은 DAC에만 |
| 결합도 감소 | Encapsulate | 공개 인터페이스 뒤로 내부 구현을 숨긴다 | DAC가 DB 구조를 숨김: 테이블이 바뀌어도 업무 컴포넌트는 그대로 |
| | Use an intermediary | 중간에 다리를 두어 직접 의존을 끊는다 | 결제 Gateway: 결제 대행사를 바꿔도 Gateway만 수정. 장비연계 Gateway, 대여소 Gateway도 같은 원리 |
| | Restrict dependencies | 누가 누구를 부를 수 있는지 제한한다 | Layered: business logic → data access·system access 방향으로만 의존 |
| | Abstract common services | 여러 곳에서 쓰는 기능을 공통 서비스로 뺀다 | 알림 Gateway를 대여·반납·장애조치가 함께 씀 |
| 바인딩 시점 지연 | 설정 파일, 런타임 등록, 플러그인, publish-subscribe, 다형성 | 코드를 고치지 않고 배포·실행 시점에 바꾼다 | Circuit Breaker 기준(10회·30초)·Heartbeat 주기를 설정값으로 두면 재배포 없이 조정 가능 *(보고서에 명시하지 않은 부분, 답할 때 "이렇게 할 수 있다"로 말할 것)* |

- **흔한 질문: "결제 대행사를 바꾸면 어디를 고치나요?"** → 결제 Gateway 한 곳만 고친다. 결제처리기는 `I결제대행` 인터페이스만 알고 대행사 API는 모른다(intermediary + encapsulate).
- **멘토 피드백(service interface layer)과의 연결**: business logic이 «REST»를 직접 노출하던 것을 별도 layer로 뺀 것은 *intermediary + restrict dependencies*다. 앱 통신 방식이 바뀌어도 업무 규칙 컴포넌트는 그대로 둘 수 있다. (수정 그림은 `03_최종보고서/그림수정_service-interface/`, 리포트에는 미반영)
- **트레이드오프**: intermediary와 layer가 늘면 호출 단계가 늘어 응답 시간(performance)이 조금 나빠진다. 같은 서버 안 호출이라 수 ms 수준이라 대여 응답 예산(약 1.6초, 목표 P95 3초) 안에 들어온다.

```mermaid
flowchart LR
  A["결제처리기<br/>(business logic)"] -->|"I결제대행<br/>(대행사 몰라도 됨)"| G["결제 Gateway<br/>(intermediary)"]
  G -->|"«HTTPS» 대행사 API"| PG1["결제 대행사 A"]
  G -.->|"교체 시 Gateway만 수정"| PG2["결제 대행사 B"]
```

**Q. Ping/echo와 heartbeat의 차이**
- **Ping/Echo**: 모니터가 대상에 요청(ping)을 보내고 대상이 응답(echo)하는 *pull* 방식. 모니터가 탐지 시점을 주도.
- **Heartbeat**: 대상이 주기적으로 "살아있음" 신호를 모니터에 보내는 *push* 방식. 신호가 끊기면 장애로 판단. 모니터가 요청하지 않으므로 모니터 부하가 적고 대상이 주기를 책임진다.

우리 보고서에서는 QA-01이 Ping/Echo, QA-04가 Heartbeat를 쓴다.

```mermaid
sequenceDiagram
  participant LB as 로드밸런서 (모니터)
  participant S as 처리 서버
  Note over LB,S: Ping/Echo (pull) — 모니터가 먼저 묻는다 [QA-01]
  LB->>S: ping (2초마다)
  S-->>LB: echo (살아 있음)
  LB->>S: ping
  LB->>S: ping
  Note over LB: 2회 연속 응답 없음 → 장애 판정, 요청 전환
```

```mermaid
sequenceDiagram
  participant G as 대여소 Gateway (대상)
  participant SV as 장비연계 서버 (모니터)
  Note over G,SV: Heartbeat (push) — 대상이 먼저 알린다 [QA-04]
  G->>SV: 살아 있음 (1분마다)
  G->>SV: 살아 있음
  Note over SV: 일정 시간 신호 없음 → 통신 장애 판정
```
> 차이: 누가 먼저 말을 거느냐. 전국 대여소처럼 대상이 많으면 서버가 일일이 묻는 Ping/Echo는 부하가 커서(초당 약 6,700건) Heartbeat가 유리하다.

---

## 7. Design Patterns

**Q. Design pattern이란?**
객체지향 설계에서 반복되는 문제의 일반화된 해결책(클래스·객체 간 협력 구조). 구현 수준의 재사용 가능한 설계 템플릿이다.

**Q. GoF 패턴의 용도 / 얻을 수 있는 품질**
유연성(flexibility), **수정용이성·확장성(modifiability, extensibility)**, 재사용성, 유지보수성, 낮은 결합도와 높은 응집도. 주로 변경에 대한 대비(OCP)를 위한 것이다.

### Strategy pattern
- **정의**: 알고리즘 군을 캡슐화하여 인터페이스 뒤에 두고, 런타임에 교체 가능하게 하는 패턴. (예: 요금 계산 `PricingStrategy` – 시간제/정액제/할인)
- **Strategy vs State**: 구조는 거의 같다. Strategy는 *클라이언트가 알고리즘을 선택*하며 전략 간에 서로 모른다. State는 *객체 내부 상태에 따라 행위가 자동 전환*되고 상태가 다음 상태를 알 수 있다(의도 차이).
```mermaid
classDiagram
  class RentalFee {
    -strategy: PricingStrategy
    +setStrategy(s)
    +calculate(minutes)
  }
  class PricingStrategy {
    <<interface>>
    +calculate(minutes)
  }
  RentalFee o--> PricingStrategy : 위임
  PricingStrategy <|.. HourlyPricing : 시간제
  PricingStrategy <|.. PassPricing : 정기권
  PricingStrategy <|.. DiscountPricing : 할인
```
> Strategy: **바깥(클라이언트)이** 어떤 요금제를 쓸지 골라 끼운다.

```mermaid
stateDiagram-v2
  [*] --> 대여가능
  대여가능 --> 대여중 : 대여
  대여중 --> 대여가능 : 반납(정상)
  대여중 --> 정비중 : 반납(파손)
  정비중 --> 대여가능 : 정비 완료
```
> State: 자전거 객체가 **스스로** 현재 상태 객체에 따라 다르게 동작하고, 상태 객체가 다음 상태로 바꾼다(예: '대여중' 상태에서 rent() 호출 → 거부).

- **Strategy vs Bridge**: 구조는 유사하나 Bridge는 *추상화와 구현을 분리해 두 계층이 독립적으로 확장*되도록 설계 시점에 쓰고(구조 패턴), Strategy는 *행위(알고리즘) 교체*가 목적(행위 패턴).

### Template Method pattern
- **정의**: 상위 클래스가 알고리즘의 골격(순서)을 정의하고, 일부 단계를 하위 클래스가 오버라이드하게 하는 패턴.
- **Strategy와의 차이**: Template Method는 *상속*으로 알고리즘 일부를 바꾸고 컴파일 시점에 결정된다. Strategy는 *위임(composition)*으로 알고리즘 전체를 바꾸며 런타임 교체가 가능하다.

```mermaid
classDiagram
  class PaymentProcess {
    <<abstract>>
    +pay() 골격: 검증→요청→기록
    #validate()
    #request()*
    #record()
  }
  PaymentProcess <|-- CardPayment : request() 재정의
  PaymentProcess <|-- EasyPayment : request() 재정의
```
> 순서(골격)는 부모가 고정하고, 바뀌는 한 단계만 자식이 채운다. 위 Strategy 그림(상속 대신 끼워 넣기)과 비교해 보면 차이가 보인다.

### Observer vs Mediator
- **Observer**: 한 Subject의 상태 변화를 여러 Observer에 일대다로 통지(발행-구독). 통신은 *단방향*, Observer 등록·해제가 동적.
- **Mediator**: 여러 객체 간의 복잡한 다대다 상호작용을 중재자 한 곳으로 모아 객체끼리 직접 참조하지 않게 함. 통신이 *양방향*이고 중재 로직이 중앙에 있음.

```mermaid
flowchart LR
  subgraph OB["Observer: 1 → N, 단방향 통지"]
    S1["Subject<br/>대여소 현황"] -->|notify| O1[이용자 앱 화면]
    S1 -->|notify| O2[관리자 대시보드]
    S1 -->|notify| O3[재배치 추천]
  end
  subgraph MD["Mediator: N ↔ 중재자 ↔ N, 양방향"]
    A[잠금장치] <--> MED["Mediator<br/>대여 조정자"]
    B[결제] <--> MED
    C2[대여 기록] <--> MED
  end
```
> Mediator가 없으면 잠금장치·결제·대여 기록이 서로를 직접 호출해 거미줄이 된다.

### Observer in MVC
Model이 Subject, View가 Observer. Model 변경 시 등록된 View들에 통지해 View가 모델을 읽어 스스로 갱신한다. Model이 View를 몰라도 되므로 결합도가 낮고 다중 View가 가능하다.

---

## 8. Creational Patterns

- **Factory Method**: 객체 생성을 위한 인터페이스를 정의하고, *어떤 클래스를 인스턴스화할지는 서브클래스가 결정*. 클라이언트가 구체 클래스에 의존하지 않음. (예: `PaymentFactory`가 카드/간편결제 객체 생성)
- **Builder vs Abstract Factory**:
  - Builder: 복잡한 *하나의 객체*를 단계별로 조립(생성 과정 분리, 같은 과정으로 다른 표현). 최종 객체를 마지막에 반환.
  - Abstract Factory: 서로 관련된 *제품군(family)*을 일관되게 생성하는 인터페이스. 호출 즉시 객체를 반환.

```mermaid
flowchart LR
  subgraph BU["Builder: 객체 1개를 단계별 조립"]
    b1["setBike()"] --> b2["setStation()"] --> b3["setPricing()"] --> b4["build() → Rental 1개"]
  end
  subgraph AF["Abstract Factory: 짝이 맞는 제품군을 한 번에"]
    F["제조사A Factory"] --> L1["A사 잠금장치"]
    F --> R1["A사 리더기"]
    F2["제조사B Factory"] --> L2["B사 잠금장치"]
    F2 --> R2["B사 리더기"]
  end
```
> Abstract Factory를 쓰면 A사 잠금장치와 B사 리더기가 섞이는 일이 없다.

- **Prototype의 장점**: 기존 객체를 복제해 생성하므로 생성 비용이 큰 객체를 빠르게 만들 수 있고, 구체 클래스에 의존하지 않으며, 런타임에 객체 구성을 동적으로 추가·제거할 수 있고, 서브클래스 증식을 막는다.

---

## 9. Façade Pattern

- **정의**: 복잡한 서브시스템에 대해 *단순한 통합 인터페이스*를 제공해 클라이언트와 서브시스템 간 결합도를 낮추는 구조 패턴.
- **Façade vs Mediator**: Façade는 서브시스템을 *단방향*으로 감싸 단순화(서브시스템은 Façade를 모름). Mediator는 동료 객체들이 *서로 통신하도록 중재*하며 동료는 Mediator를 알고 양방향으로 통신한다.
- **Façade vs Adapter**: Adapter는 *기존 인터페이스를 다른 기대 인터페이스로 변환*(호환성 확보, 보통 단일 클래스 대상). Façade는 *새로운 단순화 인터페이스*를 정의하고 여러 클래스를 대상으로 한다.
- **아키텍처 설계 적용 (예시)**: 대여 서비스 앞단에 `RentalFacade`를 두어 "대여" 요청 시 자전거 상태 확인 → 결제 → 잠금 해제 → 이력 기록 등 내부 서브시스템 호출을 하나의 API로 묶음. 클라이언트(앱/컨트롤러)는 내부 구조를 몰라도 되고, 레이어 간 의존이 줄어 modifiability가 향상됨. *(실제 프로젝트 보고서의 적용 내용에 맞춰 수정할 것)*

```mermaid
flowchart LR
  subgraph FA["Façade: 여러 개를 하나로 단순화"]
    App1[이용자 앱] --> RF["RentalFacade.rent()"]
    RF --> s1[자전거 상태 확인]
    RF --> s2[결제]
    RF --> s3[잠금 해제]
    RF --> s4[이력 기록]
  end
  subgraph AD["Adapter: 모양이 다른 1개를 맞춰 끼움"]
    Sys["우리 시스템<br/>PaymentGateway 인터페이스"] --> PA[PGAdapter] --> PG["외부 결제 대행사 API<br/>(다른 형식)"]
  end
```
> Mediator는 위 Observer vs Mediator 그림 참고: Façade는 한 방향(앱→서브시스템), Mediator는 동료끼리 양방향.

## Proxy / Decorator / Composite

- **Proxy**: 실제 객체 접근을 대리 객체로 제어(지연 로딩, 접근 제어, 원격, 캐싱). 인터페이스 동일, 접근 *통제*가 목적.
- **Decorator**: 객체에 동적으로 책임을 추가(래핑). 인터페이스 동일, 기능 *확장*이 목적이며 상속의 유연한 대안. 중첩 가능.
- **Composite**: 부분-전체 계층을 트리로 표현해 개별 객체와 복합 객체를 동일하게 취급(예: 자전거 스테이션 그룹 → 스테이션 → 자전거).

```mermaid
flowchart LR
  subgraph PX["Proxy: 들어가기 전에 통제"]
    c1[클라이언트] --> px["PersonalInfoProxy<br/>권한 확인 후 통과"] --> r1[PersonalInfoService]
  end
  subgraph DC["Decorator: 기능을 겹겹이 덧붙임"]
    c2[클라이언트] --> d1["LoggingDecorator<br/>+로그"] --> d2["RetryDecorator<br/>+재시도"] --> r2[PaymentClient]
  end
```
> 둘 다 감싸는 모양은 같다. Proxy는 "들여보낼지 말지"(통제), Decorator는 "무엇을 더 해 줄지"(확장)가 목적.

```mermaid
flowchart TB
  G["서울시 (Composite)"] --> G1["강남구 (Composite)"]
  G --> G2["마포구 (Composite)"]
  G1 --> S1["대여소 A (Composite)"]
  S1 --> B1["자전거 (Leaf)"]
  S1 --> B2["자전거 (Leaf)"]
  G2 --> B3["..."]
```
> 어느 노드에 countBikes()를 호출해도 같은 방식으로 동작한다(서울시 전체든 대여소 하나든).

---

## 10. SOLID

- **OCP (Open-Closed)**: 확장에는 열려 있고 수정에는 닫혀 있어야 한다. 달성: 추상화(인터페이스/추상 클래스)에 의존하고 다형성으로 새 기능을 추가(Strategy, Template Method, Decorator, Factory 등).
- **SRP (Single Responsibility)**: 클래스는 변경 이유가 하나뿐이어야 한다(책임 하나, 응집도 높음).
- **DIP (Dependency Inversion)**: 상위 모듈이 하위 모듈에 의존하지 말고 *둘 다 추상화에 의존*. 구체 클래스 대신 인터페이스에 의존하고 DI로 주입.

```mermaid
flowchart TB
  subgraph before["DIP 위반: 상위가 하위 구체 클래스에 직접 의존"]
    R1["RentalService (상위)"] --> K1["KakaoPayClient (하위)"]
  end
  subgraph after["DIP 적용: 둘 다 추상화에 의존"]
    R2["RentalService (상위)"] --> I["«interface»<br/>PaymentPort"]
    K2["KakaoPayClient (하위)"] -. 구현 .-> I
    N2["NaverPayClient (하위)"] -. 구현 .-> I
  end
```
> 화살표 방향이 하위 → 인터페이스로 "뒤집혔다"(Inversion). 결제사를 바꿔도 RentalService는 수정하지 않는다(OCP와 연결).

(참고: LSP – 하위 타입은 상위 타입을 대체 가능해야 함, ISP – 클라이언트가 쓰지 않는 메서드에 의존하지 않도록 인터페이스를 분리.)

## 11. Design Principles

- **Favor composition over inheritance**: 상속은 정적이고 강한 결합(캡슐화 위반)을 만든다. 합성+위임은 런타임 교체와 유연성을 제공한다.
- **Law of Demeter (Least Knowledge)**: 객체는 자신, 자신의 필드, 매개변수, 직접 생성한 객체하고만 대화한다(`a.getB().getC().do()` 지양). 결합도 감소.
- **Encapsulate what varies**: 변하는 부분을 찾아 변하지 않는 부분과 분리·캡슐화해 변경 영향 범위를 국소화.
- **Program to interface, not implementation**: 구체 클래스가 아닌 인터페이스(상위 타입)에 맞춰 코딩해 구현 교체를 쉽게 함.

---

## 12. Basic Design Concepts

- **Cohesion(응집도)**: 모듈 내부 요소들이 하나의 목적을 위해 얼마나 밀접한지. *높을수록 좋음*.
- **Coupling(결합도)**: 모듈 간 의존 정도. *낮을수록 좋음*.
- **Interface**: 구현을 숨기고 제공하는 서비스(메서드 시그니처·계약)만 노출하는 경계. 구현 교체와 독립 개발을 가능하게 함.
- **Encapsulation**: 데이터와 동작을 묶고 내부 구현을 은닉하여 공개 인터페이스로만 접근하게 하는 것. 변경 영향 최소화.
- **Modularity**: 시스템을 독립적이고 교체 가능한 모듈로 나누는 성질. 이해·개발·테스트·유지보수 용이.

## 13. Basic OO Concepts

- **OOP의 핵심**: 데이터와 행위를 객체로 묶고, 객체 간 메시지 협력으로 문제를 해결(캡슐화, 상속, 다형성, 추상화).
- **상속의 장점**: 코드 재사용, 계층적 분류, 다형성의 기반. **단점**: 부모-자식 강결합(캡슐화 약화), 부모 변경이 자식에 전파, 계층이 깊어지면 복잡, 정적 결정이라 런타임 변경 불가.
- **Polymorphism**: 같은 메시지(인터페이스)에 대해 객체 타입에 따라 다르게 동작. 런타임(overriding)과 컴파일타임(overloading) 다형성.
- **Method Overriding**: 하위 클래스가 상위 클래스 메서드를 *같은 시그니처로 재정의*(런타임 동적 바인딩).
- **Method Overloading**: 같은 이름에 *매개변수 목록이 다른* 메서드 여러 개 정의(컴파일타임 결정).
- **Inheritance**: 기존 클래스의 속성/메서드를 물려받아 확장하는 관계("is-a").

---

## 14. Quality Definition

- **Availability**: 필요할 때 시스템이 정상 동작하는 정도. 가용성 = MTBF / (MTBF + MTTR). 장애 탐지·복구·예방이 핵심.
- **Scalability vs Extensibility**:
  - Scalability: *부하(사용자·데이터·트래픽) 증가*에 성능 저하 없이 대응하는 능력(수평/수직 확장).
  - Extensibility: *새 기능을 추가*하기 쉬운 정도(수정용이성의 한 형태).
- **Usability**: 사용자가 효율적·효과적·만족스럽게 목표를 달성할 수 있는 정도(학습 용이성, 오류 방지, 효율성).
- **Safety vs Security**:
  - Safety: 시스템이 *인명·환경에 해를 끼치지 않도록* 보장(우발적 위험 방지, 예: 자전거 제동 시스템 오류).
  - Security: *악의적 공격*으로부터 기밀성·무결성·가용성을 보호(예: 결제정보 유출 방지, 인증/인가).

## 15. Architecture Tactics

**Performance**
- 요구 제어(우선순위, 요청 제한), 자원 관리(캐시, 동시성, 복제), 자원 중재(스케줄링, 로드밸런서)

**Availability**
- 탐지(ping/echo, heartbeat, exception), 복구(redundancy, rollback, retry), 예방(트랜잭션, 프로세스 모니터링)

**Modifiability**
- 모듈 크기 축소(역할 분할), 응집도 증가(semantic coherence), 결합도 감소(인터페이스, intermediary, 추상화, 의존성 제한), 바인딩 시점 지연(설정 파일, 플러그인, 런타임 등록)
- 우리 설계 예와 트레이드오프는 6장 "Modifiability tactics 예" 참고

**Testability**
- 입력/출력 제어·관찰(record/playback, 인터페이스와 구현 분리, 상태 노출, 로깅), 시스템 복잡도 제한(구조적 단순화, 비결정성 제거, 의존성 제거)

---

## 16. QAW (Quality Attribute Workshop)

- **QAW**: 이해관계자들이 모여 아키텍처 수립 전에 *품질 속성 시나리오*를 도출·구체화·우선순위화하는 워크숍.
  절차: 소개 → 비즈니스 목표 발표 → 아키텍처 계획 발표 → 핵심 드라이버 식별 → 시나리오 브레인스토밍 → 통합 → 우선순위 투표 → 시나리오 구체화.
- **QAS**: 6요소(자극원, 자극, 산출물, 환경, 응답, 응답 측정)로 정형화된 품질 요구.
- **우선순위 결정**: 각 시나리오를 *비즈니스 중요도(importance)* 와 *구현 난이도(difficulty)* 로 평가(High/Medium/Low)해 2×2 매트릭스에 배치. (High 중요도, High 난이도)인 시나리오가 아키텍처 driver로 최우선 대상이 된다.

| | **난이도 Low** | **난이도 High** |
|---|---|---|
| **중요도 High** | 중요하지만 쉬움 → 일반 설계로 해결 | **최우선 driver** (예: QA-01·QA-02, 상/상) |
| **중요도 Low** | 후순위 | 위험 대비 가치 재검토 |

> 우리 보고서의 QA-03~05는 (상/중)으로 그다음 순위다.

## 17. Architecture Evaluation

- **ATAM (Architecture Tradeoff Analysis Method)**: 아키텍처가 품질 속성 목표를 얼마나 잘 만족하는지, 품질 간 트레이드오프와 위험을 이해관계자와 함께 평가하는 방법. 비즈니스 드라이버·아키텍처 발표 → utility tree로 QAS 도출 → 시나리오 분석(아키텍처 접근법별 위험/비위험/민감점/트레이드오프 식별) → 결과 발표의 순서. 산출물: risks, non-risks, sensitivity points, tradeoff points.

```mermaid
flowchart LR
  a[비즈니스 드라이버 발표] --> b[아키텍처 발표] --> c["Utility tree로<br/>QAS 도출·우선순위"] --> d["접근법별<br/>시나리오 분석"] --> e["결과: risks / non-risks /<br/>sensitivity / tradeoff points"]
```
- **Sensitivity point**: 특정 품질 속성의 응답에 *결정적 영향*을 주는 아키텍처 결정/요소의 속성(예: 캐시 크기가 응답시간에 민감).
- **Tradeoff point**: *둘 이상의 품질 속성에 영향*을 주고 서로 상충하는 아키텍처 결정(sensitivity point 중 상충하는 것). 예: 암호화 강도를 높이면 보안은 좋아지나 성능이 저하됨.

```mermaid
flowchart LR
  subgraph SPg["Sensitivity point: 한 품질에 크게 영향"]
    SP["현황 캐시 재계산 주기<br/>(QA-05)"] -->|"짧을수록 정확"| Q1[현황 정확성]
  end
  subgraph TPg["Tradeoff point: 두 품질이 반대로 움직임"]
    TP["암호화 강도"] -->|"↑ 좋아짐"| Sec[보안]
    TP -->|"↓ 나빠짐"| Perf[성능]
  end
```
