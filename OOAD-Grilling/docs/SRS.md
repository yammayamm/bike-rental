# SRS: 공공자전거 대여 시스템

> IEEE Std 830-1998 구조를 따르는 간략 명세. 품질 속성(QA)은 SRA 단계에서 정의한다.

## 1. Introduction

### 1.1 Purpose
전국 공공자전거 대여소의 대여·반납·요금 정산과 운영 관제를 지원하는 **공공자전거 대여 서버**의 요구사항을 정의한다. 이 문서는 SRA(Use Case, SSD, Domain Model, QA/QAS)의 입력이 된다.

### 1.2 Scope
- **개발 대상**: 공공자전거 대여 서버(백엔드)
- **범위 외**: 이용자앱, 관리자앱, 각 장비, 결제 대행 시스템 자체(모두 외부 Entity), 회원가입/로그인/카드 등록, 요금 정책 관리, 키오스크에서의 대여

### 1.3 Definitions
| 용어 | 정의 |
|---|---|
| 대여소(Station) | 여러 거치대가 설치된 장소 |
| 거치대(Dock) | 잠금장치·인식 리더기·카메라가 달린 자전거 거치 단위 |
| 빌링키(billingKey) | 카드 등록 시 결제 대행이 발급한 자동결제 키 |
| orderId | 결제 1건을 식별하는 멱등키 |
| 미결제 | 결제 승인이 실패해 남아 있는 요금 |
| 정비 필요 | 파손 판정으로 대여가 차단된 자전거 상태 |
| 재배치 중 | 관리자가 재배치 목적으로 원격 해제한 자전거 상태 |
| 점검 중 | 반납 확정부터 파손 판정이 끝날 때까지의 자전거 상태. 대여할 수 없다. |

### 1.4 References
- `docs/preliminary_requirement.md`: 초기 요구사항
- IEEE Std 830-1998

## 2. Overall Description

### 2.1 Product Perspective: System Context Diagram

```mermaid
flowchart LR
    UA["이용자앱"]
    AA["관리자앱"]
    SYS(["공공자전거 대여 서버"])
    RD["인식 리더기"]
    LK["잠금장치"]
    CM["카메라"]
    KS["키오스크"]
    PG["결제 대행 시스템"]
    TM["Timer"]

    TM -- "collectDeviceStatus / onTick" --> SYS
    UA -- "searchStations / reserveBike / rentBike / payOutstanding" --> SYS
    SYS -- "알림: 반납 확정·결제 결과·결제 실패·예약 만료" --> UA
    AA -- "getStationStatus / remoteLock / remoteUnlock / getRebalanceRecommendations / completeMaintenance" --> SYS
    SYS -- "알림: 장비 고장·장비 복구·정비 필요" --> AA
    RD -- "onTagRead" --> SYS
    SYS -- "lock / unlock" --> LK
    LK -- "onLockStateChanged" --> SYS
    SYS -- "capture" --> CM
    SYS -- "showReturnResult / showMessage" --> KS
    SYS -- "approvePayment / getPaymentStatus" --> PG
    SYS -- "getStatus" --> RD & LK & CM & KS
```

### 2.2 Stakeholders
| 이해관계자 | Needs / Concerns / Interests |
|---|---|
| 이용자 | 빠른 대여·반납, 정확한 요금, 개인정보 보호 |
| 관리자(관제 운영자) | 실시간 현황, 장비 고장 알림, 재배치 추천 |
| 정비 담당자 | 파손·정비 필요 자전거 파악 |
| 운영 기관(지자체/공단) | 24시간 서비스, 정산 정확성, 확장성 |
| 결제 대행사 | 정확한 결제 요청, 중복 승인 방지 |
| 장비 공급사 | 명확한 연동 인터페이스 |
| 개발/유지보수 조직 | 변경 용이성, 장비 교체 대응 |

### 2.3 User Characteristics (Actors)
- **이용자앱**: 이용자의 조회·예약·대여·재결제 요청을 서버에 전달하고 알림을 받는다.
- **관리자앱**: 인증된 관리자의 관제·원격 제어·정비 처리 요청을 서버에 전달하고 알림을 받는다.
- **Timer**: 시간에 의한 트리거를 발생시킨다. 장비 상태 수집 주기(1분)마다 `collectDeviceStatus`를, 1초마다 `onTick`을 보낸다. `onTick`이 오면 시스템은 만료된 예약, 응답 시간이 지난 잠금/해제 요청, 결제 재조회 대상을 처리한다.

### 2.4 Constraints
NFR(3.3) 참조.

### 2.5 Assumptions and Dependencies
- A-01 이용자는 회원가입·로그인·카드 등록(빌링키 발급)을 이미 마쳤다.
- A-02 요금 정책(시간 요금, 예약 수수료)은 설정값으로 주어진다.
- A-03 QR 코드와 인식 태그는 자전거에 부착되어 있으며 `bikeId`를 담는다.
- A-04 이용자 위치는 이용자앱이 스마트폰 GPS 좌표로 제공한다. 외부 지도/위치 서비스는 쓰지 않는다.
- A-05 이용자 알림은 이용자앱으로 보낸다. 외부 푸시 서비스는 쓰지 않는다.
- A-06 결제 대행 시스템은 `orderId` 기준으로 멱등 승인을 보장한다.

## 3. Specific Requirements

### 3.1 External Interfaces

#### 3.1.1 Provided: 서버 → 이용자앱 / 관리자앱
| ID | 호출자 | Operation | 입력 | 출력 |
|---|---|---|---|---|
| IF-U1 | 이용자앱 | `searchStations` | lat, lng | 대여소 목록 {stationId, 대여 가능 자전거 수, 빈 거치대 수, 이용 요금} |
| IF-U2 | 이용자앱 | `reserveBike` | userId, stationId | {reservationId, bikeId, expiresAt} \| 실패 사유 |
| IF-U3 | 이용자앱 | `rentBike` | userId, bikeId | {rentalId, startTime} \| 거부 사유 |
| IF-U4 | 이용자앱 | `payOutstanding` | userId | 결제 결과 |
| IF-U5 | 서버 → 이용자앱 | `notify` | 반납 확정(요금) / 결제 결과(승인·실패) / 반납 미확정 안내 / 예약 만료 | - |
| IF-A1 | 관리자앱 | `getStationStatus` | adminToken, stationId? | {거치대 수, 거치 자전거 수, 빈 거치대 수, 장비 상태} |
| IF-A2 | 관리자앱 | `remoteLock` | adminToken, dockId | 결과 |
| IF-A3 | 관리자앱 | `remoteUnlock` | adminToken, dockId, purpose(GENERAL \| REBALANCE) | 결과 |
| IF-A4 | 관리자앱 | `getRebalanceRecommendations` | adminToken | 추천 대여소 목록 {stationId, 사유} |
| IF-A5 | 관리자앱 | `completeMaintenance` | adminToken, bikeId | 결과 |
| IF-A6 | 서버 → 관리자앱 | `notify` | 장비 고장 / 장비 복구 / 정비 필요 / 이상 반납 | - |

#### 3.1.2 Required: 외부 Entity가 제공하거나 발생시키는 API
| ID | 외부 Entity | 방향 | Operation | 입력 | 출력 |
|---|---|---|---|---|---|
| IF-P1 | 결제 대행 | 서버 → PG | `approvePayment` | billingKey, orderId, amount | {result: APPROVED \| DECLINED \| ERROR, approvalNo, reason} |
| IF-P2 | 결제 대행 | 서버 → PG | `getPaymentStatus` | orderId | {status, approvalNo} |
| IF-R1 | 인식 리더기 | 리더기 → 서버 (이벤트) | `onTagRead` | dockId, bikeId | - |
| IF-L1 | 잠금장치 | 서버 → 잠금장치 | `lock` | dockId | 접수 결과 |
| IF-L2 | 잠금장치 | 서버 → 잠금장치 | `unlock` | dockId | 접수 결과 |
| IF-L3 | 잠금장치 | 잠금장치 → 서버 (이벤트) | `onLockStateChanged` | dockId, state(LOCKED \| UNLOCKED \| FAULT) | - |
| IF-C1 | 카메라 | 서버 → 카메라 | `capture` | dockId | {imageId, image} |
| IF-K1 | 키오스크 | 서버 → 키오스크 | `showReturnResult` | stationId, dockId, bikeId, fee | - |
| IF-K2 | 키오스크 | 서버 → 키오스크 | `showMessage` | stationId, message | - |
| IF-D1 | 리더기·잠금장치·카메라·키오스크 | 서버 → 장비 | `getStatus` | deviceId | {OK \| FAULT, detail} |
| IF-T1 | Timer | Timer → 서버 (이벤트) | `collectDeviceStatus` | - | - |
| IF-T2 | Timer | Timer → 서버 (이벤트) | `onTick` | - | - |

### 3.2 Functional Requirements

**조회/예약 및 결제**
- **FR-01 대여소 조회**: 이용자앱이 보낸 좌표를 기준으로 설정 반경 안의 대여소를 찾고, 대여소별 대여 가능 자전거 수, 빈 거치대 수, 이용 요금을 제공한다. 고장 장비가 있는 거치대는 집계에서 제외한다.
- **FR-02 자전거 예약**: 이용자가 대여소를 선택하면 예약 수수료를 빌링키로 선결제(IF-P1)한다. 승인되면 대여 가능한 자전거 1대를 지정해 "예약됨"으로 표시한다. 승인에 실패하면 예약을 만들지 않는다.
- **FR-03 예약 만료**: 예약은 15분간 유지되고, 이후 자동 취소된다. 수수료는 환불하지 않으며, 만료 사실을 이용자앱에 알린다.
- **FR-04 이용 제한**: 이용자 1명은 동시에 예약 1건, 대여 1건만 가질 수 있다. 예약 중에 다른 자전거를 대여하면 기존 예약은 환불 없이 취소된다.
- **FR-05 요금 계산**: 이용 요금은 `max(0, 시간요금(대여 시작~반납 확정) − 예약 수수료)`로 계산한다.
- **FR-06 자동 결제**: 반납이 확정되면 이용 요금을 빌링키로 자동 결제(IF-P1)한다. 결제 1건마다 고유한 orderId를 부여한다.
- **FR-07 중복·누락 방지**: 같은 결제 건은 같은 orderId로만 요청한다. 응답이 불명확하면(타임아웃, ERROR) `getPaymentStatus`(IF-P2)로 결과를 확인한 뒤 처리한다.
- **FR-08 결제 실패 처리**: 결제가 실패하면 미결제로 기록하고 이용자앱에 알린다. 미결제가 해결될 때까지 대여를 제한한다.
- **FR-09 미결제 재결제**: 이용자앱 요청이 오면 미결제 건을 하나씩 각자의 기존 orderId로 다시 결제한다. 모든 건이 승인되어야 대여 제한을 푼다.

**대여 및 반납**
- **FR-10 QR 대여 요청**: 이용자앱이 QR에서 읽은 bikeId로 대여를 요청한다. 예약 없이도 요청할 수 있다.
- **FR-11 대여 승인**: 미결제 요금, 해당 자전거의 정비 필요·점검 중 상태, 타인 예약이 모두 없을 때만 승인하고 해당 거치대에 `unlock`(IF-L2)을 보낸다.
- **FR-12 대여 시작 확정**: `UNLOCKED` 이벤트(IF-L3)를 받은 시점을 대여 시작으로 기록한다. 본인 예약은 "사용됨"으로 바꾼다. `FAULT`를 받거나 타임아웃되면 대여는 성립하지 않고, 예약은 유지되며, 해당 거치대를 고장으로 처리한다(FR-21).
- **FR-13 반납 잠금**: 어느 대여소에서든 `onTagRead`(IF-R1)를 받으면 해당 거치대에 `lock`(IF-L1)을 보낸다.
- **FR-14 반납 확정**: `LOCKED` 이벤트를 받으면 반납을 확정하고, 결제 결과를 기다리지 않고 키오스크(IF-K1)와 이용자앱에 반납 확정과 요금을 알린다. 이어서 요금을 결제하고(FR-06), 결제 결과는 이용자앱에 따로 알린다.
- **FR-15 잠금 실패 처리**: 설정 시간 안에 `LOCKED`가 오지 않거나 `FAULT`가 오면 반납을 확정하지 않는다. 대여 시간은 계속 올라가고, 다른 거치대에 반납하라고 이용자앱과 키오스크(IF-K2)에 안내하며, 해당 거치대를 고장으로 처리한다(FR-21).
- **FR-16 파손 점검**: 반납이 확정되면 자전거를 "점검 중"으로 두고 `capture`(IF-C1)로 촬영한 뒤, 내부 판정 모듈로 파손 여부를 판정한다. 정상이면 "대여 가능"으로 바꾼다. 촬영에 실패하면 "대여 가능"으로 바꾸고 관리자앱에 카메라 고장을 알린다.
- **FR-17 파손 처리**: 파손으로 판정되면 해당 자전거를 "정비 필요"로 표시해 대여를 차단하고, 관리자앱에 알린다. 요금과 무관하며 이용자에게는 알리지 않는다.

**관제 및 관리**
- **FR-18 대여소 현황 조회**: 관리자앱에 대여소별 거치대 수, 거치된 자전거 수, 빈 거치대 수, 장비 상태를 제공한다.
- **FR-19 원격 잠금/해제**: 관리자앱 요청에 따라 지정 거치대에 `lock`/`unlock`을 보낸다. 해제할 때는 목적(일반 / 재배치)을 받는다. 원격 잠금은 항상 허용한다. 원격 해제는 빈 거치대면 일반 목적으로 허용하고, 자전거가 거치된 거치대면 재배치 목적만 허용한다("정비 필요" 자전거를 옮길 때도 재배치 목적을 쓰며 표시는 유지한다). 거치된 자전거가 "예약됨" 또는 "점검 중"이면 해제를 거부한다.
- **FR-20 장비 상태 수집**: 리더기, 잠금장치, 카메라, 키오스크의 상태를 설정 주기(기본 1분)로 `getStatus`(IF-D1) 수집한다.
- **FR-21 고장 판정 및 알림**: `FAULT`를 받거나 설정 횟수(기본 3회) 연속으로 응답이 없으면 고장으로 판정한다. 관리자앱에 알리고, 해당 거치대를 대여/반납 대상에서 제외한다. 고장 장비가 다시 정상을 반환하면 자동으로 대상에 되돌리고 관리자앱에 복구를 알린다.
- **FR-22 재배치 추천**: 거치된 자전거 수가 대여소별 최소 기준보다 적거나, 빈 거치대 비율이 10% 미만인 대여소를 추천 목록으로 만든다. 목록은 상태가 바뀔 때(대여, 반납, 장비 상태 수집) 다시 계산하고 관리자앱에 제공한다.
- **FR-23 재배치 해제**: 재배치 목적으로 원격 해제된 자전거는 "재배치 중"으로 기록한다.
- **FR-24 재배치 반영**: "재배치 중"인 자전거가 다른 대여소에 거치되면(태그 인식 → 잠금 확인) 요금 정산 없이 해당 대여소 재고에 반영한다. 파손 점검(FR-16, FR-17)은 똑같이 수행한다.
- **FR-25 정비 완료**: 관리자앱의 정비 완료 처리에 따라 "정비 필요" 표시를 해제해 대여 가능 상태로 되돌린다.

### 3.3 Non-Functional Requirements (Development / Operation Constraints)
| ID | 분류 | 제약 |
|---|---|---|
| NFR-01 | Operation | 전국 5만 개 대여소와 그 장비를 수용해야 한다. |
| NFR-02 | Operation | 24시간 연중무휴로 서비스해야 한다. |
| NFR-03 | Operation | 카드번호를 보관하지 않고 빌링키만 보관한다. 보관하는 개인정보는 이용자 식별정보, 연락처, 대여 이력(위치·시간)으로 한정한다. |
| NFR-04 | Operation | 앱, 장비, 결제 대행과의 모든 통신 구간을 암호화한다. |
| NFR-05 | Operation | 관리자 기능은 인증된 관리자만 사용할 수 있다. |
| NFR-06 | Development | 외부 Entity와는 3.1에 정의한 인터페이스로만 연동한다. |
| NFR-07 | Development | 아래 정책 값은 설정값으로 관리한다(괄호 안은 기본값): 예약 유지(15분), 조회 반경(500 m), 대여소별 최소 자전거 수(거치대 수의 20%), 잠금/해제 확인 타임아웃(10초), 결제 응답 타임아웃(3초), 결제 결과 재조회(최대 3회, 1분 간격), 상태 수집 주기(1분), 무응답 허용 횟수(3회). |
