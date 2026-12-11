---
name: QAS (Quality Attribute Scenarios) 작성 방법
description: 요구사항 분석(SRA) 때, SRA에서 도출한 품질속성(QA)을 Len Bass의 6-Part Quality Attribute Scenario로 표기하는 방법과 그 내용을 정의한다. (Bass, Clements, Kazman, "Software Architecture in Practice" 기준)
---

# QAS (Quality Attribute Scenario) 작성 방법

## 1. 기본 원칙
- 품질속성(QA-xx)은 SRA 단계에서 SRS의 기능 요구사항·제약사항과 이해관계자의 Needs/Concerns/Interests를 근거로 도출하고 Labeling 한다. 근거가 없는 품질속성은 만들지 않는다.
- QAS는 도출된 **품질속성(QA-xx)** 각각에 대해 최소 1개 이상 작성한다.
- 품질속성의 분류는 **ISO/IEC 25010:2023**의 특성/부특성을 사용한다. AI/ML 기능이 있으면 `AI_System_QA` 스킬(ISO/IEC 25059:2023)의 속성을 추가로 사용한다.
  - Functional Suitability, Performance Efficiency, Compatibility, Interaction Capability, Reliability, Security, Maintainability, Flexibility, Safety
- "빠르게", "안전하게", "사용하기 쉽게" 같은 모호한 표현은 금지한다. 모든 QAS는 **측정·테스트 가능한 Concrete Scenario**여야 한다.
- 각 QAS에 ID(`QAS-01`, …)를 부여하고, 추적되는 QA ID와 관련 Use-Case ID(UC-xx)를 명시한다. 관련 Use-Case의 Special Requirements 항목에 해당 QAS ID를 기재한다.

## 2. QAS의 6가지 구성 요소 (Len Bass)

| 구성 요소 | 설명 | 작성 기준 |
|---|---|---|
| **Source of Stimulus** | 자극을 발생시키는 주체 | 사람(Actor), 외부 시스템, 내부 구성요소, Timer, 공격자 등. 가능하면 Use-Case Diagram/Context Diagram의 Actor 이름을 사용 |
| **Stimulus** | 시스템에 도달하는 사건/조건 | 요청, 장애 발생, 변경 요청, 공격 시도 등 구체적인 사건 |
| **Artifact** | 자극을 받는 대상 | 시스템 전체, 특정 서브시스템/컴포넌트, 데이터, 인터페이스 등 |
| **Environment** | 자극이 발생할 때의 시스템 상태 | 정상 운영, 피크(과부하), 성능저하(Degraded) 모드, 개발/빌드 시점, 장애 복구 중 등 |
| **Response** | 자극에 대해 시스템(또는 개발자)이 취하는 행동 | 처리, 감지, 차단, 복구, 기록, 통지 등 관찰 가능한 행동 |
| **Response Measure** | Response를 평가하는 정량적 기준 | 시간, 처리량, 비율(%), 횟수, 공수(Man-hour) 등 수치와 단위를 반드시 포함 |

## 3. QAS 표기 양식

### 3.1 Table 양식
각 QAS는 아래 Table로 작성한다.

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-xx / 짧은 제목 |
| **Quality Attribute** | ISO/IEC 25010:2023 특성 > 부특성 (예: Performance Efficiency > Time Behaviour) |
| **Traced QA / Use-Case** | QA-xx / UC-xx |
| **Source of Stimulus** | |
| **Stimulus** | |
| **Artifact** | |
| **Environment** | |
| **Response** | |
| **Response Measure** | |
| **Priority (Importance, Difficulty)** | (H/M/L, H/M/L) — Utility Tree의 비즈니스 중요도, 기술적 난이도 |

### 3.2 그림 양식 (Len Bass 교재의 기본 그림)
Len Bass 교재의 기본 그림과 같이 **왼쪽에서 오른쪽으로** Source → Stimulus → (Environment 안의) Artifact → Response → Response Measure 순으로 배치한다. Artifact는 Environment 영역 안에 포함되도록 그린다. 각 박스에는 구성요소 이름과 구체적 내용을 함께 적는다.

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>Rider"] -- "Stimulus<br/>대여 요청 1건" --> ART
    subgraph ENV["Environment: 정상 운영, 동시 사용자 1,000명"]
        ART["Artifact<br/>Bike Rental System"]
    end
    ART -- "Response<br/>대여 가능 여부 판단 및 잠금 해제 요청" --> RM["Response Measure<br/>95%의 요청을 2초 이내 처리"]
```

(PlantUML 등 다른 도구를 사용해도 되지만, 위의 배치와 6개 구성요소 표기는 동일하게 유지한다.)

### 3.3 문장 양식 (요약용)
> "[Environment]에서 [Source]가 [Stimulus]를 [Artifact]에 가하면, 시스템은 [Response]하며, [Response Measure]를 만족한다."

## 4. 품질속성별 작성 가이드 (General Scenario 참고)

| 품질속성 (ISO 25010:2023) | 대표 Stimulus | 대표 Response | Response Measure 예 |
|---|---|---|---|
| Performance Efficiency | 주기적/산발적/폭주 요청 | 요청 처리 | Latency(p95, p99), Throughput(TPS), 자원 사용률 |
| Reliability (Availability, Fault Tolerance, Recoverability) | 외부 시스템 장애, 네트워크 단절, Crash | 장애 감지·격리, Degraded 모드, 재시도, 복구 | 가용성(%), MTTR, 감지 시간, 데이터 손실 0건 |
| Security (Confidentiality, Integrity, Authenticity, Accountability) | 비인가 접근, 위·변조 시도 | 차단, 인증, 감사 로그 기록, 관리자 통지 | 차단율, 탐지 시간, 로그 누락 0건 |
| Maintainability (Modifiability, Testability 등) | 기능 추가/변경 요청, 테스트 수행 | 변경 반영, 테스트 실행 | 변경 영향 모듈 수, 공수(Man-day), 커버리지(%) |
| Flexibility (Adaptability, Scalability, Installability) | 새 플랫폼/외부 시스템 교체, 부하 증가 | 설정 변경만으로 적응, 확장 | 코드 변경 없음, 교체 소요 시간 |
| Interaction Capability (Usability 등) | 처음 사용하는 사용자의 작업 수행, 입력 오류 | 안내, 오류 방지/복구 | 작업 완료 시간, 성공률, 클릭/단계 수 |
| Compatibility (Interoperability, Co-existence) | 외부 시스템과의 데이터 교환 | 정해진 프로토콜로 교환 | 교환 성공률, 포맷 오류 0건 |
| Safety | 위험 상태 감지 (예: 주행 중 잠금 명령) | 위험 동작 차단, Fail-safe 상태 전환 | 위험 동작 발생 0건, 전환 시간 |

## 5. 예시

| 항목 | 내용 |
|---|---|
| QAS ID / 이름 | QAS-02 / 결제 게이트웨이 장애 시 반납 처리 |
| Quality Attribute | Reliability > Fault Tolerance |
| Traced QA / Use-Case | QA-04 / UC-02 Return Bike |
| Source of Stimulus | Payment Gateway (외부 시스템) |
| Stimulus | 결제 요청에 대해 3초 이상 응답 없음 (Timeout) |
| Artifact | Bike Rental System의 반납 처리 기능 |
| Environment | 정상 운영 중 |
| Response | 반납은 완료 처리하고, 결제 요청을 대기 큐에 저장한 뒤 재시도하며, 사용자에게 '결제 처리 지연'을 통지 |
| Response Measure | 반납 완료 응답 5초 이내, 미결제 건 100%가 Gateway 복구 후 10분 이내 정산, 이중 청구 0건 |
| Priority | (H, M) |

## 6. 일관성 체크리스트
- [ ] 모든 QA-xx가 근거(FR/제약/이해관계자)를 가지며, 최소 1개의 QAS로 구체화되었다.
- [ ] 모든 QAS가 6개 구성요소를 빠짐없이 가지고, 그림(Len Bass 양식)과 Table이 모두 제공된다.
- [ ] Response Measure가 수치와 단위를 가진 테스트 가능한 기준이다.
- [ ] Source of Stimulus / Artifact에 사용된 Actor·외부 시스템 이름이 Context Diagram, Use-Case Diagram과 일치한다.
- [ ] 관련 Use-Case의 Special Requirements에 QAS ID가 역으로 기재되어 있다.
- [ ] 서로 충돌하는 QAS(예: Security vs Performance)가 있으면 그 Trade-off를 명시하였다.
