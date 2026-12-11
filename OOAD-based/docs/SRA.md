# SRA (Software Requirements Analysis Report): 공공 자전거 대여 시스템

> 입력: `docs/SRS.md` / 절차: `commands/02-Requirements_Analysis.md`
>
> 양식: `skills/Use_Case`, `skills/SSD`, `skills/Domain_Model`, `skills/QAS`
>
> **구성**: 1. Use-Case 목록 / 2. Use-Case Diagram / 3. Use-Case 명세 / 4. SSD / 5. System Operations / 6. Domain Model / 7. 품질속성 / 8. QAS / 9. 일관성 점검

---

## 1. Use-Case 목록

| UC | 이름 | Primary Actor | Supporting Actors | 관련 FR |
|---|---|---|---|---|
| UC-01 | 대여소 조회 | 이용자 앱 | — | FR-01 |
| UC-02 | 신용카드 등록 | 이용자 앱 | 결제 대행 시스템 | FR-02 |
| UC-03 | 자전거 예약 | 이용자 앱 | 결제 대행 시스템 | FR-03, FR-04, FR-10 |
| UC-04 | 예약 자동 취소 | (내부 스케줄러) | 이용자 앱 | FR-05 |
| UC-05 | 자전거 대여 | 이용자 앱 | 거치대 잠금장치 | FR-11, FR-12, FR-13 |
| UC-06 | 자전거 반납 | 인식 리더기 | 거치대 잠금장치, 키오스크, 이용자 앱 | FR-14, FR-15, FR-18 |
| UC-07 | 이용 요금 결제 | (UC-06에 포함) | 결제 대행 시스템, 이용자 앱 | FR-06, FR-07, FR-08, FR-10 |
| UC-08 | 반납 자전거 파손 점검 | (UC-06에 포함) | 거치대 카메라, 관리자 앱 | FR-16, FR-17 |
| UC-09 | 미결제 요금 결제 | 이용자 앱 | 결제 대행 시스템 | FR-09, FR-10 |
| UC-10 | 대여소·장비 현황 조회 | 관리자 앱 | — | FR-19 |
| UC-11 | 거치대 원격 잠금/해제 | 관리자 앱 | 거치대 잠금장치 | FR-20, FR-21 |
| UC-12 | 재배치 자전거 거치 | 인식 리더기 | 거치대 잠금장치 | FR-22 |
| UC-13 | 장비 상태 감시 | (내부 스케줄러) | 인식 리더기, 거치대 잠금장치, 거치대 카메라, 키오스크, 관리자 앱 | FR-23 |
| UC-14 | 재배치 추천 | (내부 스케줄러) | 관리자 앱 | FR-24 |
| UC-15 | 운영 기준 설정 | 관리자 앱 | — | FR-25 |

> - SRS 2.2절에 따라 주기 작업(UC-04, UC-13, UC-14)은 BRS 내부 스케줄러가 시작하며, 외부 Actor를 새로 만들지 않는다. 따라서 이 Use-Case들에는 System Operation이 없고, SSD에는 BRS가 호출하는 외부 API만 나타난다.
> - UC-06과 UC-12는 같은 System Operation(`reportTag`)으로 시작하며, 자전거 상태(`대여 중` / `재배치 중`)에 따라 갈라진다.

## 2. Use-Case Diagram

Actor 집합은 SRS System Context Diagram의 외부 Entity 7개와 같다.

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome

actor "이용자 앱" as UA
actor "관리자 앱" as AA
actor "인식 리더기" as RD

actor "결제 대행 시스템" as PG <<system>>
actor "거치대 잠금장치" as LK <<system>>
actor "거치대 카메라" as CM <<system>>
actor "키오스크" as KS <<system>>

rectangle "공공 자전거 대여 시스템 (BRS)" {
  usecase "UC-01 대여소 조회" as UC01
  usecase "UC-02 신용카드 등록" as UC02
  usecase "UC-03 자전거 예약" as UC03
  usecase "UC-04 예약 자동 취소" as UC04
  usecase "UC-05 자전거 대여" as UC05
  usecase "UC-06 자전거 반납" as UC06
  usecase "UC-07 이용 요금 결제" as UC07
  usecase "UC-08 반납 자전거 파손 점검" as UC08
  usecase "UC-09 미결제 요금 결제" as UC09
  usecase "UC-10 대여소·장비 현황 조회" as UC10
  usecase "UC-11 거치대 원격 잠금/해제" as UC11
  usecase "UC-12 재배치 자전거 거치" as UC12
  usecase "UC-13 장비 상태 감시" as UC13
  usecase "UC-14 재배치 추천" as UC14
  usecase "UC-15 운영 기준 설정" as UC15
}

UA --> UC01
UA --> UC02
UA --> UC03
UA --> UC05
UA --> UC09
AA --> UC10
AA --> UC11
AA --> UC15
RD --> UC06
RD --> UC12

UC06 ..> UC07 : <<include>>
UC06 ..> UC08 : <<include>>

UC02 --> PG
UC03 --> PG
UC07 --> PG
UC09 --> PG
UC05 --> LK
UC06 --> LK
UC11 --> LK
UC12 --> LK
UC06 --> KS
UC08 --> CM
UC13 --> RD
UC13 --> LK
UC13 --> CM
UC13 --> KS

UC04 --> UA
UC06 --> UA
UC07 --> UA
UC08 --> AA
UC13 --> AA
UC14 --> AA
@enduml
```

---

## 3. Use-Case 명세

> 양식: `skills/Use_Case` (Fully-dressed). 모든 Use-Case의 **Scope는 BRS**이다.
> 모든 요청은 토큰을 검증하며(AS-01), 토큰이 무효하면 요청을 거부하고 종료한다(`*a`). 이 공통 Extension은 각 표에서 생략한다.

### 3.1 UC-01 대여소 조회

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-01 / 대여소 조회 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 이용자 앱 |
| Supporting Actors | 없음 |
| Stakeholders & Interests | 이용자: 대여소에 가기 전에 자전거·빈 거치대 유무를 정확히 알고 싶다. 지자체: 헛걸음 민원을 줄이고 싶다. |
| Trigger | 이용자가 앱에서 주변 대여소를 조회한다. |
| Preconditions | 없음 |
| Postconditions | 없음 (조회만 하며 상태를 바꾸지 않는다.) |
| Minimal Guarantee | 시스템 상태가 바뀌지 않는다. |
| Main Success Scenario | 1. 이용자 앱이 위치와 반경으로 대여소 조회를 요청한다.<br>2. BRS가 반경 안의 대여소를 찾는다.<br>3. BRS가 대여소별 대여 가능 자전거 수, 빈 거치대 수, 이용 요금을 반환한다. |
| Extensions | 2a. 반경 안에 대여소가 없는 경우:<br>　2a1. BRS가 빈 목록을 반환한다. Use-Case 종료. |
| Special Requirements | QAS-04 (확장성) |
| Technology & Data Variations | 위치는 현재 GPS 좌표 또는 이용자가 지정한 위치의 좌표 |
| Frequency of Occurrence | 피크 시 초당 약 500건 |
| Related Requirements | FR-01 |
| Open Issues | 없음 |

### 3.2 UC-02 신용카드 등록

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-02 / 신용카드 등록 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 이용자 앱 |
| Supporting Actors | 결제 대행 시스템 |
| Stakeholders & Interests | 이용자: 카드정보가 유출되지 않기를 원한다. 개인정보보호 책임자: 카드 원본을 저장하지 않기를 원한다. |
| Trigger | 이용자가 가입 시 카드 정보를 입력한다. |
| Preconditions | 이용자가 앱에 로그인되어 있다. |
| Postconditions | 이용자의 빌링키가 저장되어 있다. |
| Minimal Guarantee | 카드 원본 정보는 저장되지 않는다. |
| Main Success Scenario | 1. 이용자 앱이 카드 정보로 카드 등록을 요청한다.<br>2. BRS가 결제 대행 시스템에 카드 등록을 요청한다.<br>3. 결제 대행 시스템이 빌링키를 발급한다.<br>4. BRS가 이용자의 빌링키를 저장하고 등록 완료를 반환한다. |
| Extensions | 3a. 카드 등록이 거절된 경우:<br>　3a1. BRS가 실패 사유를 반환한다. Use-Case 종료(실패).<br>3b. 5초 안에 응답이 없는 경우:<br>　3b1. BRS가 등록 실패를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-08 (기밀성) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 가입 시 1회 (카드 변경 시 재등록) |
| Related Requirements | FR-02 |
| Open Issues | 없음 |

### 3.3 UC-03 자전거 예약

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-03 / 자전거 예약 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 이용자 앱 |
| Supporting Actors | 결제 대행 시스템 |
| Stakeholders & Interests | 이용자: 도착했을 때 자전거가 확실히 남아 있기를 원한다. PG사: 수수료가 중복 승인되지 않기를 원한다. |
| Trigger | 이용자가 대여소를 골라 예약을 요청한다. |
| Preconditions | 이용자가 로그인되어 있고 빌링키가 등록되어 있다. |
| Postconditions | 예약(만료 = 결제 시각 + 15분)이 생성되고, 자전거 1대가 `예약됨`이며, 수수료 결제가 승인되어 있다. |
| Minimal Guarantee | 결제가 승인되지 않으면 자전거는 `대여 가능`으로 남고, 수수료는 청구되지 않는다. |
| Main Success Scenario | 1. 이용자 앱이 대여소를 지정해 예약을 요청한다.<br>2. BRS가 이용자에게 미결제 요금, 유효한 예약, 진행 중인 대여가 없음을 확인한다.<br>3. BRS가 해당 대여소의 `대여 가능` 자전거 1대를 `예약됨`으로 선점한다.<br>4. BRS가 결제 대행 시스템에 예약 수수료 승인을 요청한다.<br>5. 결제 대행 시스템이 승인한다.<br>6. BRS가 예약을 생성하고 자전거 번호와 만료 시각을 반환한다. |
| Extensions | 2a. 미결제 요금·유효 예약·진행 중 대여 중 하나가 있는 경우:<br>　2a1. BRS가 거부 사유를 반환한다. Use-Case 종료(실패).<br>3a. 대여 가능 자전거가 없는 경우:<br>　3a1. BRS가 예약 불가를 반환한다. Use-Case 종료(실패).<br>5a. 결제가 거절된 경우:<br>　5a1. BRS가 자전거를 `대여 가능`으로 되돌리고 실패를 반환한다. Use-Case 종료(실패).<br>5b. 5초 안에 응답이 없는 경우:<br>　5b1. BRS가 주문번호로 결제 결과를 조회하고, 승인되어 있으면 취소를 요청한다.<br>　5b2. BRS가 자전거를 `대여 가능`으로 되돌리고 실패를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-06 (요금 정확성) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 일 대여의 일부 (피크 시 초당 수십 건 이하) |
| Related Requirements | FR-03, FR-04, FR-10 |
| Open Issues | 없음 |

### 3.4 UC-04 예약 자동 취소

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-04 / 예약 자동 취소 |
| Scope / Level | BRS / User-Goal (내부 스케줄러가 시작) |
| Primary Actor | 없음 (내부 스케줄러) |
| Supporting Actors | 이용자 앱 |
| Stakeholders & Interests | 다른 이용자: 쓰이지 않는 예약 자전거가 빨리 풀리기를 원한다. |
| Trigger | 주기 실행 시각이 된다. |
| Preconditions | 없음 |
| Postconditions | 만료된 예약은 `자동 취소`이고, 해당 자전거는 `대여 가능`이다. |
| Minimal Guarantee | 수수료는 환불되지 않으며, 만료 전 예약은 취소되지 않는다. |
| Main Success Scenario | 1. BRS가 만료 시각이 지난 `유효` 예약을 찾는다.<br>2. BRS가 각 예약을 `자동 취소`로 바꾸고 자전거를 `대여 가능`으로 되돌린다.<br>3. BRS가 이용자 앱에 예약 만료를 알린다. |
| Extensions | 1a. 만료된 예약이 없는 경우: Use-Case 종료.<br>3a. 알림 전송이 실패한 경우: 취소는 유지하고 Use-Case 종료. |
| Special Requirements | 없음 |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 1분 주기 (가정) |
| Related Requirements | FR-05 |
| Open Issues | 실행 주기는 SDD에서 확정 |

### 3.5 UC-05 자전거 대여

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-05 / 자전거 대여 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 이용자 앱 |
| Supporting Actors | 거치대 잠금장치 |
| Stakeholders & Interests | 이용자: QR 스캔 후 바로 자전거를 꺼내고 싶다. 정비 기사: 파손 자전거가 대여되지 않기를 원한다. |
| Trigger | 이용자가 자전거의 QR 코드를 스캔한다. |
| Preconditions | 이용자가 로그인되어 있다. 자전거가 거치대에 잠긴 상태로 거치되어 있다. |
| Postconditions | 대여 기록(이용자, 자전거, 대여소, 대여 시각)이 생성되고 자전거가 `대여 중`이며 거치대 현황이 갱신되어 있다. 본인 예약이면 예약이 `이용 완료`이다. |
| Minimal Guarantee | 잠금 해제가 확인되지 않으면 대여 기록이 생기지 않는다. |
| Main Success Scenario | 1. 이용자 앱이 QR 코드 정보로 대여를 요청한다.<br>2. BRS가 이용자에게 미결제 요금과 진행 중인 대여가 없음을 확인한다.<br>3. BRS가 자전거가 `대여 가능`임을 확인하고 대여를 승인한다.<br>4. BRS가 거치대 잠금장치에 잠금 해제를 명령한다.<br>5. 거치대 잠금장치가 해제 성공을 응답한다.<br>6. BRS가 대여 기록을 생성하고 자전거를 `대여 중`으로 바꾸고 거치대 현황을 갱신한다.<br>7. BRS가 대여 완료를 반환한다. |
| Extensions | 2a. 미결제 요금 또는 진행 중인 대여가 있는 경우:<br>　2a1. BRS가 거부 사유와 미결제 납부 안내를 반환한다. Use-Case 종료(실패).<br>3a. 자전거가 이용자 본인의 `예약됨`이고 만료 전인 경우:<br>　3a1. BRS가 예약을 `이용 완료`로 바꾸고 수수료를 요금 차감 대상으로 기록한다. Step 4로 계속.<br>3b. 자전거가 `정비 필요`·`재배치 중`이거나 다른 이용자의 `예약됨`인 경우:<br>　3b1. BRS가 거부 사유를 반환한다. Use-Case 종료(실패).<br>5a. 실패를 응답하거나 1초 안에 응답이 없는 경우:<br>　5a1. BRS가 대여 승인을 취소하고 잠금장치를 고장 의심으로 기록한다.<br>　5a2. BRS가 대여 실패를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-01 (대여 응답 시간), QAS-03 (파손 자전거 차단), QAS-05 (가용성) |
| Technology & Data Variations | QR 코드에는 자전거 ID가 들어 있다. |
| Frequency of Occurrence | 일 약 50만 건, 피크 시 초당 50건 |
| Related Requirements | FR-11, FR-12, FR-13 |
| Open Issues | 없음 |

### 3.6 UC-06 자전거 반납

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-06 / 자전거 반납 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 인식 리더기 |
| Supporting Actors | 거치대 잠금장치, 키오스크, 이용자 앱 |
| Stakeholders & Interests | 이용자: 어느 대여소에서나 빠르게 반납하고 확정을 확인하고 싶다. 지자체: 반납 누락으로 인한 요금 분쟁이 없기를 원한다. |
| Trigger | 이용자가 `대여 중` 자전거를 빈 거치대에 꽂는다. |
| Preconditions | 자전거가 `대여 중`이고, 거치대가 비어 있다. |
| Postconditions | 대여 기록에 반납 대여소와 반납 확정 시각이 저장되고, 자전거가 `대여 가능`(파손 시 `정비 필요`)이며, 거치대 현황이 갱신되어 있다. |
| Minimal Guarantee | 잠금이 확인되지 않으면 반납을 확정하지 않는다. 같은 반납은 한 번만 처리된다. |
| Main Success Scenario | 1. 인식 리더기가 자전거 태그 인식을 보고한다.<br>2. BRS가 자전거가 `대여 중`임을 확인한다.<br>3. BRS가 거치대 잠금장치에 잠금을 명령한다.<br>4. 거치대 잠금장치가 잠금 성공을 응답한다.<br>5. BRS가 잠금 확인 시각으로 반납을 확정하고, 자전거를 `대여 가능`으로 바꾸고, 거치대 현황을 갱신한다.<br>6. BRS가 키오스크와 이용자 앱에 반납 확정을 알린다.<br>7. BRS가 이용 요금을 결제한다. (UC-07 include)<br>8. BRS가 반납 자전거 파손 점검을 수행한다. (UC-08 include) |
| Extensions | 1a. 이미 처리된 중복 보고인 경우:<br>　1a1. BRS가 보고를 무시한다. Use-Case 종료.<br>2a. 자전거가 `재배치 중`인 경우: UC-12로 처리한다.<br>4a. 실패를 응답하거나 1초 안에 응답이 없는 경우:<br>　4a1. BRS가 잠금을 1회 다시 명령한다. 성공하면 Step 5로 계속.<br>　4a2. 다시 실패하면 BRS가 잠금장치를 고장 의심으로 기록하고, 키오스크와 이용자 앱에 다른 거치대 반납을 안내한다. Use-Case 종료(반납 미확정).<br>6a. 키오스크 표시가 실패한 경우: 반납 확정에는 영향 없이 Step 7로 계속. |
| Special Requirements | QAS-02 (반납 응답 시간), QAS-05 (가용성), QAS-06 (요금 정확성) |
| Technology & Data Variations | 인식 리더기는 통신이 불안정하면 같은 결과를 재전송할 수 있다. |
| Frequency of Occurrence | 일 약 50만 건, 피크 시 초당 50건 |
| Related Requirements | FR-14, FR-15, FR-18 |
| Open Issues | 없음 |

### 3.7 UC-07 이용 요금 결제

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-07 / 이용 요금 결제 |
| Scope / Level | BRS / Sub-function (UC-06에 include) |
| Primary Actor | 없음 (UC-06에서 시작) |
| Supporting Actors | 결제 대행 시스템, 이용자 앱 |
| Stakeholders & Interests | 이용자: 정확히 한 번만 청구되기를 원한다. PG사: 중복 승인 분쟁이 없기를 원한다. 지자체: 요금 누락이 없기를 원한다. |
| Trigger | UC-06에서 반납이 확정된다. |
| Preconditions | 반납 확정 시각이 저장되어 있다. |
| Postconditions | 결제가 승인되었거나, 미결제 요금으로 등록되어 있다. |
| Minimal Guarantee | 대여 1건당 주문번호는 1개이며, 같은 주문번호로 두 번 승인되지 않는다. 결제 결과가 불확실해도 요금은 버려지지 않는다. |
| Main Success Scenario | 1. BRS가 대여 시각부터 반납 확정 시각까지의 요금을 계산하고 예약 수수료를 차감한다.<br>2. BRS가 대여 건의 주문번호로 결제 대행 시스템에 승인을 요청한다.<br>3. 결제 대행 시스템이 승인한다.<br>4. BRS가 결제를 기록하고 이용자 앱에 결제 완료를 알린다. |
| Extensions | 1a. 요금이 0원 이하인 경우: 결제를 요청하지 않고 Use-Case 종료.<br>3a. 결제가 거절된 경우:<br>　3a1. BRS가 미결제 요금으로 등록하여 새 대여·예약을 제한한다.<br>　3a2. BRS가 이용자 앱에 결제 실패를 알린다. Use-Case 종료.<br>3b. 5초 안에 응답이 없는 경우:<br>　3b1. BRS가 주문번호로 결제 결과를 조회한다. 승인되어 있으면 Step 4로 계속.<br>　3b2. 결과를 알 수 없으면 같은 주문번호로 재시도 대기열에 등록한다. Use-Case 종료. |
| Special Requirements | QAS-06 (요금 정확성) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 반납 1건당 1회 (피크 시 초당 50건) |
| Related Requirements | FR-06, FR-07, FR-08, FR-10 |
| Open Issues | 재시도 주기와 최대 대기 시간은 SDD에서 확정 |

### 3.8 UC-08 반납 자전거 파손 점검

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-08 / 반납 자전거 파손 점검 |
| Scope / Level | BRS / Sub-function (UC-06에 include) |
| Primary Actor | 없음 (UC-06에서 시작) |
| Supporting Actors | 거치대 카메라, 관리자 앱 |
| Stakeholders & Interests | 정비 기사: 파손 자전거가 빠르게 표시되기를 원한다. 이용자: 파손 자전거를 빌리지 않기를 원한다. |
| Trigger | UC-06에서 반납이 확정된다. |
| Preconditions | 반납된 자전거가 거치대에 잠겨 있다. |
| Postconditions | 자전거가 `대여 가능` 또는 `정비 필요`이고 점검 결과가 기록되어 있다. |
| Minimal Guarantee | 점검이 끝나지 않은 파손 자전거는 대여되지 않는다. 파손 여부는 요금에 영향을 주지 않는다. |
| Main Success Scenario | 1. BRS가 거치대 카메라에 촬영을 요청한다.<br>2. 거치대 카메라가 이미지를 보낸다.<br>3. BRS가 타이어 펑크, 체인 이탈, 부품 파손 여부를 판정하고 결과를 기록한다. |
| Extensions | 3a. 파손으로 판정된 경우:<br>　3a1. BRS가 자전거를 `정비 필요`로 바꾼다.<br>　3a2. BRS가 관리자 앱에 정비 필요 자전거를 알린다. Use-Case 종료.<br>2a. 2초 안에 이미지가 오지 않는 경우:<br>　2a1. BRS가 카메라를 고장 의심으로 기록하고 자전거를 `정비 필요`로 바꾼다.<br>　2a2. BRS가 관리자 앱에 장비 고장을 알린다. Use-Case 종료. |
| Special Requirements | QAS-03 (파손 자전거 차단) |
| Technology & Data Variations | 판정 알고리즘(규칙 기반/AI)은 SDD에서 정한다. |
| Frequency of Occurrence | 반납 1건당 1회 |
| Related Requirements | FR-16, FR-17 |
| Open Issues | 판정 방식에 AI를 쓰면 `skills/AI_System_QA` 품질속성을 추가 검토 |

### 3.9 UC-09 미결제 요금 결제

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-09 / 미결제 요금 결제 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 이용자 앱 |
| Supporting Actors | 결제 대행 시스템 |
| Stakeholders & Interests | 이용자: 미결제를 해결하고 다시 대여하고 싶다. 지자체: 요금이 회수되기를 원한다. |
| Trigger | 이용자가 미결제 요금 납부를 요청한다. |
| Preconditions | 이용자가 로그인되어 있다. |
| Postconditions | 미결제 요금이 승인되고 대여·예약 제한이 풀려 있다. |
| Minimal Guarantee | 결제가 승인되지 않으면 제한이 유지된다. 같은 요금이 두 번 승인되지 않는다. |
| Main Success Scenario | 1. 이용자 앱이 미결제 요금 결제를 요청한다.<br>2. BRS가 미결제 요금을 확인한다.<br>3. BRS가 원래 대여 건의 주문번호로 결제 대행 시스템에 승인을 요청한다.<br>4. 결제 대행 시스템이 승인한다.<br>5. BRS가 미결제를 해제하고 결제 완료를 반환한다. |
| Extensions | 2a. 미결제 요금이 없는 경우: BRS가 결제할 요금이 없음을 반환한다. Use-Case 종료.<br>4a. 거절되거나 5초 안에 응답이 없는 경우:<br>　4a1. BRS가 결제 실패를 반환한다(제한 유지). Use-Case 종료(실패). |
| Special Requirements | QAS-06 (요금 정확성) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 낮음 |
| Related Requirements | FR-09, FR-10 |
| Open Issues | 없음 |

### 3.10 UC-10 대여소·장비 현황 조회

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-10 / 대여소·장비 현황 조회 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 관리자 앱 |
| Supporting Actors | 없음 |
| Stakeholders & Interests | 관리자: 전국 현황과 고장을 한눈에 보고 싶다. 개인정보보호 책임자: 권한 없는 조회를 막고 기록하기를 원한다. |
| Trigger | 관리자가 지역을 골라 현황을 조회한다. |
| Preconditions | 관리자가 로그인되어 있다. |
| Postconditions | 접근 기록(관리자, 지역, 시각)이 저장되어 있다. |
| Minimal Guarantee | 권한 없는 요청에는 데이터를 반환하지 않는다. |
| Main Success Scenario | 1. 관리자 앱이 지역을 지정해 현황을 요청한다.<br>2. BRS가 관리자의 조회 권한을 확인한다.<br>3. BRS가 대여소별 거치대 수, 거치된 자전거 수, 빈 거치대 수, 고장 장비, 정비 필요 자전거를 모은다.<br>4. BRS가 접근 기록을 저장하고 현황을 반환한다. |
| Extensions | 2a. 권한이 없는 경우: BRS가 조회 거부를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-08 (기밀성·책임추적성) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 동시 접속 관리자 최대 약 40명 |
| Related Requirements | FR-19 |
| Open Issues | 없음 |

### 3.11 UC-11 거치대 원격 잠금/해제

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-11 / 거치대 원격 잠금/해제 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 관리자 앱 |
| Supporting Actors | 거치대 잠금장치 |
| Stakeholders & Interests | 관리자: 현장에 가지 않고 거치대를 제어하고 싶다. 재배치 기사: 재배치할 자전거를 바로 꺼내고 싶다. |
| Trigger | 관리자가 거치대를 원격 잠금 또는 해제한다. |
| Preconditions | 관리자가 로그인되어 있고 제어 권한이 있다. |
| Postconditions | 잠금장치가 요청 상태이고, 재배치용 해제이면 자전거가 `재배치 중`이며 거치대 현황이 갱신되어 있다. |
| Minimal Guarantee | 잠금장치가 실패하면 자전거·거치대 상태를 바꾸지 않는다. |
| Main Success Scenario | 1. 관리자 앱이 거치대 원격 해제(재배치 여부 포함)를 요청한다.<br>2. BRS가 거치대 잠금장치에 해제를 명령한다.<br>3. 거치대 잠금장치가 성공을 응답한다.<br>4. BRS가 재배치용이면 자전거를 `재배치 중`으로 기록하고 거치대 현황을 갱신한다.<br>5. BRS가 결과를 반환한다. |
| Extensions | 1a. 원격 잠금을 요청한 경우:<br>　1a1. BRS가 잠금장치에 잠금을 명령하고 결과를 반환한다. Use-Case 종료.<br>3a. 실패하거나 1초 안에 응답이 없는 경우:<br>　3a1. BRS가 잠금장치를 고장 의심으로 기록하고 실패를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-08 (권한 확인) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 낮음 (재배치·장애 대응 시) |
| Related Requirements | FR-20, FR-21 |
| Open Issues | 없음 |

### 3.12 UC-12 재배치 자전거 거치

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-12 / 재배치 자전거 거치 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 인식 리더기 |
| Supporting Actors | 거치대 잠금장치 |
| Stakeholders & Interests | 관리자: 재배치 결과가 현황에 바로 반영되기를 원한다. 이용자: 재배치로 요금이 청구되지 않기를 원한다. |
| Trigger | 재배치 기사가 `재배치 중` 자전거를 다른 대여소 거치대에 꽂는다. |
| Preconditions | 자전거가 `재배치 중`이고, 거치대가 비어 있다. |
| Postconditions | 자전거가 해당 대여소에 거치되어 `대여 가능`이고, 거치대 현황이 갱신되어 있다. 요금은 정산되지 않는다. |
| Minimal Guarantee | 재배치 자전거에 대해 요금을 청구하지 않는다. |
| Main Success Scenario | 1. 인식 리더기가 자전거 태그 인식을 보고한다.<br>2. BRS가 자전거가 `재배치 중`임을 확인한다.<br>3. BRS가 거치대 잠금장치에 잠금을 명령한다.<br>4. 거치대 잠금장치가 성공을 응답한다.<br>5. BRS가 요금 정산 없이 거치를 반영하고 자전거를 `대여 가능`으로 바꾼다. |
| Extensions | 1a. 중복 보고인 경우: 무시한다. Use-Case 종료.<br>4a. 실패하거나 1초 안에 응답이 없는 경우:<br>　4a1. BRS가 잠금장치를 고장 의심으로 기록한다. 자전거는 `재배치 중`으로 유지한다. Use-Case 종료(실패). |
| Special Requirements | 없음 |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 재배치 작업 시 |
| Related Requirements | FR-22 |
| Open Issues | 없음 |

### 3.13 UC-13 장비 상태 감시

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-13 / 장비 상태 감시 |
| Scope / Level | BRS / User-Goal (내부 스케줄러가 시작) |
| Primary Actor | 없음 (내부 스케줄러) |
| Supporting Actors | 인식 리더기, 거치대 잠금장치, 거치대 카메라, 키오스크, 관리자 앱 |
| Stakeholders & Interests | 관리자: 민원 전에 고장을 알고 싶다. 정비 기사: 고장 장비 위치를 정확히 알고 싶다. |
| Trigger | 주기 실행 시각이 된다. |
| Preconditions | 없음 |
| Postconditions | 모든 장비의 최신 상태와 수집 시각이 기록되어 있고, 새 고장은 관리자에게 통보되어 있다. |
| Minimal Guarantee | 같은 고장을 반복해서 통보하지 않는다. |
| Main Success Scenario | 1. BRS가 각 장비에 상태를 조회한다.<br>2. 각 장비가 상태(정상/고장)를 응답한다.<br>3. BRS가 장비 상태와 수집 시각을 기록한다.<br>4. BRS가 새로 감지한 고장 장비 목록을 관리자 앱에 알린다. |
| Extensions | 2a. 장비가 응답하지 않는 경우: 고장으로 판정하고 Step 3으로 계속.<br>4a. 새 고장이 없는 경우: Use-Case 종료.<br>*a. 고장으로 기록된 장비가 정상을 응답한 경우: 복구로 기록한다. |
| Special Requirements | QAS-07 (고장 탐지 시간) |
| Technology & Data Variations | 대여 중 발생한 잠금장치·카메라 무응답(UC-05, 06, 08)도 고장 의심으로 함께 반영한다. |
| Frequency of Occurrence | 전국 장비 200만 대, 수집 주기는 10분 이내 탐지를 만족하도록 설정 |
| Related Requirements | FR-23 |
| Open Issues | 수집 주기는 SDD에서 확정 |

### 3.14 UC-14 재배치 추천

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-14 / 재배치 추천 |
| Scope / Level | BRS / User-Goal (내부 스케줄러가 시작) |
| Primary Actor | 없음 (내부 스케줄러) |
| Supporting Actors | 관리자 앱 |
| Stakeholders & Interests | 관리자: 재배치가 필요한 대여소를 근거와 함께 알고 싶다. 재배치 기사: 꼭 필요한 곳으로만 가고 싶다. |
| Trigger | 주기 실행 시각이 된다. |
| Preconditions | 대여소별 최소 자전거 기준이 설정되어 있다. |
| Postconditions | 추천 결과(대여소, 사유, 시각)가 기록되어 있다. |
| Minimal Guarantee | 시스템 상태(자전거·거치대)를 바꾸지 않는다. |
| Main Success Scenario | 1. BRS가 대여 가능 자전거가 설정 기준 미만이거나 빈 거치대가 10% 미만인 대여소를 찾는다.<br>2. BRS가 추천 결과를 기록한다.<br>3. BRS가 관리자 앱에 재배치 추천 목록을 알린다. |
| Extensions | 1a. 대상 대여소가 없는 경우: Use-Case 종료. |
| Special Requirements | 없음 |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 10분 주기 (가정) |
| Related Requirements | FR-24 |
| Open Issues | 작업 지시는 시스템 밖 오프라인으로 한다 (OC-03). |

### 3.15 UC-15 운영 기준 설정

| 항목 | 내용 |
|---|---|
| Use-Case ID / Name | UC-15 / 운영 기준 설정 |
| Scope / Level | BRS / User-Goal |
| Primary Actor | 관리자 앱 |
| Supporting Actors | 없음 |
| Stakeholders & Interests | 관리자: 대여소 특성에 맞게 기준을 바꾸고 싶다. 지자체: 요금 정책을 반영하고 싶다. |
| Trigger | 관리자가 기준·요금 설정을 바꾼다. |
| Preconditions | 관리자가 로그인되어 있고 설정 권한이 있다. |
| Postconditions | 새 설정이 저장되어 이후 요금 계산·예약·재배치 추천에 적용된다. |
| Minimal Guarantee | 잘못된 값은 저장되지 않으며 기존 설정이 유지된다. 이미 진행 중인 대여·예약의 요금은 바뀌지 않는다. |
| Main Success Scenario | 1. 관리자 앱이 설정값(대여소별 최소 자전거 기준, 요금 단가, 예약 수수료)을 보낸다.<br>2. BRS가 권한과 값의 유효성을 확인한다.<br>3. BRS가 설정을 저장하고 완료를 반환한다. |
| Extensions | 2a. 권한이 없거나 값이 잘못된 경우: BRS가 거부 사유를 반환한다. Use-Case 종료(실패). |
| Special Requirements | QAS-08 (권한 확인) |
| Technology & Data Variations | 없음 |
| Frequency of Occurrence | 낮음 |
| Related Requirements | FR-25 |
| Open Issues | 없음 |

---

## 4. SSD (System Sequence Diagram)

**표기 규칙** (`skills/SSD`)
- BRS는 하나의 Black-Box(`:BRS`)로 표현한다.
- **굵은 선(→ BRS)으로 들어오는 메시지만 System Operation**이다. BRS가 외부 Entity를 호출하는 메시지는 SRS 4.1절에 정의된 외부 API이며 System Operation이 아니다.
- 모든 이용자·관리자 요청은 `token`을 포함하며, BRS 내부에서 검증한다(AS-01). 검증 실패 시 거부하는 흐름은 모든 SSD에 공통이므로 생략한다.
- `[ ]`는 BRS 내부 처리(System Operation 아님)를 설명하는 Note이다.

### 4.1 UC-01 대여소 조회

```plantuml
@startuml
title SSD UC-01 대여소 조회
actor "이용자 앱" as UA
participant ":BRS" as S

UA -> S : searchStations(token, location, radius)
note right of S : 반경 내 대여소별\n대여 가능 수·빈 거치대 수·요금 조회
S --> UA : stationList
@enduml
```

### 4.2 UC-02 신용카드 등록

```plantuml
@startuml
title SSD UC-02 신용카드 등록
actor "이용자 앱" as UA
participant ":BRS" as S
participant "결제 대행 시스템" as PG <<system>>

UA -> S : registerCard(token, cardInfo)
S -> PG : registerCard(userId, cardInfo)
alt 등록 성공
  PG --> S : billingKey
  note right of S : 빌링키만 저장 (카드 원본 저장 안 함)
  S --> UA : 등록 완료
else 등록 실패
  PG --> S : 실패 사유
  S --> UA : 등록 실패(사유)
end
@enduml
```

### 4.3 UC-03 자전거 예약

```plantuml
@startuml
title SSD UC-03 자전거 예약
actor "이용자 앱" as UA
participant ":BRS" as S
participant "결제 대행 시스템" as PG <<system>>

UA -> S : reserveBike(token, stationId)
alt 미결제 요금·유효 예약·진행 중 대여가 있거나 대여 가능 자전거 없음
  S --> UA : 예약 거부(사유)
else 예약 가능
  note right of S : 대여 가능 자전거 1대를\n'예약됨'으로 선점
  S -> PG : approve(orderId, billingKey, fee)
  alt 승인
    PG --> S : APPROVED(approvalNo)
    note right of S : 예약 생성\n(만료 = 결제 시각 + 15분)
    S --> UA : reservation(bikeId, expiresAt)
  else 거절
    PG --> S : DECLINED(reason)
    note right of S : 자전거를 '대여 가능'으로 복귀
    S --> UA : 예약 실패(사유)
  else 5초 내 무응답
    S -> PG : query(orderId)
    PG --> S : 결제 결과
    opt 승인되어 있음
      S -> PG : cancel(orderId)
      PG --> S : CANCELED
    end
    note right of S : 자전거를 '대여 가능'으로 복귀
    S --> UA : 예약 실패(결제 지연)
  end
end
@enduml
```

### 4.4 UC-04 예약 자동 취소 (내부 스케줄러)

```plantuml
@startuml
title SSD UC-04 예약 자동 취소
participant ":BRS" as S
actor "이용자 앱" as UA

note over S : [주기 실행] 만료 시각이 지난 '유효' 예약 탐색
loop 만료된 예약마다
  note right of S : 예약 '자동 취소', 자전거 '대여 가능'\n수수료 환불 없음
  S -> UA : notifyUser(userId, RESERVATION_EXPIRED, reservationId)
end
@enduml
```

### 4.5 UC-05 자전거 대여

```plantuml
@startuml
title SSD UC-05 자전거 대여
actor "이용자 앱" as UA
participant ":BRS" as S
participant "거치대 잠금장치" as LK <<system>>

UA -> S : rentBike(token, qrCode)
alt 미결제 요금·진행 중 대여 있음, 또는 자전거가 '정비 필요'·'재배치 중'·타인 '예약됨'
  S --> UA : 대여 거부(사유)
else 대여 승인
  note right of S : 본인 예약이면 예약 '이용 완료'\n(수수료를 요금 차감 대상으로 기록)
  S -> LK : unlock(dockId)
  alt OK (1초 이내)
    LK --> S : OK
    note right of S : 대여 기록 생성, 자전거 '대여 중'\n거치대 현황 갱신
    S --> UA : 대여 완료(rentalId, 대여 시각)
  else FAIL 또는 1초 내 무응답
    LK --> S : FAIL
    note right of S : 대여 승인 취소\n잠금장치 고장 의심 기록
    S --> UA : 대여 실패(사유)
  end
end
@enduml
```

### 4.6 UC-06 자전거 반납 (UC-07, UC-08 포함)

```plantuml
@startuml
title SSD UC-06 자전거 반납
actor "인식 리더기" as RD
participant ":BRS" as S
participant "거치대 잠금장치" as LK <<system>>
participant "키오스크" as KS <<system>>
actor "이용자 앱" as UA

RD -> S : reportTag(dockId, bikeTagId)
S --> RD : ACK
alt 이미 처리된 중복 보고
  note right of S : 무시 (FR-18)
else 자전거가 '대여 중'
  S -> LK : lock(dockId)
  alt OK
    LK --> S : OK
    note right of S : 반납 확정 (확정 시각 = 잠금 확인 시각)\n자전거 '대여 가능', 거치대 현황 갱신
    S -> KS : display(dockId, RETURN_CONFIRMED)
    S -> UA : notifyUser(userId, RETURN_CONFIRMED, rentalId)
    ref over S, UA : UC-07 이용 요금 결제
    ref over S : UC-08 반납 자전거 파손 점검
  else FAIL 또는 1초 내 무응답 (1회 재시도 후)
    note right of S : 잠금장치 고장 의심 기록\n반납 미확정
    S -> KS : display(dockId, USE_OTHER_DOCK)
    S -> UA : notifyUser(userId, RETURN_FAILED, rentalId)
  end
end
@enduml
```

> 자전거가 `재배치 중`이면 UC-12로 처리한다.

### 4.7 UC-07 이용 요금 결제 (UC-06에 포함)

```plantuml
@startuml
title SSD UC-07 이용 요금 결제
participant ":BRS" as S
participant "결제 대행 시스템" as PG <<system>>
actor "이용자 앱" as UA

note over S : 요금 = 대여~반납 확정 시간 기준 요금 - 예약 수수료\norderId = 대여 건마다 1개 (중복 청구 방지 키)
S -> PG : approve(orderId, billingKey, amount)
alt 승인
  PG --> S : APPROVED(approvalNo)
  S -> UA : notifyUser(userId, PAYMENT_COMPLETED, amount)
else 거절
  PG --> S : DECLINED(reason)
  note right of S : 미결제 요금 등록 → 새 대여·예약 제한
  S -> UA : notifyUser(userId, PAYMENT_FAILED, amount)
else 5초 내 무응답
  S -> PG : query(orderId)
  alt APPROVED
    PG --> S : APPROVED
    S -> UA : notifyUser(userId, PAYMENT_COMPLETED, amount)
  else NOT_FOUND 또는 PG 장애
    note right of S : 같은 orderId로 재시도 대기열에 등록\n(같은 orderId 재요청 → 이중 승인 없음)
  end
end
@enduml
```

> 요금이 0원 이하(예약 수수료 ≥ 이용 요금)이면 결제를 요청하지 않는다.

### 4.8 UC-08 반납 자전거 파손 점검 (UC-06에 포함)

```plantuml
@startuml
title SSD UC-08 반납 자전거 파손 점검
participant ":BRS" as S
participant "거치대 카메라" as CM <<system>>
actor "관리자 앱" as AA

S -> CM : capture(dockId)
alt 2초 이내 이미지 수신
  CM --> S : image
  note right of S : 타이어 펑크·체인 이탈·부품 파손 판정
  opt 파손 판정
    note right of S : 자전거 '정비 필요' (대여 차단)\n요금에는 반영하지 않음
    S -> AA : notifyAdmin(BIKE_NEEDS_MAINTENANCE, bikeId, stationId)
  end
else 무응답 / 고장
  note right of S : 카메라 고장 의심 기록\n자전거 '정비 필요' (점검 불가 → 안전 측 처리)
  S -> AA : notifyAdmin(DEVICE_FAULT, cameraId)
end
@enduml
```

### 4.9 UC-09 미결제 요금 결제

```plantuml
@startuml
title SSD UC-09 미결제 요금 결제
actor "이용자 앱" as UA
participant ":BRS" as S
participant "결제 대행 시스템" as PG <<system>>

UA -> S : payOutstanding(token)
alt 미결제 요금 없음
  S --> UA : 결제할 요금 없음
else 미결제 요금 있음
  S -> PG : approve(orderId, billingKey, amount)
  note right of S : orderId는 원래 대여 건의 주문번호
  alt 승인
    PG --> S : APPROVED(approvalNo)
    note right of S : 미결제 해제 → 대여·예약 제한 해제
    S --> UA : 결제 완료
  else 거절 또는 무응답
    PG --> S : DECLINED(reason)
    S --> UA : 결제 실패(사유)
  end
end
@enduml
```

### 4.10 UC-10 대여소·장비 현황 조회

```plantuml
@startuml
title SSD UC-10 대여소·장비 현황 조회
actor "관리자 앱" as AA
participant ":BRS" as S

AA -> S : getStationStatus(token, region)
alt 조회 권한 없음
  S --> AA : 조회 거부
else
  note right of S : 대여소별 거치대 수·거치된 자전거 수·빈 거치대 수\n고장 장비·정비 필요 자전거 조회\n접근 기록 저장
  S --> AA : stationStatusList
end
@enduml
```

### 4.11 UC-11 거치대 원격 잠금/해제

```plantuml
@startuml
title SSD UC-11 거치대 원격 잠금/해제
actor "관리자 앱" as AA
participant ":BRS" as S
participant "거치대 잠금장치" as LK <<system>>

alt 원격 해제
  AA -> S : remoteUnlock(token, dockId, forRelocation)
  S -> LK : unlock(dockId)
  LK --> S : OK / FAIL
  opt OK 이고 forRelocation = true
    note right of S : 자전거 '재배치 중' 기록\n거치대 현황 갱신
  end
  S --> AA : 결과
else 원격 잠금
  AA -> S : remoteLock(token, dockId)
  S -> LK : lock(dockId)
  LK --> S : OK / FAIL
  S --> AA : 결과
end
@enduml
```

### 4.12 UC-12 재배치 자전거 거치

```plantuml
@startuml
title SSD UC-12 재배치 자전거 거치
actor "인식 리더기" as RD
participant ":BRS" as S
participant "거치대 잠금장치" as LK <<system>>

RD -> S : reportTag(dockId, bikeTagId)
S --> RD : ACK
note right of S : 자전거가 '재배치 중'임을 확인
S -> LK : lock(dockId)
alt OK
  LK --> S : OK
  note right of S : 요금 정산 없이 해당 대여소에 거치 반영\n자전거 '대여 가능', 거치대 현황 갱신
else FAIL 또는 무응답
  note right of S : 잠금장치 고장 의심 기록\n자전거는 '재배치 중' 유지
end
@enduml
```

### 4.13 UC-13 장비 상태 감시 (내부 스케줄러)

```plantuml
@startuml
title SSD UC-13 장비 상태 감시
participant ":BRS" as S
participant "인식 리더기" as RD <<system>>
participant "거치대 잠금장치" as LK <<system>>
participant "거치대 카메라" as CM <<system>>
participant "키오스크" as KS <<system>>
actor "관리자 앱" as AA

note over S : [주기 실행] 전국 장비 상태 수집
loop 장비마다
  S -> RD : getStatus(deviceId)
  RD --> S : NORMAL / FAULT(code)
  S -> LK : getStatus(deviceId)
  LK --> S : NORMAL / FAULT(code)
  S -> CM : getStatus(deviceId)
  CM --> S : NORMAL / FAULT(code)
  S -> KS : getStatus(deviceId)
  KS --> S : NORMAL / FAULT(code)
end
note right of S : FAULT 응답 또는 무응답 → 고장으로 판정\n(이미 통보한 고장은 다시 알리지 않음)
opt 새 고장 감지
  S -> AA : notifyAdmin(DEVICE_FAULT, deviceList)
end
@enduml
```

### 4.14 UC-14 재배치 추천 (내부 스케줄러)

```plantuml
@startuml
title SSD UC-14 재배치 추천
participant ":BRS" as S
actor "관리자 앱" as AA

note over S : [주기 실행] 대여 가능 자전거 < 관리자 설정 기준\n또는 빈 거치대 < 10% 인 대여소 검색
opt 대상 대여소 있음
  S -> AA : notifyAdmin(RELOCATION_RECOMMENDED, stationList)
end
@enduml
```

### 4.15 UC-15 운영 기준 설정

```plantuml
@startuml
title SSD UC-15 운영 기준 설정
actor "관리자 앱" as AA
participant ":BRS" as S

AA -> S : configure(token, settings)
note right of S : settings = 대여소별 최소 자전거 기준,\n요금 단가, 예약 수수료
alt 권한 없음 또는 값 오류
  S --> AA : 설정 거부(사유)
else
  S --> AA : 설정 완료
end
@enduml
```

---

## 5. System Operations (External Interface)

SSD에서 외부 Actor가 BRS에 보내는 메시지만 모은 것이다. 이것이 BRS가 외부에 제공하는 인터페이스이며, SDD에서 Sequence Diagram의 시작 메시지가 된다. SRS 4.2절과 일치한다.

| # | System Operation | 호출자 | 출력 | UC |
|---|---|---|---|---|
| SO-01 | `searchStations(token, location, radius)` | 이용자 앱 | 대여소 목록 (대여 가능 수, 빈 거치대 수, 요금) | UC-01 |
| SO-02 | `registerCard(token, cardInfo)` | 이용자 앱 | 등록 결과 | UC-02 |
| SO-03 | `reserveBike(token, stationId)` | 이용자 앱 | 예약 정보(bikeId, expiresAt) / 거부 사유 | UC-03 |
| SO-04 | `rentBike(token, qrCode)` | 이용자 앱 | 대여 결과(rentalId) / 거부 사유 | UC-05 |
| SO-05 | `payOutstanding(token)` | 이용자 앱 | 결제 결과 | UC-09 |
| SO-06 | `reportTag(dockId, bikeTagId)` | 인식 리더기 | ACK | UC-06, UC-12 |
| SO-07 | `getStationStatus(token, region)` | 관리자 앱 | 대여소별 현황 목록 | UC-10 |
| SO-08 | `remoteLock(token, dockId)` | 관리자 앱 | 결과 | UC-11 |
| SO-09 | `remoteUnlock(token, dockId, forRelocation)` | 관리자 앱 | 결과 | UC-11 |
| SO-10 | `configure(token, settings)` | 관리자 앱 | 결과 | UC-15 |

### 5.1 SSD에서 사용한 외부 API (System Operation 아님)

SRS 4.1절에 정의된 API만 사용했다.

| 외부 Entity | API | 사용 UC |
|---|---|---|
| 결제 대행 시스템 | `registerCard`, `approve`, `cancel`, `query` | UC-02, UC-03, UC-07, UC-09 |
| 거치대 잠금장치 | `lock`, `unlock`, `getStatus` | UC-05, UC-06, UC-11, UC-12, UC-13 |
| 거치대 카메라 | `capture`, `getStatus` | UC-08, UC-13 |
| 키오스크 | `display`, `getStatus` | UC-06, UC-13 |
| 인식 리더기 | `getStatus` | UC-13 |
| 이용자 앱 | `notifyUser` | UC-04, UC-06, UC-07 |
| 관리자 앱 | `notifyAdmin` | UC-08, UC-13, UC-14 |

---

## 6. Domain Model

> 양식: `skills/Domain_Model` (RUP). 내부 개념은 Use-Case 명세의 명사에서 도출하고, 외부 개념은 Use-Case Diagram의 Actor 7개와 같다. 속성만 표기하며 연산은 SDD에서 정한다.
> 이용자·관리자는 앱(외부 Actor)과 구분되는 **BRS가 보관하는 계정 정보**이므로 내부 개념이다.

```plantuml
@startuml
hide methods
hide circle
skinparam packageStyle rectangle

package "외부 (System Context Boundary 밖)" #EEEEEE {
  class "이용자 앱" as UserApp <<actor>>
  class "관리자 앱" as AdminApp <<actor>>
  class "결제 대행 시스템" as PaymentGateway <<actor>>
  class "인식 리더기" as TagReader <<actor>>
  class "거치대 잠금장치" as DockLock <<actor>>
  class "거치대 카메라" as DockCamera <<actor>>
  class "키오스크" as Kiosk <<actor>>
}

package "BRS (System 내부)" {
  class "이용자" as User {
    userId
    billingKey
    대여제한여부
  }
  class "관리자" as Admin {
    adminId
    역할
  }
  class "대여소" as Station {
    stationId
    이름
    위치
    최소자전거기준
  }
  class "거치대" as Dock {
    dockId
  }
  class "자전거" as Bike {
    bikeId
    tagId
    qrCode
    상태
  }
  class "예약" as Reservation {
    reservationId
    결제시각
    만료시각
    상태
  }
  class "대여 기록" as Rental {
    rentalId
    대여시각
    반납확정시각
    이용요금
  }
  class "결제" as Payment {
    orderId
    유형
    금액
    상태
    approvalNo
  }
  class "요금 정책" as FeePolicy {
    기본요금
    단위시간요금
    예약수수료
  }
  class "장비 상태" as DeviceStatus {
    deviceId
    장비종류
    상태
    마지막수집시각
  }
  class "파손 점검 결과" as Inspection {
    점검시각
    판정
    파손유형
  }
  class "재배치 추천" as Recommendation {
    추천시각
    사유
  }
  class "접근 기록" as AccessLog {
    접근시각
    대상
  }
}

Station "1" *-- "1..*" Dock : 포함
Dock "1" -- "0..1" Bike : 거치
Station "*" -- "1" FeePolicy : 적용
User "1" -- "0..*" Reservation : 예약함
Reservation "*" -- "1" Bike : 대상
Reservation "1" -- "1" Payment : 수수료 결제
User "1" -- "0..*" Rental : 대여함
Rental "*" -- "1" Bike : 대상
Rental "*" -- "1" Station : 대여 대여소
Rental "*" -- "0..1" Station : 반납 대여소
Rental "0..1" -- "0..1" Reservation : 사용
Rental "1" -- "0..1" Payment : 요금 결제
Bike "1" -- "0..*" Inspection : 점검됨
Dock "1" -- "4" DeviceStatus : 장비 상태
Recommendation "*" -- "1" Station : 대상
Admin "1" -- "0..*" AccessLog : 남김

UserApp "*" -- "1" User : 사용
AdminApp "*" -- "1" Admin : 사용
PaymentGateway "1" -- "*" Payment : 승인
TagReader "1" -- "1" Dock : 설치
DockLock "1" -- "1" Dock : 설치
DockCamera "1" -- "1" Dock : 설치
Kiosk "1" -- "1" Dock : 설치
@enduml
```

| 개념 | 도출 근거 (UC) | 설명 |
|---|---|---|
| 이용자 | UC-02, 03, 05, 09 | 빌링키, 미결제로 인한 대여 제한 여부 |
| 관리자 | UC-10, 11, 15 | 역할(권한) |
| 대여소 | UC-01, 10, 14 | 위치, 최소 자전거 기준 |
| 거치대 | UC-05, 06, 11 | 장비 4종이 설치된 단위 |
| 자전거 | 전체 | 상태: `대여 가능`/`예약됨`/`대여 중`/`정비 필요`/`재배치 중` |
| 예약 | UC-03, 04, 05 | 상태: `유효`/`이용 완료`/`자동 취소` |
| 대여 기록 | UC-05, 06, 07 | 대여·반납 시각, 요금 |
| 결제 | UC-03, 07, 09 | 유형: 예약 수수료/이용 요금, 상태: 승인/거절/결과 확인 중/미결제. orderId는 중복 청구 방지 키 |
| 요금 정책 | UC-07, 15 | 단가와 수수료 |
| 장비 상태 | UC-13 | 장비별 최신 상태와 수집 시각 |
| 파손 점검 결과 | UC-08 | 판정과 파손 유형 |
| 재배치 추천 | UC-14 | 추천 대여소와 사유 |
| 접근 기록 | UC-10 | 관리자의 조회 기록 |

---

## 7. 품질속성 (Quality Attributes)

> SRS의 기능 요구사항·제약사항과 이해관계자의 Needs/Concerns/Interests를 근거로 도출한다. 분류는 ISO/IEC 25010:2023을 따른다.
> Priority: I(Importance, 비즈니스 중요도) / D(Difficulty, 기술적 난이도), 상·중·하.

| ID | 품질 특성 > 부특성 | 요구사항 | 근거 | I | D |
|---|---|---|---|---|---|
| QA-01 | Performance Efficiency > Time Behaviour | 피크 시 QR 대여 요청을 빠르게 처리해 이용자가 대여소에서 기다리지 않게 한다. | SH-01, FR-11~13, AS-08 | 상 | 중 |
| QA-02 | Performance Efficiency > Time Behaviour | 거치 후 반납 확정을 빠르게 알린다. | SH-01, FR-14~15 | 중 | 중 |
| QA-03 | Safety > Fail Safe | 파손 자전거와 점검 불가 자전거가 다시 대여되지 않게 한다. | SH-04, FR-16~17 | 상 | 중 |
| QA-04 | Flexibility > Scalability | 대여소·이용자가 늘어도 같은 수준으로 서비스한다. | SH-05, AS-08 | 중 | 상 |
| QA-05 | Reliability > Availability | 서버 장애·배포 중에도 대여·반납이 멈추지 않는다. | SH-09, OC-01 | 상 | 상 |
| QA-06 | Functional Suitability > Functional Correctness | PG 장애가 있어도 요금이 정확히 한 번만 청구된다. | SH-01, SH-06, FR-10 | 상 | 상 |
| QA-07 | Reliability > Fault Tolerance | 전국 장비의 고장을 빠르게 탐지해 관리자에게 알린다. | SH-02, FR-23 | 상 | 중 |
| QA-08 | Security > Confidentiality, Accountability | 개인·카드정보의 권한 없는 접근을 막고 접근을 기록한다. | SH-10, OC-02, AS-02 | 상 | 중 |
| QA-09 | Maintainability > Modifiability | 장비 벤더나 결제 대행사가 바뀌어도 영향 범위를 작게 한다. | SH-07, SH-08 | 중 | 중 |

---

## 8. QAS (Quality Attribute Scenarios)

> 양식: `skills/QAS` (Len Bass 6-Part). QAS-xx는 QA-xx를 구체화한다.

### 8.1 QAS-01 피크 시간 대여 응답 시간

| 항목 | 내용 |
|---|---|
| Quality Attribute | Performance Efficiency > Time Behaviour |
| Traced QA / Use-Case | QA-01 / UC-05 |
| Source of Stimulus | 이용자 앱 |
| Stimulus | QR 대여 요청이 초당 50건 도착 |
| Artifact | BRS의 대여 처리 기능 |
| Environment | 평일 출퇴근 피크, 정상 운영. 대여소 조회 초당 500건과 장비 상태 수집이 함께 진행 |
| Response | 대여 조건을 확인하고 잠금 해제를 명령한 뒤 대여 결과를 반환 |
| Response Measure | 요청 수신부터 결과 반환까지 P95 ≤ 3초 (잠금장치 응답 1초 포함) |
| Priority | (상, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>이용자 앱"] -- "Stimulus<br/>QR 대여 요청 초당 50건" --> ART
    subgraph ENV["Environment: 출퇴근 피크, 정상 운영"]
        ART["Artifact<br/>BRS 대여 처리"]
    end
    ART -- "Response<br/>조건 확인, 잠금 해제, 결과 반환" --> RM["Response Measure<br/>P95 ≤ 3초"]
```

### 8.2 QAS-02 반납 확정 시간

| 항목 | 내용 |
|---|---|
| Quality Attribute | Performance Efficiency > Time Behaviour |
| Traced QA / Use-Case | QA-02 / UC-06 |
| Source of Stimulus | 인식 리더기 |
| Stimulus | 태그 인식 보고가 초당 50건 도착 |
| Artifact | BRS의 반납 처리 기능 |
| Environment | 평일 출퇴근 피크, 정상 운영 |
| Response | 잠금을 명령하고 반납을 확정한 뒤 키오스크·이용자 앱에 알림 |
| Response Measure | 태그 보고 수신부터 반납 확정 알림까지 P95 ≤ 3초 |
| Priority | (중, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>인식 리더기"] -- "Stimulus<br/>태그 인식 보고 초당 50건" --> ART
    subgraph ENV["Environment: 출퇴근 피크, 정상 운영"]
        ART["Artifact<br/>BRS 반납 처리"]
    end
    ART -- "Response<br/>잠금, 반납 확정, 알림" --> RM["Response Measure<br/>P95 ≤ 3초"]
```

### 8.3 QAS-03 파손 자전거 대여 차단

| 항목 | 내용 |
|---|---|
| Quality Attribute | Safety > Fail Safe |
| Traced QA / Use-Case | QA-03 / UC-08, UC-05 |
| Source of Stimulus | 이용자 (파손된 자전거 반납) |
| Stimulus | 타이어 펑크·체인 이탈·부품 파손이 있는 자전거가 반납됨 |
| Artifact | BRS의 파손 점검 및 대여 승인 기능 |
| Environment | 정상 운영 (카메라 고장 포함) |
| Response | 촬영·판정 후 `정비 필요`로 바꿔 대여를 차단하고 관리자에게 알림. 카메라 무응답 시에도 `정비 필요`로 처리 |
| Response Measure | 반납 확정 후 1분 이내 차단 완료, 파손 자전거 재대여율 ≤ 1% |
| Priority | (상, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>이용자"] -- "Stimulus<br/>파손 자전거 반납" --> ART
    subgraph ENV["Environment: 정상 운영 (카메라 고장 포함)"]
        ART["Artifact<br/>BRS 파손 점검·대여 승인"]
    end
    ART -- "Response<br/>정비 필요로 차단, 관리자 알림" --> RM["Response Measure<br/>1분 이내 차단, 재대여율 ≤ 1%"]
```

### 8.4 QAS-04 규모 증가 대응

| 항목 | 내용 |
|---|---|
| Quality Attribute | Flexibility > Scalability |
| Traced QA / Use-Case | QA-04 / UC-01, UC-05, UC-06 |
| Source of Stimulus | 지자체 사업 담당자 (사업 확대) |
| Stimulus | 대여소와 이용자가 현재의 2배로 증가 |
| Artifact | BRS 전체 |
| Environment | 운영 중 |
| Response | 서버를 추가하여 처리 용량을 늘림 |
| Response Measure | 코드 변경 없이 QAS-01, QAS-02의 목표를 유지, 서비스 중단 0분 |
| Priority | (중, 상) |

```mermaid
flowchart LR
    SRC["Source<br/>지자체 사업 담당자"] -- "Stimulus<br/>대여소·이용자 2배 증가" --> ART
    subgraph ENV["Environment: 운영 중"]
        ART["Artifact<br/>BRS 전체"]
    end
    ART -- "Response<br/>서버 추가로 용량 확장" --> RM["Response Measure<br/>코드 변경 0, QAS-01·02 유지"]
```

### 8.5 QAS-05 서버 장애 시 서비스 유지

| 항목 | 내용 |
|---|---|
| Quality Attribute | Reliability > Availability |
| Traced QA / Use-Case | QA-05 / UC-05, UC-06 |
| Source of Stimulus | BRS 내부 (서버 하드웨어·프로세스) |
| Stimulus | 대여·반납 처리 서버 1대가 비정상 종료됨 |
| Artifact | BRS의 대여·반납 처리 기능 |
| Environment | 피크 시간, 대여·반납 각 초당 50건 처리 중 |
| Response | 장애를 감지하고 남은 서버가 요청과 진행 중 거래를 이어서 처리 |
| Response Measure | 30초 이내 서비스 복구, 진행 중 거래 유실 0건, 연간 가용률 ≥ 99.9% |
| Priority | (상, 상) |

```mermaid
flowchart LR
    SRC["Source<br/>BRS 내부 서버"] -- "Stimulus<br/>처리 서버 1대 비정상 종료" --> ART
    subgraph ENV["Environment: 피크, 대여·반납 각 초당 50건"]
        ART["Artifact<br/>BRS 대여·반납 처리"]
    end
    ART -- "Response<br/>장애 감지, 남은 서버가 이어서 처리" --> RM["Response Measure<br/>30초 이내 복구, 거래 유실 0건"]
```

### 8.6 QAS-06 결제 장애 시 요금 정확성

| 항목 | 내용 |
|---|---|
| Quality Attribute | Functional Suitability > Functional Correctness |
| Traced QA / Use-Case | QA-06 / UC-07, UC-03, UC-09 |
| Source of Stimulus | 결제 대행 시스템 |
| Stimulus | 승인 요청에 5초 이상 응답하지 않음 (응답 유실 또는 일시 장애) |
| Artifact | BRS의 요금 결제 기능 |
| Environment | 피크 시간, 반납에 따른 결제 요청 초당 50건 |
| Response | 반납은 확정하고, 주문번호로 결과를 조회하며, 결과를 모르면 같은 주문번호로 재시도 |
| Response Measure | 대여 1건당 청구 정확히 1회 (중복·누락 0건), PG 복구 후 30분 이내 정산 완료 |
| Priority | (상, 상) |

```mermaid
flowchart LR
    SRC["Source<br/>결제 대행 시스템"] -- "Stimulus<br/>승인 응답 5초 이상 없음" --> ART
    subgraph ENV["Environment: 피크, 결제 요청 초당 50건"]
        ART["Artifact<br/>BRS 요금 결제"]
    end
    ART -- "Response<br/>결과 조회, 같은 주문번호로 재시도" --> RM["Response Measure<br/>중복·누락 0건, 복구 후 30분 내 정산"]
```

### 8.7 QAS-07 장비 고장 탐지

| 항목 | 내용 |
|---|---|
| Quality Attribute | Reliability > Fault Tolerance |
| Traced QA / Use-Case | QA-07 / UC-13 |
| Source of Stimulus | 대여소 장비 (인식 리더기·잠금장치·카메라·키오스크) |
| Stimulus | 장비 1대가 고장 나 고장 상태를 응답하거나 응답하지 않음 |
| Artifact | BRS의 장비 상태 감시 기능 |
| Environment | 전국 장비 200만 대 감시 중, 대여·반납 피크와 겹침 |
| Response | 고장을 판정하고 관리자 앱에 고장 장비를 알림 |
| Response Measure | 고장 발생 후 10분 이내 관리자 통보, 대여 처리 성능(QAS-01) 유지 |
| Priority | (상, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>대여소 장비"] -- "Stimulus<br/>장비 고장 (고장 응답 또는 무응답)" --> ART
    subgraph ENV["Environment: 장비 200만 대 감시, 피크와 겹침"]
        ART["Artifact<br/>BRS 장비 상태 감시"]
    end
    ART -- "Response<br/>고장 판정, 관리자 알림" --> RM["Response Measure<br/>10분 이내 통보"]
```

### 8.8 QAS-08 개인·카드정보 무단 접근 차단

| 항목 | 내용 |
|---|---|
| Quality Attribute | Security > Confidentiality, Accountability |
| Traced QA / Use-Case | QA-08 / UC-02, UC-10 |
| Source of Stimulus | 권한이 없는 관리자 또는 위·변조된 토큰을 가진 요청자 |
| Stimulus | 이용자 개인정보·결제정보 조회 시도 |
| Artifact | BRS의 이용자·결제 데이터 |
| Environment | 정상 운영 |
| Response | 토큰과 역할 권한을 확인해 요청을 거부하고 접근 시도를 기록 |
| Response Measure | 권한 없는 조회 100% 차단, 접근 기록 누락 0건, 카드 원본 저장 0건 |
| Priority | (상, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>권한 없는 요청자"] -- "Stimulus<br/>개인·결제정보 조회 시도" --> ART
    subgraph ENV["Environment: 정상 운영"]
        ART["Artifact<br/>BRS 이용자·결제 데이터"]
    end
    ART -- "Response<br/>권한 확인 후 거부, 접근 기록" --> RM["Response Measure<br/>100% 차단, 기록 누락 0건"]
```

### 8.9 QAS-09 장비·결제 대행사 교체

| 항목 | 내용 |
|---|---|
| Quality Attribute | Maintainability > Modifiability |
| Traced QA / Use-Case | QA-09 / UC-05, UC-06, UC-07 |
| Source of Stimulus | 시스템 개발자 |
| Stimulus | 새 벤더의 잠금장치 또는 새 결제 대행사 연동 요청 |
| Artifact | BRS의 외부 연동 모듈 |
| Environment | 개발 시점 |
| Response | 해당 외부 Entity 연동 모듈만 새로 구현하여 교체 |
| Response Measure | 대여·반납·요금 로직 코드 변경 0줄, 연동 기간 2주 이내 |
| Priority | (중, 중) |

```mermaid
flowchart LR
    SRC["Source<br/>시스템 개발자"] -- "Stimulus<br/>새 장비 벤더·결제 대행사 연동" --> ART
    subgraph ENV["Environment: 개발 시점"]
        ART["Artifact<br/>BRS 외부 연동 모듈"]
    end
    ART -- "Response<br/>연동 모듈만 교체" --> RM["Response Measure<br/>핵심 로직 변경 0줄, 2주 이내"]
```

---

## 9. 일관성 점검

| 점검 항목 | 결과 |
|---|---|
| SRS의 모든 FR(FR-01~25)이 Use-Case에 추적되는가 | 충족 (1장 표) |
| Use-Case Diagram의 Actor 집합 = SRS System Context Diagram의 외부 Entity 집합 | 충족 (7개 동일) |
| 각 Use-Case 명세의 Actor가 Use-Case Diagram 연결과 일치하는가 | 충족 |
| 모든 Use-Case에 SSD가 있는가 | 충족 (UC-01~15) |
| SSD의 외부 API가 SRS 4.1절에 정의되어 있는가 | 충족 (5.1절) |
| System Operation이 SRS 4.2절과 일치하는가 | 충족 (SO-01~10) |
| Domain Model의 외부 개념 = Use-Case Diagram의 Actor | 충족 (7개 동일) |
| 모든 QA가 근거(FR/제약/이해관계자)를 갖고 QAS로 구체화되었는가 | 충족 (QA-01~09 ↔ QAS-01~09) |
| Use-Case의 Special Requirements에 기재된 QAS가 존재하는가 | 충족 |
