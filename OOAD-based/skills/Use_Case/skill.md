---
name: Use-Case 작성 방법
description: 요구사항 분석(SRA) 때, Use-Case Diagram과 Use-Case 명세(Fully-dressed Table)를 표기하는 방법과 그 내용을 정의한다. RUP 가이드와 Alistair Cockburn의 "Writing Effective Use Cases" 양식을 따른다.
---

# Use-Case 작성 방법

## 1. 기본 원칙
- Use-Case는 SRS의 기능 요구사항(FR)으로부터 도출하며, RUP의 Use-Case Analysis 가이드를 따른다.
- Use-Case는 **User-Goal Level**(Cockburn의 Sea Level, 하나의 EBP: Elementary Business Process)로 작성한다. 즉, Primary Actor가 한 번의 세션에서 달성하는, 그 자체로 가치가 있는 목표 단위로 만든다. ("로그인", "버튼 누르기" 같은 Sub-function은 독립 Use-Case로 만들지 않고 `<<include>>`로 분리하거나 Step으로 흡수한다.)
- Use-Case 이름은 **동사 + 목적어** 형태로, Actor 관점의 목표를 표현한다. (예: "자전거를 대여한다", "Rent Bike")
- 시스템은 **Black-Box**로 기술한다. 내부 클래스, DB 테이블, UI 위젯(버튼, 화면 레이아웃) 등 설계/구현 세부사항을 쓰지 않는다.
- 모든 Use-Case에 ID(`UC-01`, `UC-02`, …)를 부여하고, 관련 FR/QA ID와의 추적성(Traceability)을 명시한다. 모든 FR은 최소 하나의 Use-Case로 커버되어야 한다.

## 2. Use-Case Diagram
- SRS의 **System Context Diagram과 I/O가 일치**해야 한다.
  - Context Diagram의 모든 외부 Entity는 Use-Case Diagram의 Actor로 나타나야 하며, 그 역도 성립해야 한다.
  - Context Diagram에 없는 Actor/외부 시스템을 새로 만들지 않는다.
- System Boundary(사각형)를 그리고 그 안에 Use-Case를, 밖에 Actor를 배치한다.
- Actor 구분
  - **Primary Actor**: 목표를 가지고 Use-Case를 시작하는 Actor (다이어그램 왼쪽)
  - **Supporting(Secondary) Actor**: 시스템이 서비스를 요청하는 외부 시스템/장치 (예: 결제 게이트웨이, 자전거 잠금장치, 지도 API) (다이어그램 오른쪽, `<<system>>` 스테레오타입)
  - Timer 등 시간에 의한 트리거는 `Time` Actor로 표기한다.
- 관계는 Association, `<<include>>`, `<<extend>>`, Actor Generalization만 사용하고 남용하지 않는다.
  - `<<include>>`: 여러 Use-Case가 공통으로 반드시 수행하는 부분 (예: 사용자 인증)
  - `<<extend>>`: 특정 조건(Extension Point)에서만 선택적으로 수행되는 부분
- 다이어그램은 PlantUML(또는 Mermaid)로 작성하여 문서에 포함한다.

```plantuml
@startuml
left to right direction
actor "Rider" as R
actor "Payment Gateway" as PG <<system>>
rectangle "Bike Rental System" {
  usecase "UC-01 Rent Bike" as UC1
  usecase "UC-02 Return Bike" as UC2
  usecase "Authenticate User" as AU
}
R --> UC1
R --> UC2
UC1 ..> AU : <<include>>
UC2 --> PG
@enduml
```

## 3. Use-Case 명세 Table (Fully-dressed 양식)
각 Use-Case는 아래 Table 양식으로 작성한다. 항목을 생략하지 않으며, 해당 사항이 없으면 "없음"으로 표기한다.

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-xx / 동사+목적어 |
| **Scope** | 개발 대상 시스템 이름 (System Context의 Boundary) |
| **Level** | User-Goal (또는 Sub-function) |
| **Primary Actor** | Use-Case를 시작하는 Actor |
| **Supporting Actors** | 관련 외부 시스템/Actor (Context Diagram의 Entity와 일치) |
| **Stakeholders & Interests** | 이해관계자별 관심사 (SRS의 Stakeholder 목록 참조) |
| **Trigger** | Use-Case를 시작시키는 사건 |
| **Preconditions** | 시작 전 반드시 참이어야 하는 조건 (시스템이 검사하지 않음) |
| **Postconditions (Success Guarantee)** | 성공 종료 시 보장되는 시스템 상태 |
| **Minimal Guarantee** | 실패 시에도 보장되는 상태 (예: 결제 이중청구 없음, 로그 기록) |
| **Main Success Scenario** | 번호가 매겨진 기본 흐름 (아래 작성 규칙 참고) |
| **Extensions (Alternative Flows)** | 분기/예외 흐름 (아래 작성 규칙 참고) |
| **Special Requirements** | 관련 품질 요구사항 ID (QA-xx, QAS-xx) 및 제약사항 |
| **Technology & Data Variations** | 입력 장치/데이터 형식의 변형 (예: QR 또는 NFC로 자전거 식별) |
| **Frequency of Occurrence** | 발생 빈도 (예: 하루 평균 N회, 피크 시간대 등) |
| **Related Requirements** | 추적되는 FR ID 목록 |
| **Open Issues** | 미결 사항 |

### 3.1 Main Success Scenario 작성 규칙
- "행복한 경로(Happy Path)" 하나만 쓰고, 조건문(if)을 넣지 않는다. 분기는 모두 Extensions로 보낸다.
- 각 Step은 **"주어 + 동사 + 목적어"** 의 한 문장으로 쓰며, 주어는 Actor 또는 System이다.
- **Actor의 요청(입력) → System의 응답(검증/상태변경/출력)** 이 번갈아 나타나도록 작성한다. 이 Actor→System 요청이 이후 SSD의 **System Operation** 후보가 된다.
- 시스템이 외부 Supporting Actor를 호출하는 Step은 명시적으로 쓴다. (예: "System이 Payment Gateway에 결제 승인을 요청한다.") 이 호출은 Context Diagram에 정의된 외부 API와 일치해야 한다.
- 일반적으로 3~9 Step 정도로 유지한다.

### 3.2 Extensions 작성 규칙
- Main Scenario의 Step 번호에 알파벳을 붙여 표기한다. (예: `3a.`, `3b.`, 모든 Step에서 발생 가능하면 `*a.`)
- 형식: `<Step번호><알파벳>. <조건>:` 다음 줄에 처리 Step을 `3a1.`, `3a2.` …로 기술한다.
- 처리 후 어디로 돌아가는지(예: "Step 3으로 복귀", "Use-Case 종료(실패)")를 반드시 명시한다.
- 입력 오류, 외부 시스템 실패/Timeout, 권한 부족, 자원 부족(가용 자전거 없음 등)을 빠짐없이 고려한다.

### 3.3 예시

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-01 / Rent Bike |
| Primary Actor | Rider |
| Supporting Actors | Payment Gateway, Bike Lock Device |
| Preconditions | Rider는 회원 가입 및 결제수단 등록이 완료되어 있다. |
| Postconditions | 대여 기록이 생성되고, 자전거 잠금이 해제되며, 자전거 상태가 '대여중'으로 변경된다. |
| Main Success Scenario | 1. Rider가 대여할 자전거의 ID를 입력한다.<br>2. System이 자전거의 대여 가능 여부를 확인하고 요금 정보를 표시한다.<br>3. Rider가 대여를 확정한다.<br>4. System이 Payment Gateway에 보증금 승인을 요청한다.<br>5. System이 Bike Lock Device에 잠금 해제를 요청한다.<br>6. System이 대여 기록을 생성하고 대여 시작을 알린다. |
| Extensions | 2a. 자전거가 대여 불가 상태인 경우:<br>　2a1. System이 대여 불가 사유를 표시한다. Use-Case 종료(실패).<br>4a. 결제 승인이 거절된 경우:<br>　4a1. System이 결제 실패를 알리고 Use-Case를 종료한다.<br>5a. 잠금 해제 응답이 5초 내에 오지 않는 경우:<br>　5a1. System이 보증금 승인을 취소하고 오류를 알린다. Use-Case 종료(실패). |
| Special Requirements | QAS-01 (대여 응답시간), QAS-03 (결제 보안) |
| Related Requirements | FR-01, FR-02 |

## 4. 일관성 체크리스트
- [ ] 모든 FR이 하나 이상의 Use-Case에 추적된다.
- [ ] Use-Case Diagram의 Actor 집합 == System Context Diagram의 외부 Entity 집합
- [ ] 각 Use-Case Table의 Primary/Supporting Actor가 Use-Case Diagram의 연결과 일치한다.
- [ ] Main Scenario에서 시스템이 호출하는 외부 API가 Context Diagram에 정의되어 있다.
- [ ] 각 Use-Case마다 SSD가 하나씩 작성되며, Main Scenario와 Extensions의 주요 흐름이 SSD에 반영된다.
- [ ] Special Requirements에 연결된 QA/QAS ID가 실제로 존재한다.
- [ ] UI·내부 설계 용어가 Use-Case 본문에 등장하지 않는다.
