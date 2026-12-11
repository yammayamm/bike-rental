# SRA: 공공자전거 대여 시스템 요구사항 분석서

> 입력: [SRS.md](SRS.md). RUP Use-Case Analysis를 따른다. Use-Case는 Cockburn의 Fully-dressed 양식으로, QAS는 Len Bass의 6-Part 양식으로 작성한다.

## 목차
1. Use-Case Diagram
2. Use-Case 명세와 SSD
3. System Operations (External Interface)
4. Domain Model
5. 품질 속성(QA)과 QAS
6. 추적성 매트릭스
7. SRA 결정 사항

---

## 1. Use-Case Diagram

**Actor 집합 = SRS System Context Diagram의 외부 Entity 집합**
- Primary: 이용자앱, 관리자앱, 인식 리더기, Timer
- Supporting: 잠금장치, 카메라, 키오스크, 결제 대행 (그리고 알림을 받는 이용자앱, 관리자앱)

```mermaid
flowchart LR
    UA["actor<br/>이용자앱"]
    AA["actor<br/>관리자앱"]
    RD["actor<br/>인식 리더기"]
    TM["actor<br/>Timer"]

    subgraph SYS["공공자전거 대여 서버"]
        UC01(["UC-01 자전거를 예약한다"])
        UC02(["UC-02 자전거를 대여한다"])
        UC03(["UC-03 자전거를 반납한다"])
        UC04(["UC-04 미결제 요금을 결제한다"])
        UC05(["UC-05 대여소 현황을 조회한다"])
        UC06(["UC-06 잠금장치를 원격 제어한다"])
        UC07(["UC-07 재배치 추천 대여소를 조회한다"])
        UC08(["UC-08 정비 완료를 처리한다"])
        UC09(["UC-09 장비 상태를 감시한다"])
        UC10(["UC-10 만료된 예약을 취소한다"])
        UC11(["UC-11 파손을 점검한다"])
    end

    LK["«system»<br/>잠금장치"]
    CM["«system»<br/>카메라"]
    KS["«system»<br/>키오스크"]
    PG["«system»<br/>결제 대행"]

    UA --- UC01
    UA --- UC02
    UA --- UC04
    RD --- UC03
    AA --- UC05
    AA --- UC06
    AA --- UC07
    AA --- UC08
    TM --- UC09
    TM --- UC10

    UC03 -. "«include»" .-> UC11

    UC01 --- PG
    UC02 --- LK
    UC03 --- LK
    UC03 --- PG
    UC03 --- KS
    UC03 -. "알림" .- UA
    UC04 --- PG
    UC06 --- LK
    UC09 --- RD
    UC09 --- LK
    UC09 --- CM
    UC09 --- KS
    UC09 -. "알림" .- AA
    UC11 --- CM
    UC11 -. "알림" .- AA
    UC02 -. "알림" .- AA
    UC10 -. "알림" .- UA
    UC03 -. "알림" .- AA
```

| UC | 이름 | Level | Primary Actor | Supporting Actors |
|---|---|---|---|---|
| UC-01 | 자전거를 예약한다 | User-Goal | 이용자앱 | 결제 대행 |
| UC-02 | 자전거를 대여한다 | User-Goal | 이용자앱 | 잠금장치, 관리자앱 |
| UC-03 | 자전거를 반납한다 | User-Goal | 인식 리더기 | 잠금장치, 결제 대행, 키오스크, 이용자앱, 관리자앱 |
| UC-04 | 미결제 요금을 결제한다 | User-Goal | 이용자앱 | 결제 대행 |
| UC-05 | 대여소 현황을 조회한다 | User-Goal | 관리자앱 | 없음 |
| UC-06 | 잠금장치를 원격 제어한다 | User-Goal | 관리자앱 | 잠금장치 |
| UC-07 | 재배치 추천 대여소를 조회한다 | User-Goal | 관리자앱 | 없음 |
| UC-08 | 정비 완료를 처리한다 | User-Goal | 관리자앱 | 없음 |
| UC-09 | 장비 상태를 감시한다 | User-Goal | Timer | 인식 리더기, 잠금장치, 카메라, 키오스크, 관리자앱 |
| UC-10 | 만료된 예약을 취소한다 | User-Goal | Timer | 이용자앱(알림 수신) |
| UC-11 | 파손을 점검한다 | Sub-function | (UC-03에서 포함) | 카메라, 관리자앱 |

---

## 2. Use-Case 명세와 SSD

SSD 표기 규칙
- 실선 `->>`: 요청 또는 이벤트. Actor → System 방향이면 **System Operation**이고, System → 외부 Entity 방향이면 외부 API 호출이다.
- 점선 `-->>`: 응답 또는 알림 출력.
- 외부 API는 모두 SRS 3.1.2에 정의되어 있다.

### UC-01 자전거를 예약한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-01 / 자전거를 예약한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 이용자앱 |
| **Supporting Actors** | 결제 대행 |
| **Stakeholders & Interests** | 이용자: 주변 대여소의 정확한 실시간 수량과 요금을 보고 고르고 싶고, 도착할 때까지 자전거가 확보되기를 원하며, 수수료가 중복 청구되지 않기를 원한다. 운영 기관: 수수료 수익. 결제 대행사: 같은 건의 중복 승인 방지. |
| **Trigger** | 이용자가 예약할 대여소를 찾으려고 주변 대여소를 조회한다. |
| **Preconditions** | 이용자가 로그인되어 있고 빌링키가 등록되어 있다(A-01). |
| **Postconditions (Success Guarantee)** | 예약이 "예약됨" 상태로 생성되고, 자전거 1대가 지정되어 "예약됨"으로 표시되며, 만료 시각(15분 후)이 기록된다. 예약 수수료 결제가 승인 상태로 기록된다. |
| **Minimal Guarantee** | 수수료가 승인되지 않으면 예약도, 자전거 확보도 남지 않는다. 같은 예약에 수수료가 중복 청구되지 않는다. |
| **Main Success Scenario** | 1. 이용자앱이 현재 좌표로 주변 대여소를 조회한다.<br>2. System이 설정 반경 안의 대여소별 대여 가능 자전거 수와 빈 거치대 수(고장 장비가 있는 거치대 제외), 이용 요금을 반환한다.<br>3. 이용자앱이 대여소를 지정해 예약을 요청한다.<br>4. System이 이용자에게 진행 중인 예약·대여와 미결제 요금이 없는지 확인한다.<br>5. System이 대여소에서 대여 가능한 자전거 1대를 골라 임시로 확보한다.<br>6. System이 결제 대행에 예약 수수료 승인을 요청한다(approvePayment).<br>7. 결제 대행이 승인(APPROVED)을 반환한다.<br>8. System이 예약을 생성하고 자전거를 "예약됨"으로 표시하며 만료 시각을 기록한다.<br>9. System이 예약 번호, 자전거 ID, 만료 시각을 이용자앱에 반환한다. |
| **Extensions** | 1a. 좌표 형식이 잘못된 경우:<br>　1a1. System이 입력 오류를 반환한다. Use-Case 종료(실패).<br>2a. 반경 안에 대여소가 없는 경우:<br>　2a1. System이 빈 목록을 반환한다. Use-Case 종료.<br>3a. 이용자가 예약하지 않기로 한 경우:<br>　3a1. Use-Case 종료. 시스템 상태는 바뀌지 않는다.<br>4a. 이미 예약 또는 대여가 진행 중인 경우:<br>　4a1. System이 거부 사유를 반환한다. Use-Case 종료(실패).<br>4b. 미결제 요금이 있는 경우:<br>　4b1. System이 미결제로 인한 거부를 반환한다. Use-Case 종료(실패).<br>5a. 대여 가능한 자전거가 없는 경우:<br>　5a1. System이 거부 사유를 반환한다. Use-Case 종료(실패).<br>7a. 결제가 거절(DECLINED)된 경우:<br>　7a1. System이 임시 확보를 해제하고 결제 실패를 반환한다. Use-Case 종료(실패).<br>7b. 응답이 없거나 ERROR인 경우:<br>　7b1. System이 결제 대행에 같은 orderId로 결과를 조회한다(getPaymentStatus).<br>　7b2. 승인이면 Step 8로, 그렇지 않으면 7a1로 간다. |
| **Special Requirements** | QAS-05, QAS-07, QAS-08 |
| **Technology & Data Variations** | 좌표는 스마트폰 GPS(위도, 경도)로 얻는다(A-04). 결제 수단은 등록된 신용카드의 빌링키이다. |
| **Frequency of Occurrence** | 조회(Step 1~2)는 대여 1건당 1~3회, 피크 시 초당 수백 건. 예약(Step 3 이후)은 전체 대여의 일부(예약 비율 미정) |
| **Related Requirements** | FR-01, FR-02, FR-04, FR-07, FR-08 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant S as 공공자전거 대여 서버
    participant PG as 결제 대행
    UA->>S: searchStations(lat, lng)
    S-->>UA: 대여소 목록(stationId, 대여 가능 수, 빈 거치대 수, 이용 요금)
    UA->>S: reserveBike(userId, stationId)
    alt 이용 제한 / 미결제 / 자전거 없음
        S-->>UA: 거부(사유)
    else 예약 가능
        S->>PG: approvePayment(billingKey, orderId, 예약수수료)
        PG-->>S: result
        opt result 불명확(timeout, ERROR)
            S->>PG: getPaymentStatus(orderId)
            PG-->>S: status
        end
        alt 승인
            S-->>UA: reservationId, bikeId, expiresAt
        else 거절
            S-->>UA: 결제 실패
        end
    end
```

### UC-02 자전거를 대여한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-02 / 자전거를 대여한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 이용자앱 |
| **Supporting Actors** | 잠금장치, 관리자앱(고장 알림 수신) |
| **Stakeholders & Interests** | 이용자: 빠르게 잠금이 풀리기를 원한다. 운영 기관: 미결제자나 파손 자전거의 대여 차단. 관리자: 고장 장비 파악. |
| **Trigger** | 이용자가 자전거의 QR 코드를 스캔해 대여를 요청한다. |
| **Preconditions** | 이용자가 로그인되어 있다. 자전거가 거치대에 거치되어 있다. |
| **Postconditions (Success Guarantee)** | 대여가 "대여 중"으로 생성되고 시작 시각이 기록된다. 자전거는 "대여 중"이 된다. 본인 예약이 있으면 "사용됨"으로 바뀐다. 다른 자전거의 예약이 있었으면 환불 없이 취소된다. |
| **Minimal Guarantee** | 잠금 해제가 확인되지 않으면 대여가 성립하지 않고 요금도 발생하지 않는다. 예약은 유지된다. |
| **Main Success Scenario** | 1. 이용자앱이 QR에서 읽은 자전거 ID로 대여를 요청한다.<br>2. System이 이용자의 미결제 요금과 진행 중 대여, 자전거 상태(정비 필요·점검 중·재배치 중), 타인 예약, 거치대 장비 상태를 확인한다.<br>3. System이 자전거가 거치된 거치대의 잠금장치에 해제를 요청한다(unlock).<br>4. 잠금장치가 해제 상태(UNLOCKED)를 알린다(onLockStateChanged).<br>5. System이 대여 시작을 기록하고, 본인 예약이 있으면 "사용됨"으로 바꾼다.<br>6. System이 대여 번호와 시작 시각을 이용자앱에 반환한다. |
| **Extensions** | 2a. 미결제 요금이 있는 경우:<br>　2a1. System이 미결제로 인한 거부를 반환한다. Use-Case 종료(실패).<br>2b. 이미 대여 중인 경우:<br>　2b1. System이 거부 사유를 반환한다. Use-Case 종료(실패).<br>2c. 자전거가 "정비 필요", "점검 중" 또는 "재배치 중"인 경우:<br>　2c1. System이 대여 불가 사유를 반환한다. Use-Case 종료(실패).<br>2d. 자전거가 타인에게 예약된 경우:<br>　2d1. System이 대여 불가 사유를 반환한다. Use-Case 종료(실패).<br>2e. 거치대 장비가 고장 상태이거나 자전거가 거치되어 있지 않은 경우:<br>　2e1. System이 대여 불가 사유를 반환한다. Use-Case 종료(실패).<br>4a. FAULT가 오거나 설정 시간 안에 응답이 없는 경우:<br>　4a1. System이 대여를 성립시키지 않고 예약을 유지한다.<br>　4a2. System이 해당 거치대를 고장으로 기록하고 관리자앱에 알린다.<br>　4a3. System이 대여 실패를 이용자앱에 반환한다. Use-Case 종료(실패).<br>5a. 이용자가 다른 자전거에 대한 예약을 갖고 있는 경우:<br>　5a1. System이 그 예약을 환불 없이 취소하고 예약 자전거를 "대여 가능"으로 되돌린다. Step 6으로 간다. |
| **Special Requirements** | QAS-01, QAS-05, QAS-06, QAS-11 |
| **Technology & Data Variations** | 자전거 식별은 자전거에 부착된 QR 코드(bikeId)로 한다(A-03). |
| **Frequency of Occurrence** | 하루 약 200만 건, 피크 약 300건/초(5.2 규모 가정) |
| **Related Requirements** | FR-04, FR-08, FR-10, FR-11, FR-12, FR-21 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant S as 공공자전거 대여 서버
    participant LK as 잠금장치
    participant AA as 관리자앱
    UA->>S: rentBike(userId, bikeId)
    alt 승인 조건 불충족
        S-->>UA: 거부(사유)
    else 승인
        S->>LK: unlock(dockId)
        LK->>S: onLockStateChanged(dockId, state)
        alt state = UNLOCKED
            S-->>UA: rentalId, startTime
        else FAULT 또는 timeout
            S-->>AA: notify(장비 고장, dockId)
            S-->>UA: 대여 실패
        end
    end
```

### UC-03 자전거를 반납한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-03 / 자전거를 반납한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 인식 리더기 |
| **Supporting Actors** | 잠금장치, 결제 대행, 키오스크, 이용자앱(알림 수신), 관리자앱(알림 수신), 카메라(UC-11을 통해) |
| **Stakeholders & Interests** | 이용자: 어느 대여소에서나 빠르게 반납하고, 정확한 요금만 청구받기를 원한다. 운영 기관: 요금의 중복·누락 방지. 결제 대행사: 중복 승인 방지. 관리자: 재배치 결과 반영. |
| **Trigger** | 자전거가 거치대에 거치되어 인식 리더기가 태그를 인식한다. |
| **Preconditions** | 자전거가 "대여 중"이다. |
| **Postconditions (Success Guarantee)** | 대여가 "반납 완료"로 바뀌고 반납 시각과 요금이 기록된다. 자전거는 해당 거치대에 거치된 것으로 기록되고, 파손 점검 결과에 따라 "대여 가능" 또는 "정비 필요"가 된다. 키오스크와 이용자앱에 반납 확정과 요금이 통지된다. 요금 결제가 승인 또는 미결제로 기록되고 이용자앱에 따로 통지된다. |
| **Minimal Guarantee** | 잠금이 확인되지 않으면 반납은 확정되지 않는다. 한 대여에 대한 요금 결제는 최대 한 번만 승인된다(orderId 기준). 결제 결과가 누락되지 않는다. |
| **Main Success Scenario** | 1. 인식 리더기가 거치대 ID와 자전거 ID를 알린다(onTagRead).<br>2. System이 해당 자전거의 진행 중 대여를 확인하고 거치대 잠금장치에 잠금을 요청한다(lock).<br>3. 잠금장치가 잠금 상태(LOCKED)를 알린다(onLockStateChanged).<br>4. System이 반납을 확정하고, 자전거를 "점검 중"으로 두며, 이용 요금 max(0, 시간요금 − 예약 수수료)를 계산한다.<br>5. System이 키오스크에 반납 결과를 표시하고(showReturnResult), 이용자앱에 반납 확정과 요금을 알린다.<br>6. System이 결제 대행에 이용 요금 승인을 요청한다(approvePayment).<br>7. 결제 대행이 승인(APPROVED)을 반환한다.<br>8. System이 결제 결과를 기록하고 이용자앱에 결제 승인을 알린다.<br>9. System이 파손을 점검한다(«include» UC-11). |
| **Extensions** | 2a. 자전거가 "재배치 중"인 경우:<br>　2a1. System이 잠금장치에 잠금을 요청한다.<br>　2a2. LOCKED가 오면 System이 자전거를 해당 대여소의 재고에 "점검 중"으로 반영한다. 요금 정산은 하지 않는다.<br>　2a3. Step 9로 간다.<br>2b. 진행 중 대여도 재배치 기록도 없는 자전거인 경우:<br>　2b1. System이 잠금을 요청하고 관리자앱에 이상 반납을 알린다. Use-Case 종료.<br>2c. 거치대 장비가 고장 상태인 경우:<br>　2c1. 3a로 간다.<br>3a. FAULT가 오거나 설정 시간 안에 LOCKED가 오지 않는 경우:<br>　3a1. System이 반납을 확정하지 않는다. 대여 시간은 계속 올라간다.<br>　3a2. System이 키오스크에 안내 메시지를 표시하고(showMessage), 이용자앱에 다른 거치대에 반납하라고 안내한다.<br>　3a3. System이 해당 거치대를 고장으로 기록하고 관리자앱에 알린다. Use-Case 종료(실패).<br>5a. 이용 요금이 0원인 경우:<br>　5a1. Step 9로 간다(결제 생략).<br>7a. 결제가 거절(DECLINED)된 경우:<br>　7a1. System이 요금을 미결제로 기록하고 이용자의 대여를 제한한다.<br>　7a2. System이 이용자앱에 결제 실패를 알린다. Step 9로 간다.<br>7b. 설정 시간(기본 3초) 안에 응답이 없거나 ERROR인 경우:<br>　7b1. System이 같은 orderId로 결과를 조회한다(getPaymentStatus, 최대 3회, 1분 간격).<br>　7b2. 승인이면 Step 8로, 그렇지 않으면 7a1로 간다. |
| **Special Requirements** | QAS-02, QAS-05, QAS-07, QAS-08, QAS-11 |
| **Technology & Data Variations** | 자전거 식별은 자전거에 부착된 태그(RFID/NFC)로 한다(A-03). |
| **Frequency of Occurrence** | 대여 건수와 같음(하루 약 200만 건, 피크 약 300건/초) + 재배치 거치 |
| **Related Requirements** | FR-05, FR-06, FR-07, FR-08, FR-13, FR-14, FR-15, FR-21, FR-24 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor RD as 인식 리더기
    participant S as 공공자전거 대여 서버
    participant LK as 잠금장치
    participant PG as 결제 대행
    participant KS as 키오스크
    participant UA as 이용자앱
    participant AA as 관리자앱
    RD->>S: onTagRead(dockId, bikeId)
    S->>LK: lock(dockId)
    LK->>S: onLockStateChanged(dockId, state)
    alt state = LOCKED
        alt 대여 중인 자전거
            S->>KS: showReturnResult(stationId, dockId, bikeId, fee)
            S-->>UA: notify(반납 확정, 요금)
            opt 이용 요금 > 0
                S->>PG: approvePayment(billingKey, orderId, 요금)
                PG-->>S: result
                opt result 불명확
                    S->>PG: getPaymentStatus(orderId)
                    PG-->>S: status
                end
                S-->>UA: notify(결제 결과)
            end
        else 재배치 중인 자전거
            Note over S: 재고 반영, 요금 정산 없음
        end
        Note over S: «include» UC-11 파손을 점검한다
    else FAULT 또는 timeout
        S->>KS: showMessage(stationId, 다른 거치대 반납 안내)
        S-->>UA: notify(반납 미확정, 다른 거치대 안내)
        S-->>AA: notify(장비 고장, dockId)
    end
```

### UC-04 미결제 요금을 결제한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-04 / 미결제 요금을 결제한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 이용자앱 |
| **Supporting Actors** | 결제 대행 |
| **Stakeholders & Interests** | 이용자: 대여 제한을 풀고 싶다. 운영 기관: 미수금 회수. 결제 대행사: 중복 승인 방지. |
| **Trigger** | 이용자가 미결제 요금 결제를 요청한다. |
| **Preconditions** | 이용자가 로그인되어 있다. |
| **Postconditions (Success Guarantee)** | 미결제 건이 "승인"으로 바뀌고, 남은 미결제가 없으면 대여 제한이 풀린다. |
| **Minimal Guarantee** | 같은 미결제 건이 두 번 승인되지 않는다. 실패하면 미결제와 대여 제한이 유지된다. |
| **Main Success Scenario** | 1. 이용자앱이 미결제 요금 결제를 요청한다.<br>2. System이 이용자의 미결제 건들과 금액을 확인한다.<br>3. System이 미결제 건마다 그 건의 기존 orderId로 결제 대행에 차례로 승인을 요청한다(approvePayment).<br>4. 결제 대행이 각 건의 승인을 반환한다.<br>5. System이 모든 건을 결제 완료로 기록하고 대여 제한을 해제한다.<br>6. System이 결제 결과를 이용자앱에 반환한다. |
| **Extensions** | 2a. 미결제 건이 없는 경우:<br>　2a1. System이 미결제 없음을 반환한다. Use-Case 종료.<br>4a. 어떤 건의 결제가 거절된 경우:<br>　4a1. System이 승인된 건은 결제 완료로 기록하고, 거절된 건과 아직 요청하지 않은 건은 미결제로 유지한다.<br>　4a2. System이 대여 제한을 유지하고 실패(남은 미결제 금액)를 반환한다. Use-Case 종료(실패).<br>4b. 응답이 없거나 ERROR인 경우:<br>　4b1. System이 같은 orderId로 결과를 조회한다(getPaymentStatus).<br>　4b2. 승인이면 Step 5로, 그렇지 않으면 4a1로 간다. |
| **Special Requirements** | QAS-07, QAS-08 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 결제 실패 건수에 비례(드묾) |
| **Related Requirements** | FR-07, FR-08, FR-09 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant S as 공공자전거 대여 서버
    participant PG as 결제 대행
    UA->>S: payOutstanding(userId)
    alt 미결제 없음
        S-->>UA: 미결제 없음
    else 미결제 있음
        loop 미결제 건마다(거절되면 중단)
            S->>PG: approvePayment(billingKey, 기존 orderId, 금액)
            PG-->>S: result
            opt result 불명확
                S->>PG: getPaymentStatus(orderId)
                PG-->>S: status
            end
        end
        S-->>UA: 결제 결과(모두 승인 시 대여 제한 해제)
    end
```

### UC-05 대여소 현황을 조회한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-05 / 대여소 현황을 조회한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 관리자앱 |
| **Supporting Actors** | 없음 |
| **Stakeholders & Interests** | 관리자: 대여소별 실시간 현황과 장비 상태 파악. 운영 기관: 서비스 품질 관리. |
| **Trigger** | 관리자가 대여소 현황 조회를 요청한다. |
| **Preconditions** | 관리자앱이 관리자 인증 정보를 갖고 있다. |
| **Postconditions (Success Guarantee)** | 시스템 상태가 바뀌지 않는다. |
| **Minimal Guarantee** | 인증되지 않은 요청에는 어떤 정보도 반환하지 않는다. |
| **Main Success Scenario** | 1. 관리자앱이 대여소(지정 또는 전체) 현황을 요청한다.<br>2. System이 관리자 권한을 확인한다.<br>3. System이 대여소별 거치대 수, 거치된 자전거 수, 빈 거치대 수, 장비 상태를 반환한다. |
| **Extensions** | 2a. 권한이 없는 경우:<br>　2a1. System이 거부를 반환하고 기록한다. Use-Case 종료(실패).<br>3a. 지정한 대여소가 없는 경우:<br>　3a1. System이 오류를 반환한다. Use-Case 종료(실패). |
| **Special Requirements** | QAS-09 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 관제 화면 갱신 주기에 따라 수시로 |
| **Related Requirements** | FR-18 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant S as 공공자전거 대여 서버
    AA->>S: getStationStatus(adminToken, stationId?)
    alt 권한 있음
        S-->>AA: 거치대 수, 거치 자전거 수, 빈 거치대 수, 장비 상태
    else 권한 없음
        S-->>AA: 거부
    end
```

### UC-06 잠금장치를 원격 제어한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-06 / 잠금장치를 원격 제어한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 관리자앱 |
| **Supporting Actors** | 잠금장치 |
| **Stakeholders & Interests** | 관리자: 장애 대응과 재배치를 위해 원격으로 잠그거나 풀고 싶다. 운영 기관: 비인가 해제 방지. |
| **Trigger** | 관리자가 거치대의 원격 잠금 또는 해제를 요청한다. |
| **Preconditions** | 관리자앱이 관리자 인증 정보를 갖고 있다. |
| **Postconditions (Success Guarantee)** | 거치대 잠금 상태가 요청대로 바뀐다. 재배치 목적 해제이면 자전거가 "재배치 중"으로 기록되고 재배치 기록이 생성된다. 재배치 추천이 다시 계산된다. |
| **Minimal Guarantee** | 비인가 요청은 실행되지 않는다. 모든 원격 제어 요청이 기록된다. |
| **Main Success Scenario** | 1. 관리자앱이 거치대, 동작(잠금/해제), 해제 목적(일반/재배치)을 지정해 원격 제어를 요청한다.<br>2. System이 관리자 권한과 거치대·자전거 상태를 확인한다.<br>3. System이 잠금장치에 잠금 또는 해제를 요청한다(lock / unlock).<br>4. 잠금장치가 바뀐 상태를 알린다(onLockStateChanged).<br>5. System이 거치대와 자전거 상태를 갱신하고 재배치 추천을 다시 계산한다.<br>6. System이 처리 결과를 관리자앱에 반환한다. |
| **Extensions** | 2a. 권한이 없는 경우:<br>　2a1. System이 거부를 반환하고 기록한다. Use-Case 종료(실패).<br>2b. 자전거가 거치된 거치대를 일반(GENERAL) 목적으로 해제하려는 경우:<br>　2b1. System이 "거치된 자전거는 재배치 목적으로만 해제 가능"을 반환하고 기록한다. Use-Case 종료(실패).<br>2c. 거치된 자전거가 "예약됨" 또는 "점검 중"인 상태에서 해제하려는 경우:<br>　2c1. System이 거부 사유를 반환하고 기록한다. Use-Case 종료(실패).<br>4a. FAULT가 오거나 설정 시간 안에 응답이 없는 경우:<br>　4a1. System이 거치대를 고장으로 기록하고 실패를 반환한다. Use-Case 종료(실패).<br>5a. 해제 목적이 재배치인 경우:<br>　5a1. System이 자전거를 "재배치 중"으로 기록하고 재배치 기록을 생성한다. 자전거에 "정비 필요" 표시가 있으면 그대로 유지한다. Step 6으로 간다. |
| **Special Requirements** | QAS-09 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 재배치 작업 시 하루 수천 건 |
| **Related Requirements** | FR-19, FR-23 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant S as 공공자전거 대여 서버
    participant LK as 잠금장치
    alt 잠금
        AA->>S: remoteLock(adminToken, dockId)
        S->>LK: lock(dockId)
    else 해제
        AA->>S: remoteUnlock(adminToken, dockId, purpose)
        alt 허용 범위 밖(거치 자전거의 GENERAL 해제, 예약됨·점검 중)
            S-->>AA: 거부(사유)
        else 허용
            S->>LK: unlock(dockId)
        end
    end
    LK->>S: onLockStateChanged(dockId, state)
    alt 성공
        S-->>AA: 결과(purpose = REBALANCE이면 자전거 "재배치 중")
    else FAULT 또는 timeout
        S-->>AA: 실패(장비 고장)
    end
```

### UC-07 재배치 추천 대여소를 조회한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-07 / 재배치 추천 대여소를 조회한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 관리자앱 |
| **Supporting Actors** | 없음 |
| **Stakeholders & Interests** | 관리자: 자전거가 부족하거나 넘치는 대여소를 빨리 알고 싶다. 이용자: 대여·반납할 자리가 있기를 원한다. |
| **Trigger** | 관리자가 재배치 추천 목록을 요청한다. |
| **Preconditions** | 관리자앱이 관리자 인증 정보를 갖고 있다. |
| **Postconditions (Success Guarantee)** | 시스템 상태가 바뀌지 않는다. |
| **Minimal Guarantee** | 인증되지 않은 요청에는 정보를 반환하지 않는다. |
| **Main Success Scenario** | 1. 관리자앱이 재배치 추천 목록을 요청한다.<br>2. System이 관리자 권한을 확인한다.<br>3. System이 최신 추천 목록(대여소, 사유: 자전거 부족 또는 빈 거치대 10% 미만, 현재 수치)을 반환한다. |
| **Extensions** | 2a. 권한이 없는 경우:<br>　2a1. System이 거부를 반환한다. Use-Case 종료(실패).<br>3a. 추천 대상이 없는 경우:<br>　3a1. System이 빈 목록을 반환한다. Use-Case 종료. |
| **Special Requirements** | QAS-09 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 재배치 계획 시 수시로 |
| **Related Requirements** | FR-22 (추천 재계산은 UC-02, UC-03, UC-06, UC-09의 상태 변경 시 수행) |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant S as 공공자전거 대여 서버
    AA->>S: getRebalanceRecommendations(adminToken)
    alt 권한 있음
        S-->>AA: 추천 목록(stationId, 사유, 현재 수치)
    else 권한 없음
        S-->>AA: 거부
    end
```

### UC-08 정비 완료를 처리한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-08 / 정비 완료를 처리한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | 관리자앱 |
| **Supporting Actors** | 없음 |
| **Stakeholders & Interests** | 정비 담당자: 정비가 끝난 자전거를 다시 운영에 넣고 싶다. 운영 기관: 가용 자전거 수 확보. |
| **Trigger** | 정비를 마친 뒤 관리자가 정비 완료를 요청한다. |
| **Preconditions** | 관리자앱이 관리자 인증 정보를 갖고 있다. |
| **Postconditions (Success Guarantee)** | 자전거의 "정비 필요" 표시가 해제되고, 거치 상태이면 "대여 가능"이 된다. |
| **Minimal Guarantee** | 비인가 요청은 실행되지 않는다. |
| **Main Success Scenario** | 1. 관리자앱이 자전거 ID로 정비 완료를 요청한다.<br>2. System이 관리자 권한과 자전거의 "정비 필요" 상태를 확인한다.<br>3. System이 "정비 필요" 표시를 해제하고 자전거를 "대여 가능"으로 바꾼다.<br>4. System이 처리 결과를 관리자앱에 반환한다. |
| **Extensions** | 2a. 권한이 없는 경우:<br>　2a1. System이 거부를 반환한다. Use-Case 종료(실패).<br>2b. 자전거가 "정비 필요" 상태가 아닌 경우:<br>　2b1. System이 오류를 반환한다. Use-Case 종료(실패). |
| **Special Requirements** | QAS-09 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 파손 판정 건수와 비슷함 |
| **Related Requirements** | FR-25 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant S as 공공자전거 대여 서버
    AA->>S: completeMaintenance(adminToken, bikeId)
    alt 권한 있음, 정비 필요 상태
        S-->>AA: 완료(자전거 대여 가능)
    else 권한 없음 또는 상태 불일치
        S-->>AA: 거부 또는 오류
    end
```

### UC-09 장비 상태를 감시한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-09 / 장비 상태를 감시한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | Timer |
| **Supporting Actors** | 인식 리더기, 잠금장치, 카메라, 키오스크, 관리자앱(알림 수신) |
| **Stakeholders & Interests** | 관리자: 고장을 빨리 알고 싶다. 이용자: 고장 거치대로 안내받지 않기를 원한다. 운영 기관: 24시간 서비스. |
| **Trigger** | 상태 수집 주기(기본 1분)가 돌아온다. |
| **Preconditions** | 없음 |
| **Postconditions (Success Guarantee)** | 모든 장비의 최신 상태와 수집 시각이 기록되고, 재배치 추천이 다시 계산된다. |
| **Minimal Guarantee** | 고장으로 판정된 장비의 거치대는 대여·반납 대상에서 빠진다. |
| **Main Success Scenario** | 1. Timer가 상태 수집 주기가 되었음을 알린다.<br>2. System이 각 장비에 상태를 조회한다(getStatus).<br>3. 각 장비가 정상(OK)을 반환한다.<br>4. System이 장비 상태를 기록하고 재배치 추천을 다시 계산한다. |
| **Extensions** | 3a. 장비가 FAULT를 반환한 경우:<br>　3a1. System이 장비를 고장으로 판정하고 해당 거치대를 대여·반납 대상에서 뺀다.<br>　3a2. System이 관리자앱에 장비 고장을 알린다. Step 4로 간다.<br>3b. 장비가 응답하지 않은 경우:<br>　3b1. System이 연속 무응답 횟수를 1 늘린다.<br>　3b2. 설정 횟수(기본 3회)에 도달하면 3a1로 간다. 아니면 Step 4로 간다.<br>3c. 고장 상태였던 장비가 OK를 반환한 경우:<br>　3c1. System이 고장을 해제하고 거치대를 대여·반납 대상에 자동으로 되돌린다.<br>　3c2. System이 관리자앱에 장비 복구를 알린다. Step 4로 간다. |
| **Special Requirements** | QAS-04, QAS-06, QAS-11 |
| **Technology & Data Variations** | 장비 공급사별 통신 방식 차이는 연동부가 흡수한다. |
| **Frequency of Occurrence** | 1분마다 약 230만 장비(초당 약 3.8만 건 조회, 5.2 규모 가정) |
| **Related Requirements** | FR-20, FR-21, FR-22 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor TM as Timer
    participant S as 공공자전거 대여 서버
    participant DV as 장비(리더기·잠금장치·카메라·키오스크)
    participant AA as 관리자앱
    TM->>S: collectDeviceStatus()
    loop 각 장비
        S->>DV: getStatus(deviceId)
        DV-->>S: OK / FAULT / 무응답
    end
    opt 고장 판정(FAULT 또는 연속 무응답 3회)
        S-->>AA: notify(장비 고장, deviceId)
    end
    opt 고장이던 장비가 OK
        S-->>AA: notify(장비 복구, deviceId)
    end
```

### UC-10 만료된 예약을 취소한다

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-10 / 만료된 예약을 취소한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | User-Goal |
| **Primary Actor** | Timer |
| **Supporting Actors** | 이용자앱(알림 수신) |
| **Stakeholders & Interests** | 예약한 이용자: 수수료가 환불되지 않으므로 만료 사실을 알고 싶다. 다른 이용자: 예약에 묶인 자전거가 빨리 풀리기를 원한다. 운영 기관: 수수료는 환불하지 않는다. |
| **Trigger** | Timer의 주기 tick(1초)이 온다. |
| **Preconditions** | 없음 |
| **Postconditions (Success Guarantee)** | 예약이 "만료"로 바뀌고, 지정 자전거가 "대여 가능"이 된다. 수수료는 환불되지 않는다. 이용자앱에 만료가 통지된다. |
| **Minimal Guarantee** | 이미 사용된 예약은 취소되지 않는다. |
| **Main Success Scenario** | 1. Timer가 주기 tick을 알린다(onTick).<br>2. System이 만료 시각(예약 후 15분)이 지난 "예약됨" 예약을 찾는다.<br>3. System이 각 예약을 "만료"로 바꾸고 지정 자전거를 "대여 가능"으로 되돌린다.<br>4. System이 각 예약의 이용자앱에 예약 만료를 알린다. |
| **Extensions** | 2a. 만료 대상 예약이 없는 경우:<br>　2a1. Use-Case 종료. ("사용됨"·"취소" 예약은 대상이 아니다.) |
| **Special Requirements** | 없음 |
| **Technology & Data Variations** | 없음 |
| **Frequency of Occurrence** | 사용되지 않은 예약 건수 |
| **Related Requirements** | FR-03 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    actor TM as Timer
    participant S as 공공자전거 대여 서버
    participant UA as 이용자앱
    TM->>S: onTick()
    loop 만료 시각이 지난 "예약됨" 예약마다
        Note over S: 만료 처리, 자전거 대여 가능
        S-->>UA: notify(예약 만료)
    end
```

### UC-11 파손을 점검한다 (Sub-function, UC-03에서 «include»)

| 항목 | 내용 |
|---|---|
| **Use-Case ID / Name** | UC-11 / 파손을 점검한다 |
| **Scope** | 공공자전거 대여 서버 |
| **Level** | Sub-function |
| **Primary Actor** | 인식 리더기(UC-03에서 이어짐) |
| **Supporting Actors** | 카메라, 관리자앱(알림 수신) |
| **Stakeholders & Interests** | 정비 담당자: 파손 자전거를 빠짐없이 알고 싶다. 이용자: 파손 자전거를 빌리지 않기를 원하고, 파손 판정이 요금에 영향을 주지 않기를 원한다. |
| **Trigger** | UC-03에서 반납 또는 재배치 거치가 확정된다. |
| **Preconditions** | 자전거가 거치대에 잠겨 있다. |
| **Postconditions (Success Guarantee)** | 점검 결과(이미지, 판정)가 기록된다. 자전거는 "점검 중"에서 "대여 가능"(정상) 또는 "정비 필요"(파손)로 바뀐다. |
| **Minimal Guarantee** | 판정 결과는 요금에 영향을 주지 않는다. |
| **Main Success Scenario** | 1. System이 거치대 카메라에 촬영을 요청한다(capture).<br>2. 카메라가 이미지를 반환한다.<br>3. System이 이미지로 파손 여부를 판정한다.<br>4. System이 "정상" 판정 결과를 기록하고 자전거를 "대여 가능"으로 바꾼다. 이미 "정비 필요" 표시가 있는 자전거(정비소로 옮기는 중)는 표시를 유지한다. |
| **Extensions** | 2a. 촬영에 실패하거나 응답이 없는 경우:<br>　2a1. System이 점검 불가를 기록하고, 자전거를 "대여 가능"으로 바꾸며(가용성 우선), 관리자앱에 카메라 고장을 알린다. Use-Case 종료.<br>3a. 파손으로 판정된 경우:<br>　3a1. System이 자전거를 "정비 필요"로 표시해 대여를 막는다.<br>　3a2. System이 관리자앱에 정비 필요를 알린다. 이용자앱에는 알리지 않는다. Use-Case 종료. |
| **Special Requirements** | QAS-03, QAS-10, QAS-11 |
| **Technology & Data Variations** | 이미지 판정은 시스템 내부 판정 모듈(AI)이 한다. |
| **Frequency of Occurrence** | 반납과 재배치 거치마다 1회 |
| **Related Requirements** | FR-16, FR-17, FR-24 |
| **Open Issues** | 없음 |

```mermaid
sequenceDiagram
    participant S as 공공자전거 대여 서버
    participant CM as 카메라
    participant AA as 관리자앱
    S->>CM: capture(dockId)
    CM-->>S: imageId, image
    alt 촬영 성공
        Note over S: 내부 판정 모듈로 파손 판정
        opt 파손
            S-->>AA: notify(정비 필요, bikeId)
        end
    else 촬영 실패 또는 timeout
        S-->>AA: notify(장비 고장, 카메라)
    end
```

> UC-11은 UC-03의 Step 9에서 이어지므로, 이 SSD에는 Actor가 시작하는 System Operation이 없다.

---

## 3. System Operations (External Interface)

SSD에서 외부 Actor가 System에 보내는 요청과 이벤트를 모았다. 시스템이 외부 Entity에 보내는 호출(approvePayment, lock 등)과 앱에 보내는 알림은 System Operation이 아니다.

| ID | System Operation | 호출 Actor | 반환 / 결과 | Use-Case |
|---|---|---|---|---|
| SO-01 | `searchStations(lat, lng)` | 이용자앱 | 대여소 목록 | UC-01 |
| SO-02 | `reserveBike(userId, stationId)` | 이용자앱 | reservationId, bikeId, expiresAt 또는 거부 | UC-01 |
| SO-03 | `rentBike(userId, bikeId)` | 이용자앱 | rentalId, startTime 또는 거부/실패 | UC-02 |
| SO-04 | `payOutstanding(userId)` | 이용자앱 | 결제 결과 | UC-04 |
| SO-05 | `onTagRead(dockId, bikeId)` | 인식 리더기 | 반납/재배치 거치 처리 시작 | UC-03 |
| SO-06 | `onLockStateChanged(dockId, state)` | 잠금장치 | 대여 시작, 반납 확정, 원격 제어 결과, 고장 처리 | UC-02, UC-03, UC-06 |
| SO-07 | `getStationStatus(adminToken, stationId?)` | 관리자앱 | 대여소 현황 | UC-05 |
| SO-08 | `remoteLock(adminToken, dockId)` | 관리자앱 | 처리 결과 | UC-06 |
| SO-09 | `remoteUnlock(adminToken, dockId, purpose)` | 관리자앱 | 처리 결과 | UC-06 |
| SO-10 | `getRebalanceRecommendations(adminToken)` | 관리자앱 | 추천 목록 | UC-07 |
| SO-11 | `completeMaintenance(adminToken, bikeId)` | 관리자앱 | 처리 결과 | UC-08 |
| SO-12 | `collectDeviceStatus()` | Timer | 상태 기록, 고장 판정 | UC-09 |
| SO-13 | `onTick()` | Timer | 만료 예약 처리. 응답 시간이 지난 잠금/해제 요청 처리, 결제 재조회 | UC-10 (UC-02 4a, UC-03 3a·7b, UC-06 4a의 타임아웃 포함) |

SRS 외부 인터페이스와의 대응
- SO-01~04는 IF-U1~U4에, SO-07~11은 IF-A1~A5에 대응한다.
- SO-05는 IF-R1, SO-06은 IF-L3, SO-12~13은 IF-T1~T2에 대응한다.
- 시스템이 호출하는 외부 API는 IF-P1, IF-P2, IF-L1, IF-L2, IF-C1, IF-K1, IF-K2, IF-D1이며, 모두 SSD에 나타난다.

---

## 4. Domain Model

RUP 가이드에 따라 개념 클래스, 속성(타입 없음), 연관과 다중성만 표기하고 오퍼레이션은 쓰지 않는다. 시스템 내부 개념은 `Internal`, 외부 Entity는 `External`(«actor»)에 둔다. External 집합은 Context Diagram, Use-Case Diagram과 같다.

```mermaid
classDiagram
    direction LR
    namespace External {
        class UserApp {
            <<actor>>
        }
        class AdminApp {
            <<actor>>
        }
        class TagReader {
            <<actor>>
        }
        class LockDevice {
            <<actor>>
        }
        class Camera {
            <<actor>>
        }
        class Kiosk {
            <<actor>>
        }
        class PaymentGateway {
            <<actor>>
        }
        class Timer {
            <<actor>>
        }
    }
    namespace Internal {
        class User {
            userId
            contact
            billingKey
            rentalRestricted
        }
        class Admin {
            adminId
        }
        class Station {
            stationId
            name
            location
            minBikeCount
        }
        class Dock {
            dockId
            available
        }
        class Bike {
            bikeId
            status
            maintenanceRequired
        }
        class Reservation {
            reservationId
            reservedAt
            expiresAt
            status
        }
        class Rental {
            rentalId
            startTime
            returnTime
            fee
            status
        }
        class Payment {
            orderId
            type
            amount
            status
            approvalNo
        }
        class FeePolicy {
            timeRate
            reservationFee
        }
        class Device {
            deviceId
            type
            status
            missedCount
            lastCollectedAt
        }
        class DamageInspection {
            imageId
            inspectedAt
            result
        }
        class Rebalancing {
            releasedAt
            placedAt
        }
        class RebalanceRecommendation {
            reason
            calculatedAt
        }
        class Notification {
            type
            content
            sentAt
        }
    }

    Station "1" -- "1..*" Dock : 보유
    Dock "1" -- "0..1" Bike : 거치
    Dock "1" -- "3" Device : 장착(리더기·잠금장치·카메라)
    Station "1" -- "1" Device : 설치(키오스크)
    User "1" -- "0..*" Reservation : 한다
    Reservation "0..*" -- "1" Bike : 지정
    Reservation "1" -- "1" Payment : 수수료
    Reservation "0..1" -- "0..1" Rental : 사용됨
    User "1" -- "0..*" Rental : 한다
    Rental "0..*" -- "1" Bike : 대상
    Rental "0..*" -- "1" Dock : 대여 거치대
    Rental "0..*" -- "0..1" Dock : 반납 거치대
    Rental "1" -- "0..1" Payment : 이용 요금
    Rental "0..*" -- "1" FeePolicy : 계산 기준
    User "1" -- "0..*" Payment : 청구 대상
    Bike "1" -- "0..*" DamageInspection : 점검됨
    DamageInspection "0..*" -- "1" Dock : 촬영 위치
    Admin "1" -- "0..*" Rebalancing : 수행
    Rebalancing "0..*" -- "1" Bike : 대상
    Rebalancing "0..*" -- "1" Dock : 출발
    Rebalancing "0..*" -- "0..1" Dock : 도착
    RebalanceRecommendation "0..*" -- "1" Station : 추천 대상
    Notification "0..*" -- "0..1" User : 수신
    Notification "0..*" -- "0..1" Admin : 수신

    UserApp ..> User : 대리
    AdminApp ..> Admin : 대리
    TagReader ..> Dock : 태그 인식 보고
    LockDevice ..> Dock : 잠금/해제
    Camera ..> DamageInspection : 이미지 제공
    Kiosk ..> Station : 결과 표시
    PaymentGateway ..> Payment : 승인
    Timer ..> Reservation : 만료
    Timer ..> Device : 상태 수집
```

| 개념 클래스 | 한글명 | 설명 |
|---|---|---|
| User | 이용자 | 빌링키와 대여 제한 여부를 가진다. |
| Admin | 관리자 | 인증된 관제 운영자 |
| Station | 대여소 | 위치와 최소 자전거 수(재배치 기준)를 가진다. |
| Dock | 거치대 | 장비 고장 여부에 따라 대여·반납 대상 여부(available)가 정해진다. |
| Bike | 자전거 | status: 대여 가능 / 예약됨 / 대여 중 / 재배치 중 / 점검 중. maintenanceRequired: "정비 필요" 표시(재배치로 정비소에 옮기는 중에도 유지되도록 status와 분리) |
| Reservation | 예약 | status: 예약됨 / 사용됨 / 만료 / 취소 |
| Rental | 대여 | status: 대여 중 / 반납 완료 |
| Payment | 결제 | type: 예약 수수료 / 이용 요금. status: 승인 / 미결제. orderId가 멱등키 |
| FeePolicy | 요금 정책 | 설정값(A-02) |
| Device | 장비 상태 기록 | 외부 장비(리더기·잠금장치·카메라·키오스크)의 상태를 시스템 안에 기록한 것 |
| DamageInspection | 파손 점검 | result: 정상 / 파손 / 점검 불가 |
| Rebalancing | 재배치 | 재배치 목적 원격 해제부터 다른 거치대 거치까지 |
| RebalanceRecommendation | 재배치 추천 | reason: 자전거 부족 / 빈 거치대 10% 미만 |
| Notification | 알림 | 이용자앱·관리자앱으로 보낸 알림 |

---

## 5. 품질 속성(QA)과 QAS

### 5.1 QA 도출

ISO/IEC 25010:2023 특성과 부특성을 쓴다. 파손 판정은 AI 기능이므로 ISO/IEC 25059:2023 속성을 추가로 쓴다.

| QA ID | 품질 속성 | 근거(SRS / 이해관계자) | QAS |
|---|---|---|---|
| QA-01 | Performance Efficiency > Time Behaviour | 초기 요구사항 "성능(대여·반납·파손 점검)", 이용자(빠른 대여·반납) | QAS-01, QAS-02, QAS-03 |
| QA-02 | Flexibility > Scalability | NFR-01(5만 대여소), 운영 기관(확장성) | QAS-04 |
| QA-03 | Reliability > Availability | NFR-02(24시간), 운영 기관, 이용자 | QAS-05 |
| QA-04 | Reliability > Fault Tolerance | FR-20, FR-21(장비 고장 탐지), 관리자 | QAS-06 |
| QA-05 | Functional Suitability > Functional Correctness | FR-05~FR-09(요금 중복·누락 금지), 이용자, 운영 기관, 결제 대행사 | QAS-07 |
| QA-06 | Security > Confidentiality | NFR-03, NFR-04(개인정보·빌링키), 이용자 | QAS-08 |
| QA-07 | Security > Authenticity | NFR-05(관리자 인증), 운영 기관(비인가 해제 방지) | QAS-09 |
| QA-08 | AI Functional Correctness (ISO/IEC 25059) | FR-16, FR-17(파손 판정), 정비 담당자, 이용자 | QAS-10 |
| QA-09 | Maintainability > Modifiability | NFR-06(정의된 인터페이스로만 연동), 장비 공급사, 개발/유지보수 조직(장비 교체 대응) | QAS-11 |

### 5.2 규모 가정 (Response Measure의 근거)

아래 값은 SRS의 "5만 대여소"에서 추정한 값으로, 이 문서에서는 설계 기준으로 쓰는 가정이다.

| 항목 | 가정 | 산출 |
|---|---|---|
| 대여소당 거치대 수 | 평균 15개 | 75만 거치대 |
| 장비 수 | 거치대당 3개(리더기·잠금장치·카메라) + 대여소당 키오스크 1개 | 약 230만 대 |
| 상태 수집 부하 | 1분 주기 | 초당 약 3.8만 건 조회 |
| 일 대여 건수 | 하루 약 200만 건 | 피크 시간 10% → 시간당 20만 건(약 56건/초), 순간 피크 5배 → **약 300건/초** |

### 5.3 QAS

#### QAS-01 대여 응답 시간

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-01 / 대여 승인과 잠금 해제 요청 시간 |
| **Quality Attribute** | Performance Efficiency > Time Behaviour |
| **Traced QA / Use-Case** | QA-01 / UC-02 |
| **Source of Stimulus** | 이용자앱 |
| **Stimulus** | 대여 요청(rentBike) |
| **Artifact** | 공공자전거 대여 서버의 대여 처리 기능 |
| **Environment** | 피크 운영(대여 요청 300건/초) |
| **Response** | 승인 조건을 확인하고 잠금장치에 unlock을 보낸다. |
| **Response Measure** | 요청 수신부터 unlock 송신까지 p95 1초 이내, p99 2초 이내 |
| **Priority (Importance, Difficulty)** | (H, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>이용자앱"] -- "Stimulus<br/>rentBike 요청" --> ART
    subgraph ENV["Environment: 피크 운영, 대여 요청 300건/초"]
        ART["Artifact<br/>대여 서버 대여 처리 기능"]
    end
    ART -- "Response<br/>승인 조건 확인 후 unlock 송신" --> RM["Response Measure<br/>p95 1초, p99 2초 이내"]
```

#### QAS-02 반납 확정 시간

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-02 / 반납 확정과 통지 시간 |
| **Quality Attribute** | Performance Efficiency > Time Behaviour |
| **Traced QA / Use-Case** | QA-01 / UC-03 |
| **Source of Stimulus** | 인식 리더기 |
| **Stimulus** | 태그 인식(onTagRead) |
| **Artifact** | 공공자전거 대여 서버의 반납 처리 기능 |
| **Environment** | 피크 운영(반납 300건/초) |
| **Response** | lock을 보내고, LOCKED를 받으면 반납을 확정해 결제를 기다리지 않고 키오스크와 이용자앱에 반납 확정과 요금을 통지한다. |
| **Response Measure** | onTagRead 수신부터 lock 송신까지 p95 0.5초 이내. LOCKED 수신부터 키오스크 표시 요청과 이용자앱 통지까지 p95 2초 이내(결제 대행 상태와 무관) |
| **Priority (Importance, Difficulty)** | (H, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>인식 리더기"] -- "Stimulus<br/>onTagRead" --> ART
    subgraph ENV["Environment: 피크 운영, 반납 300건/초"]
        ART["Artifact<br/>대여 서버 반납 처리 기능"]
    end
    ART -- "Response<br/>잠금, 반납 확정, 결제 전 통지" --> RM["Response Measure<br/>lock 송신 p95 0.5초<br/>LOCKED→반납 통지 p95 2초"]
```

#### QAS-03 파손 점검 시간

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-03 / 반납 후 파손 판정 시간 |
| **Quality Attribute** | Performance Efficiency > Time Behaviour |
| **Traced QA / Use-Case** | QA-01 / UC-11 |
| **Source of Stimulus** | 인식 리더기(UC-03 반납 확정에서 이어짐) |
| **Stimulus** | 반납 확정 |
| **Artifact** | 공공자전거 대여 서버의 파손 판정 모듈 |
| **Environment** | 피크 운영(반납 300건/초) |
| **Response** | 촬영을 요청하고 파손을 판정해 결과를 기록한다. |
| **Response Measure** | 반납 확정부터 판정 결과 기록까지 p95 10초 이내 |
| **Priority (Importance, Difficulty)** | (M, H) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>인식 리더기(반납 확정)"] -- "Stimulus<br/>반납 확정" --> ART
    subgraph ENV["Environment: 피크 운영, 반납 300건/초"]
        ART["Artifact<br/>파손 판정 모듈"]
    end
    ART -- "Response<br/>capture, 판정, 결과 기록" --> RM["Response Measure<br/>p95 10초 이내"]
```

#### QAS-04 규모 확장

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-04 / 전국 규모 장비 상태 수집 |
| **Quality Attribute** | Flexibility > Scalability |
| **Traced QA / Use-Case** | QA-02 / UC-09 |
| **Source of Stimulus** | Timer |
| **Stimulus** | 상태 수집 주기 도래(collectDeviceStatus) |
| **Artifact** | 공공자전거 대여 서버의 장비 감시 기능 |
| **Environment** | 5만 대여소, 약 230만 장비 운영. 이후 대여소가 2배로 늘어남 |
| **Response** | 모든 장비의 상태를 한 주기 안에 수집한다. 대여소가 늘면 서버 노드를 추가해 대응한다. |
| **Response Measure** | 230만 장비 수집을 1분 주기 안에 100% 완료한다. 대여소 2배 증가 시 코드 변경 없이 노드 추가만으로 같은 기준을 만족한다. |
| **Priority (Importance, Difficulty)** | (H, H) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>Timer"] -- "Stimulus<br/>수집 주기 도래" --> ART
    subgraph ENV["Environment: 230만 장비, 이후 대여소 2배 증가"]
        ART["Artifact<br/>장비 감시 기능"]
    end
    ART -- "Response<br/>전 장비 상태 수집, 노드 추가로 확장" --> RM["Response Measure<br/>1분 안에 100% 수집<br/>2배 증가 시 코드 변경 0"]
```

#### QAS-05 24시간 가용성

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-05 / 서버 노드 장애 시 서비스 지속 |
| **Quality Attribute** | Reliability > Availability |
| **Traced QA / Use-Case** | QA-03 / UC-01, UC-02, UC-03 |
| **Source of Stimulus** | 서버 내부 노드(하드웨어·프로세스) |
| **Stimulus** | 노드 1대가 멈춤 |
| **Artifact** | 공공자전거 대여 서버 전체 |
| **Environment** | 정상 운영(24시간) |
| **Response** | 장애를 감지하고 남은 노드로 요청을 넘긴다. 진행 중인 대여·반납 기록을 보존한다. |
| **Response Measure** | 월 가용성 99.95% 이상, 장애 전환 30초 이내, 대여·반납 기록 손실 0건 |
| **Priority (Importance, Difficulty)** | (H, H) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>서버 내부 노드"] -- "Stimulus<br/>노드 1대 정지" --> ART
    subgraph ENV["Environment: 정상 운영, 24시간"]
        ART["Artifact<br/>대여 서버 전체"]
    end
    ART -- "Response<br/>장애 감지, 남은 노드로 전환, 기록 보존" --> RM["Response Measure<br/>월 99.95%, 전환 30초 이내<br/>기록 손실 0건"]
```

#### QAS-06 장비 고장 탐지

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-06 / 잠금장치 고장 탐지와 격리 |
| **Quality Attribute** | Reliability > Fault Tolerance |
| **Traced QA / Use-Case** | QA-04 / UC-09, UC-02 |
| **Source of Stimulus** | 잠금장치 |
| **Stimulus** | 전원 차단으로 응답이 없음 |
| **Artifact** | 공공자전거 대여 서버의 장비 감시 기능 |
| **Environment** | 정상 운영 |
| **Response** | 고장으로 판정하고 해당 거치대를 대여·반납 대상에서 빼며 관리자앱에 알린다. |
| **Response Measure** | 고장 발생부터 관리자 알림까지 4분 이내(1분 주기 × 연속 3회 + 여유 1분). 판정 이후 그 거치대에 대한 대여 승인 0건 |
| **Priority (Importance, Difficulty)** | (H, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>잠금장치"] -- "Stimulus<br/>전원 차단, 무응답" --> ART
    subgraph ENV["Environment: 정상 운영"]
        ART["Artifact<br/>장비 감시 기능"]
    end
    ART -- "Response<br/>고장 판정, 거치대 제외, 관리자앱 알림" --> RM["Response Measure<br/>4분 이내 알림<br/>고장 거치대 대여 승인 0건"]
```

#### QAS-07 요금 결제 정확성

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-07 / 결제 응답 유실 시 중복·누락 방지 |
| **Quality Attribute** | Functional Suitability > Functional Correctness |
| **Traced QA / Use-Case** | QA-05 / UC-01, UC-03, UC-04 |
| **Source of Stimulus** | 결제 대행 |
| **Stimulus** | approvePayment 승인 후 응답이 유실됨(서버 입장에서는 timeout) |
| **Artifact** | 공공자전거 대여 서버의 결제 처리 기능, 결제 기록 |
| **Environment** | 정상 운영 |
| **Response** | 같은 orderId로 getPaymentStatus를 조회해 결과를 확정한다. 다시 승인을 요청할 때도 같은 orderId만 쓴다. |
| **Response Measure** | 중복 승인 0건, 결과 미확정 상태로 남는 결제 0건, 결과 확정까지 5분 이내 |
| **Priority (Importance, Difficulty)** | (H, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>결제 대행"] -- "Stimulus<br/>승인 후 응답 유실, timeout" --> ART
    subgraph ENV["Environment: 정상 운영"]
        ART["Artifact<br/>결제 처리 기능, 결제 기록"]
    end
    ART -- "Response<br/>같은 orderId로 결과 조회 후 확정" --> RM["Response Measure<br/>중복 0건, 미확정 0건<br/>5분 이내 확정"]
```

#### QAS-08 개인정보 기밀성

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-08 / 개인정보·빌링키 노출 방지 |
| **Quality Attribute** | Security > Confidentiality |
| **Traced QA / Use-Case** | QA-06 / UC-01, UC-03, UC-04 |
| **Source of Stimulus** | 외부 공격자 |
| **Stimulus** | 통신 구간을 도청하거나 저장소를 탈취하려 함 |
| **Artifact** | 이용자 개인정보(식별정보, 연락처, 대여 이력)와 빌링키 저장소, 통신 구간 |
| **Environment** | 정상 운영 |
| **Response** | 모든 통신을 암호화하고, 저장된 개인정보와 빌링키를 암호화하며, 개인정보 접근을 기록한다. |
| **Response Measure** | 평문 통신 0건(TLS 1.2 이상), 카드번호 저장 0건, 저장소 탈취 시 평문으로 읽히는 개인정보 0건, 개인정보 접근 로그 기록률 100% |
| **Priority (Importance, Difficulty)** | (H, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>외부 공격자"] -- "Stimulus<br/>통신 도청, 저장소 탈취 시도" --> ART
    subgraph ENV["Environment: 정상 운영"]
        ART["Artifact<br/>개인정보·빌링키 저장소, 통신 구간"]
    end
    ART -- "Response<br/>통신·저장 암호화, 접근 기록" --> RM["Response Measure<br/>평문 통신 0건, 카드번호 저장 0건<br/>접근 로그 100%"]
```

#### QAS-09 관리자 인증

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-09 / 비인가 원격 해제 차단 |
| **Quality Attribute** | Security > Authenticity |
| **Traced QA / Use-Case** | QA-07 / UC-05, UC-06, UC-07, UC-08 |
| **Source of Stimulus** | 관리자앱을 통한 비인가 사용자 |
| **Stimulus** | 인증 정보 없이 또는 위조된 인증 정보로 remoteUnlock을 요청 |
| **Artifact** | 공공자전거 대여 서버의 관리자 기능 |
| **Environment** | 정상 운영 |
| **Response** | 요청을 거부하고 기록한다. 연속 실패가 이어지면 관리자에게 알린다. |
| **Response Measure** | 비인가 원격 해제 성공 0건, 거부 기록률 100%, 같은 출처의 연속 실패 5회 시 1분 이내 알림 |
| **Priority (Importance, Difficulty)** | (H, L) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>관리자앱 경유 비인가 사용자"] -- "Stimulus<br/>위조 인증으로 remoteUnlock" --> ART
    subgraph ENV["Environment: 정상 운영"]
        ART["Artifact<br/>관리자 기능"]
    end
    ART -- "Response<br/>거부, 기록, 연속 실패 시 알림" --> RM["Response Measure<br/>비인가 해제 0건, 기록 100%<br/>5회 실패 시 1분 이내 알림"]
```

#### QAS-10 파손 판정 정확도 (AI)

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-10 / 파손 판정 정확도 |
| **Quality Attribute** | AI Functional Correctness (ISO/IEC 25059:2023) |
| **Traced QA / Use-Case** | QA-08 / UC-11 |
| **Source of Stimulus** | 카메라 |
| **Stimulus** | 반납 자전거 이미지 |
| **Artifact** | 공공자전거 대여 서버의 파손 판정 모듈 |
| **Environment** | 정상 운영(주간·야간·우천 이미지 포함) |
| **Response** | 파손 / 정상을 판정한다. |
| **Response Measure** | 라벨된 검증 이미지 셋 기준 파손 재현율(Recall) 95% 이상, 정상 자전거 오탐률 5% 이하 |
| **Priority (Importance, Difficulty)** | (H, H) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>카메라"] -- "Stimulus<br/>반납 자전거 이미지" --> ART
    subgraph ENV["Environment: 정상 운영, 주간·야간·우천"]
        ART["Artifact<br/>파손 판정 모듈"]
    end
    ART -- "Response<br/>파손 / 정상 판정" --> RM["Response Measure<br/>Recall 95% 이상<br/>오탐률 5% 이하"]
```

#### QAS-11 장비 교체 변경 용이성

| 항목 | 내용 |
|---|---|
| **QAS ID / 이름** | QAS-11 / 잠금장치 공급사 교체 |
| **Quality Attribute** | Maintainability > Modifiability |
| **Traced QA / Use-Case** | QA-09 / UC-02, UC-03, UC-09, UC-11 |
| **Source of Stimulus** | 장비 공급사(개발/유지보수 조직이 반영) |
| **Stimulus** | 통신 프로토콜이 다른 새 잠금장치 모델 도입 |
| **Artifact** | 공공자전거 대여 서버의 장비 연동부 |
| **Environment** | 개발 시점 |
| **Response** | 새 모델용 연동 모듈만 추가한다. 대여·반납 로직은 바꾸지 않는다. |
| **Response Measure** | 변경 모듈 1개(새 연동 모듈), 대여·반납 로직 변경 0줄, 5 man-day 이내 반영 |
| **Priority (Importance, Difficulty)** | (M, M) |

```mermaid
flowchart LR
    SRC["Source of Stimulus<br/>장비 공급사"] -- "Stimulus<br/>새 잠금장치 모델 도입" --> ART
    subgraph ENV["Environment: 개발 시점"]
        ART["Artifact<br/>장비 연동부"]
    end
    ART -- "Response<br/>연동 모듈만 추가" --> RM["Response Measure<br/>변경 모듈 1개, 핵심 로직 변경 0줄<br/>5 man-day 이내"]
```

### 5.4 QAS 간 Trade-off

| 충돌 | 내용 | 방향 |
|---|---|---|
| QAS-02 ↔ QAS-07 | 결제 결과를 확정한 뒤에 반납을 통지하면, 결제 대행이 지연될 때 반납 통지도 늦어진다. | 반납 확정·요금 통지를 결제보다 먼저 보내고 결제 결과는 따로 알린다(UC-03). 반납 응답 시간은 결제 대행과 무관해지고, 결제 정확성은 orderId와 재조회로 지킨다. |
| QAS-04 ↔ QAS-06 | 수집 주기를 줄이면 고장을 빨리 찾지만 수집 부하(초당 3.8만 건)가 비례해서 늘어난다. | 주기와 무응답 횟수를 설정값(NFR-07)으로 두고, 기본값 1분 × 3회로 시작한다. |
| QAS-03 ↔ QAS-10 | 정확한 판정 모델일수록 판정 시간이 길어진다. | 판정 시간 10초 안에서 정확도 기준을 만족하는 모델을 고른다. |
| QAS-08 ↔ QAS-01, QAS-02 | 통신·저장 암호화가 응답 시간을 늘린다. | 응답 시간 기준(QAS-01, QAS-02)은 암호화를 포함해 측정한다. |
| QAS-05 ↔ QAS-07 | 노드 장애 전환 중에 결제 요청이 이중으로 나갈 수 있다. | orderId 멱등키로 결제 정확성을 우선한다. |

---

## 6. 추적성 매트릭스

### 6.1 FR → Use-Case

| FR | Use-Case | FR | Use-Case |
|---|---|---|---|
| FR-01 | UC-01 | FR-14 | UC-03 |
| FR-02 | UC-01 | FR-15 | UC-03 |
| FR-03 | UC-10 | FR-16 | UC-11 |
| FR-04 | UC-01, UC-02 | FR-17 | UC-11 |
| FR-05 | UC-03 | FR-18 | UC-05 |
| FR-06 | UC-03 | FR-19 | UC-06 |
| FR-07 | UC-01, UC-03, UC-04 | FR-20 | UC-09 |
| FR-08 | UC-01, UC-02, UC-03, UC-04 | FR-21 | UC-09, UC-02, UC-03 |
| FR-09 | UC-04 | FR-22 | UC-07, UC-09 |
| FR-10 | UC-02 | FR-23 | UC-06 |
| FR-11 | UC-02 | FR-24 | UC-03, UC-11 |
| FR-12 | UC-02 | FR-25 | UC-08 |
| FR-13 | UC-03 | | |

FR 25개가 모두 Use-Case에 추적된다.

### 6.2 일관성 점검

| 점검 | 결과 |
|---|---|
| Use-Case Diagram Actor 집합 = Context Diagram 외부 Entity 집합 | 일치(8개: 이용자앱, 관리자앱, 인식 리더기, 잠금장치, 카메라, 키오스크, 결제 대행, Timer) |
| SSD에서 쓰는 외부 API가 Context Diagram에 정의됨 | 일치(IF-P1, P2, L1, L2, C1, K1, K2, D1) |
| Domain Model External 집합 = Actor 집합 | 일치 |
| 각 Use-Case의 Special Requirements에 쓴 QAS가 존재하고, QAS의 Traced Use-Case와 서로 맞음 | 일치 |
| 모든 QA가 근거와 최소 1개의 QAS를 가짐 | 일치 |

---

## 7. SRA 결정 사항

SRS에 없거나 SRA 작성 중 열려 있던 사항을 Grilling으로 결정한 결과이다. SRS에 영향을 준 결정은 SRS에도 반영했다.

| # | 결정 | 반영 위치 |
|---|---|---|
| D-01 | 시간 트리거(예약 만료, 장비 상태 수집)는 Timer Actor로 표현한다. | SRS 2.1, 2.3, IF-T1, IF-T2 / UC-09, UC-10 |
| D-02 | 예약할 때는 자전거를 임시로 확보한 뒤 수수료를 결제하고, 결제가 실패하면 확보를 해제한다. | UC-01 Step 5~7 |
| D-03 | 대여·재배치 기록이 없는 자전거가 거치되면 잠그고 관리자앱에 이상 반납을 알린다. | UC-03 2b, SRS IF-A6 |
| D-04 | 고장 장비가 다시 OK를 반환하면 자동으로 대여·반납 대상에 되돌리고 관리자앱에 복구를 알린다. | UC-09 3c, SRS FR-21 |
| D-05 | 촬영에 실패하면 가용성을 우선해 자전거를 "대여 가능"으로 두고 관리자앱에 카메라 고장을 알린다. | UC-11 2a, SRS FR-16 |
| D-06 | 키오스크 안내 메시지는 별도 API `showMessage`(IF-K2)로 보낸다. | UC-03 3a, SRS IF-K2 |
| D-07 | 규모 가정과 QAS 수치는 설계 기준으로 쓰는 가정값으로 확정한다. | 5.2, 5.3 |
| D-08 | 반납 확정부터 파손 판정이 끝날 때까지 자전거를 "점검 중"으로 두고 대여를 막는다. | UC-02 2c, UC-03, UC-11, Domain Model, SRS FR-11, FR-16 |
| D-09 | 반납 확정·요금 통지를 결제보다 먼저 보내고, 결제 결과는 이용자앱에 따로 알린다. 키오스크 `showReturnResult`에서 `paymentResult`를 뺀다. | UC-03, QAS-02, 5.4, SRS FR-14, IF-K1 |
| D-10 | 예약이 만료되면 이용자앱에 알린다. | UC-10, SRS FR-03 |
| D-11 | 미결제가 여러 건이면 건별로 각자의 orderId로 차례로 결제하고, 모두 승인되어야 대여 제한을 푼다. | UC-04, SRS FR-09 |
| D-12 | 설정값 기본값: 조회 반경 500 m, 최소 자전거 수 거치대의 20%, 잠금/해제 확인 10초, 결제 응답 3초, 결제 재조회 최대 3회·1분 간격, 상태 수집 1분, 무응답 3회 | SRS NFR-07 |
| D-13 | 원격 해제 허용 범위: 빈 거치대는 일반 목적 허용, 자전거가 거치된 거치대는 재배치 목적만 허용("정비 필요" 자전거 이동 포함, 표시 유지), 예약됨·점검 중 자전거는 거부. 원격 잠금은 항상 허용 | UC-06 2b, 2c, 5a, UC-11, Domain Model, SRS FR-19 |
| D-14 | Timer 이벤트는 `collectDeviceStatus()`(1분)와 `onTick()`(1초) 두 개로 한다. `onTick`이 예약 만료, 잠금/해제 응답 타임아웃, 결제 재조회를 처리한다(SDD 설계 결정). | SO-13, UC-10, SRS IF-T2 |
| D-15 | 관리자 System Operation은 인증 정보 `adminToken`을 첫 파라미터로 받는다(NFR-05, QAS-09). | SO-07~SO-11, SRS IF-A1~A5 |
