# SDD: 공공자전거 대여 시스템 설계 명세서

> IEEE Std 1016-2009를 준용한다. 입력은 [SRS.md](SRS.md)와 [SRA.md](SRA.md)이다. 다이어그램은 OMG UML 2.x 표기를 Mermaid로 그린다.
> Dynamic Model-Driven 순서를 따른다. 4장에서 Use-Case별 Sequence Diagram(SD)을 먼저 정의하고, 6장에서 모든 SD를 반영한 Class Diagram 하나를 완성한다.

## 목차
1. 개요
2. Context Viewpoint
3. Composition Viewpoint
4. Interaction Viewpoint (Sequence Diagrams)
5. State Dynamics Viewpoint
6. Logical Viewpoint (Class Diagram)
7. Interface Viewpoint
8. 추적성과 일관성

---

## 1. 개요

### 1.1 목적과 범위
SRA에서 정의한 System Operation(SO-01~SO-13)을 구현하는 **공공자전거 대여 서버**의 정적 구조(클래스)와 동적 상호작용(SD)을 정의한다. 구현(04 단계, C++)은 이 문서의 클래스와 상호작용만 구현한다. 웹 시뮬레이터의 화면(HTML/JS)은 시스템 밖의 테스트 도구이며, 서버 쪽 연결부(`HttpApiServer`, `Simulated*`)는 이 문서에 포함한다.

### 1.2 설계 결정 (Grilling 결과)

| ID | 결정 |
|---|---|
| DD-01 | 레이어 구조는 Boundary → Controller → Domain Service → Domain Entity / Port / Repository 순이다. Domain은 Port와 Repository **인터페이스**에만 의존한다(DIP). |
| DD-02 | 저장소는 Repository 인터페이스 12개와, 이를 모두 구현하는 In-Memory 구현 `InMemoryDataStore` 하나로 둔다. DB는 범위 밖이다. |
| DD-03 | 잠금/해제 결과는 비동기 이벤트(`onLockStateChanged`)로 받는다. 보낸 명령은 `PendingLockCommand`로 기록하고, 결과 이벤트나 Timer `onTick`의 타임아웃으로 처리한다. |
| DD-04 | Timer 이벤트는 `collectDeviceStatus()`(1분)와 `onTick()`(1초) 두 개다. `onTick`은 예약 만료, 잠금/해제 타임아웃, 결제 재조회를 처리한다(SRA D-14). |
| DD-05 | 시간은 `IClock`, 파손 판정 AI는 `IDamageClassifier`, ID 발급은 `IIdGenerator` Port로 추상화한다. 판정 모듈은 Stub 구현만 둔다. |
| DD-06 | 웹 시뮬레이터 연결: `HttpApiServer`가 REST 요청을 Controller로 넘긴다. `Simulated*` Port 구현체는 시스템이 보낸 명령과 알림을 `SimulationOutbox`에 쌓고, 브라우저가 이를 가져간다. 라이브러리는 cpp-httplib와 nlohmann/json을 쓴다. |
| DD-07 | Controller는 7개다: Reservation, Rental, Return, LockEvent, Payment, Admin, Monitoring. 공통 로직은 Domain Service로 공유한다. |
| DD-08 | 동시성: `HttpApiServer`가 mutex 하나로 모든 요청을 직렬로 처리한다. Domain은 단일 스레드로 가정한다. |
| DD-09 | 알림 Port는 `IUserNotifier`와 `IAdminNotifier`로 나눈다(ISP). |
| DD-10 | 오류는 예외 대신 `Result<T>`(성공 값 또는 `ErrorCode` + 메시지)로 돌려준다. 값이 없는 결과는 `Status = Result<Empty>`를 쓴다. |
| DD-11 | 재배치 추천은 상태를 바꾼 Controller가 `RebalanceAdvisor::recalculate(stationId)`를 직접 호출해 다시 계산한다. |
| DD-12 | reservationId, rentalId, orderId 등은 `IIdGenerator`로 발급한다. orderId는 `Payment`에 저장해 재결제와 재조회 때 다시 쓴다. |

### 1.3 공통 타입 규칙 (C++)
- `Timestamp = std::int64_t`(Epoch 초), `Money = std::int64_t`(원), 모든 ID는 `std::string`이다.
- 값이 없을 수 있는 필드는 `std::optional<T>`, 목록은 `std::vector<T>`를 쓴다.
- 구현 언어는 C++17이다.

---

## 2. Context Viewpoint

시스템 경계와 외부 Entity는 SRS 2.1과 같다. 설계에서는 각 외부 Entity가 아래 설계 요소와 연결된다.

```mermaid
flowchart LR
    subgraph EXT_IN["입력 Actor"]
        UA["이용자앱"]
        AA["관리자앱"]
        RD["인식 리더기"]
        LKE["잠금장치(이벤트)"]
        TM["Timer"]
    end
    subgraph SYS["공공자전거 대여 서버"]
        HTTP["HttpApiServer"]
        CTRL["Controllers"]
        PORTS["Ports"]
        HTTP --> CTRL --> PORTS
    end
    subgraph EXT_OUT["출력 대상 외부 Entity"]
        LKC["잠금장치(명령)"]
        CM["카메라"]
        KS["키오스크"]
        PG["결제 대행"]
        DV["장비 상태(리더기·잠금장치·카메라·키오스크)"]
        UAN["이용자앱(알림)"]
        AAN["관리자앱(알림)"]
    end
    UA & AA & RD & LKE & TM --> HTTP
    PORTS -- "ILockDevice" --> LKC
    PORTS -- "ICamera" --> CM
    PORTS -- "IKiosk" --> KS
    PORTS -- "IPaymentGateway" --> PG
    PORTS -- "IDeviceStatusProbe" --> DV
    PORTS -- "IUserNotifier" --> UAN
    PORTS -- "IAdminNotifier" --> AAN
```

---

## 3. Composition Viewpoint

### 3.1 레이어와 패키지

```mermaid
flowchart TB
    subgraph boundary["boundary"]
        HttpApiServer
    end
    subgraph controller["controller"]
        RC[ReservationController]
        RNC[RentalController]
        RTC[ReturnController]
        LEC[LockEventController]
        PC[PaymentController]
        AC[AdminController]
        MC[MonitoringController]
    end
    subgraph service["service (Domain Service)"]
        SSS[StationStatusService]
        PS[PaymentService]
        FC[FeeCalculator]
        RA[RebalanceAdvisor]
        DIS[DamageInspectionService]
        DHS[DeviceHealthService]
    end
    subgraph domain["domain (Entity, Value, Enum)"]
        ENT["User, Admin, Station, Dock, Bike, Reservation, Rental, Payment, Device,<br/>DamageInspection, Rebalancing, RebalanceRecommendation, PendingLockCommand,<br/>FeePolicy, SystemConfig, DTOs, Result"]
    end
    subgraph port["port (interface)"]
        PRT["IPaymentGateway, ILockDevice, ICamera, IKiosk, IDeviceStatusProbe,<br/>IUserNotifier, IAdminNotifier, IClock, IIdGenerator, IDamageClassifier"]
    end
    subgraph repository["repository (interface)"]
        REPO["IUserRepository, IAdminRepository, IStationRepository, IDockRepository,<br/>IBikeRepository, IReservationRepository, IRentalRepository, IPaymentRepository,<br/>IDeviceRepository, IInspectionRepository, IRebalancingRepository, IPendingCommandRepository"]
    end
    subgraph infra["infrastructure (구현체)"]
        INF["InMemoryDataStore, Simulated* (Port 구현), SimulationOutbox, ManualClock,<br/>SequentialIdGenerator, StubDamageClassifier, SampleDataSeeder"]
    end
    subgraph app["app"]
        Application
    end
    boundary --> controller --> service --> domain
    controller --> domain
    controller --> port
    controller --> repository
    service --> port
    service --> repository
    infra -. "implements" .-> port
    infra -. "implements" .-> repository
    app --> boundary
    app --> infra
```

의존 규칙
- 화살표 방향으로만 의존한다. `domain`, `port`, `repository`는 `infrastructure`를 모른다.
- `Application`은 Composition Root이다. 모든 구현체를 만들어 생성자로 주입한다.

### 3.2 소스 구조(04 단계 구현 기준)

```
src/
  domain/       Result.h, Types.h(enum·DTO), entity 클래스
  port/         I*.h (외부 Entity Port, IClock, IIdGenerator, IDamageClassifier)
  repository/   I*Repository.h
  service/      StationStatusService, PaymentService, FeeCalculator, RebalanceAdvisor,
                DamageInspectionService, DeviceHealthService
  controller/   7개 Controller
  infra/        InMemoryDataStore, Simulated*, SimulationOutbox, ManualClock,
                SequentialIdGenerator, StubDamageClassifier, SampleDataSeeder
  boundary/     HttpApiServer
  app/          Application, main.cpp
tests/          Google Test
simulator/web/  index.html, simulator.js (시스템 밖 테스트 도구)
```

---

## 4. Interaction Viewpoint (Sequence Diagrams)

표기 규칙
- SD는 SRA의 SSD를 확장한 것이다. **SSD의 입력 메시지(System Operation)와 외부 API 호출, 출력(응답·알림)은 SD에 같은 이름과 순서로 나타난다.**
- `HttpApiServer`는 모든 SD에서 요청을 Controller로 그대로 넘기므로 생략한다(7.1 매핑 참고).
- `Repo`는 Repository 인터페이스(`I*Repository`)들을 묶어 표시한 것이고, 메시지는 `xxxRepo.operation()` 형태로 실제 인터페이스와 오퍼레이션을 적는다.
- 비동기 결과: SSD에서 잠금장치 이벤트 뒤에 오던 응답(대여 시작, 원격 제어 결과)은 설계에서 알림 Port(`IUserNotifier`, `IAdminNotifier`)로 전달한다. 요청에 대한 즉시 응답은 "접수" 또는 "거부"이다.

### SD-01 자전거를 예약한다 (UC-01, SO-01·SO-02)

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant RC as :ReservationController
    participant SSS as :StationStatusService
    participant DHS as :DeviceHealthService
    participant PS as :PaymentService
    participant Repo as «repositories»
    participant ID as :IIdGenerator
    participant CK as :IClock
    participant PG as 결제 대행 :IPaymentGateway

    UA->>RC: searchStations(lat, lng)
    RC->>SSS: searchNearby(lat, lng)
    SSS->>Repo: stationRepo.findAll()
    loop 반경 안의 대여소마다
        SSS->>Repo: dockRepo.findByStation(stationId)
        SSS->>DHS: isDockOperational(dockId)
        SSS->>Repo: bikeRepo.findById(bikeId)
    end
    SSS-->>RC: vector StationSummary
    RC-->>UA: ok(StationSummary 목록) 또는 fail(InvalidInput)

    UA->>RC: reserveBike(userId, stationId)
    RC->>Repo: userRepo.findById(userId)
    RC->>Repo: reservationRepo.findActiveByUser(userId)
    RC->>Repo: rentalRepo.findActiveByUser(userId)
    RC->>PS: hasUnpaid(userId)
    alt 이용 제한, 미결제
        RC-->>UA: fail(ActiveReservationExists / ActiveRentalExists / OutstandingPayment)
    else 예약 가능
        RC->>Repo: dockRepo.findByStation(stationId)
        RC->>DHS: isDockOperational(dockId)
        RC->>Repo: bikeRepo.findById(bikeId)
        alt 대여 가능 자전거 없음
            RC-->>UA: fail(NoAvailableBike)
        else 자전거 있음
            Note over RC: Bike.setStatus(Reserved) 임시 확보
            RC->>Repo: bikeRepo.save(bike)
            RC->>ID: generate("RSV")
            RC->>PS: chargeReservationFee(userId, reservationId)
            PS->>ID: generate("ORD")
            PS->>PG: approvePayment(billingKey, orderId, reservationFee)
            PG-->>PS: ApprovalResponse
            opt result = Error
                PS->>PG: getPaymentStatus(orderId)
                PG-->>PS: PaymentStatusResponse
            end
            alt 승인
                PS->>Repo: paymentRepo.save(payment)
                PS-->>RC: ok(Payment)
                RC->>CK: now()
                RC->>Repo: reservationRepo.save(reservation)
                RC-->>UA: ok(ReservationInfo)
            else 거절 또는 불명확
                PS-->>RC: fail(PaymentDeclined)
                Note over RC: Bike.setStatus(Available) 확보 해제
                RC->>Repo: bikeRepo.save(bike)
                RC-->>UA: fail(PaymentDeclined)
            end
        end
    end
```

### SD-02 자전거를 대여한다 (UC-02, SO-03, 결과는 SD-12에서 분배)

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant RNC as :RentalController
    participant PS as :PaymentService
    participant DHS as :DeviceHealthService
    participant Repo as «repositories»
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant LK as 잠금장치 :ILockDevice

    UA->>RNC: rentBike(userId, bikeId)
    RNC->>Repo: userRepo.findById(userId)
    RNC->>PS: hasUnpaid(userId)
    RNC->>Repo: rentalRepo.findActiveByUser(userId)
    RNC->>Repo: bikeRepo.findById(bikeId)
    RNC->>Repo: reservationRepo.findActiveByBike(bikeId)
    RNC->>DHS: isDockOperational(dockId)
    RNC->>Repo: pendingRepo.findByDock(dockId)
    alt 승인 조건 불충족
        RNC-->>UA: fail(OutstandingPayment / ActiveRentalExists / BikeNotRentable / ReservedByOther / DockUnavailable / BikeNotDocked / CommandPending)
    else 승인
        RNC->>CK: now()
        RNC->>ID: generate("CMD")
        RNC->>Repo: pendingRepo.save(PendingLockCommand RentUnlock)
        RNC->>LK: unlock(dockId)
        RNC-->>UA: ok(RentalAccepted)
    end
```

**SD-02b 해제 결과 처리** (`RentalController::handleUnlockResult`, SD-12나 SD-10에서 호출)

```mermaid
sequenceDiagram
    participant LEC as :LockEventController
    participant RNC as :RentalController
    participant Repo as «repositories»
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant DHS as :DeviceHealthService
    participant RA as :RebalanceAdvisor
    participant UN as 이용자앱 :IUserNotifier

    LEC->>RNC: handleUnlockResult(command, state)
    alt state = Unlocked
        RNC->>CK: now()
        RNC->>ID: generate("RNT")
        RNC->>Repo: rentalRepo.save(rental)
        Note over RNC: Bike: status Rented, dockId 해제 / Dock: bikeId 해제
        RNC->>Repo: bikeRepo.save(bike)
        RNC->>Repo: dockRepo.save(dock)
        RNC->>Repo: reservationRepo.findActiveByUser(userId)
        opt 예약 있음
            Note over RNC: 같은 자전거면 Used, 다른 자전거면 Cancelled + 그 자전거 Available
            RNC->>Repo: reservationRepo.save(reservation)
        end
        RNC->>RA: recalculate(stationId)
        RNC->>UN: notifyRentalStarted(userId, rentalId, startTime)
    else state = Fault 또는 타임아웃
        RNC->>DHS: reportFault(lockDeviceId, detail)
        RNC->>UN: notifyRentalFailed(userId, bikeId, reason)
    end
```

### SD-03 자전거를 반납한다 (UC-03, SO-05, 결과는 SD-12에서 분배)

```mermaid
sequenceDiagram
    actor RD as 인식 리더기
    participant RTC as :ReturnController
    participant DHS as :DeviceHealthService
    participant Repo as «repositories»
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant LK as 잠금장치 :ILockDevice
    participant KS as 키오스크 :IKiosk
    participant UN as 이용자앱 :IUserNotifier
    participant AN as 관리자앱 :IAdminNotifier

    RD->>RTC: onTagRead(dockId, bikeId)
    RTC->>Repo: dockRepo.findById(dockId)
    RTC->>Repo: bikeRepo.findById(bikeId)
    RTC->>Repo: pendingRepo.findByDock(dockId)
    RTC->>Repo: rentalRepo.findActiveByBike(bikeId)
    RTC->>Repo: rebalancingRepo.findActiveByBike(bikeId)
    RTC->>DHS: isDockOperational(dockId)
    alt 거치대 장비 고장 (2c)
        RTC->>KS: showMessage(stationId, 다른 거치대 반납 안내)
        opt 대여 중인 자전거
            RTC->>UN: notifyReturnNotConfirmed(userId, bikeId, message)
        end
        RTC-->>RD: fail(DockUnavailable)
    else 거치대 정상
        opt 대여·재배치 기록 없음 (2b)
            RTC->>AN: notifyAbnormalReturn(dockId, bikeId)
        end
        RTC->>CK: now()
        RTC->>ID: generate("CMD")
        RTC->>Repo: pendingRepo.save(ReturnLock / RebalanceReturnLock / AbnormalLock)
        RTC->>LK: lock(dockId)
        RTC-->>RD: ok
    end
```

**SD-03b 잠금 결과 처리** (`ReturnController::handleLockResult`)

```mermaid
sequenceDiagram
    participant LEC as :LockEventController
    participant RTC as :ReturnController
    participant Repo as «repositories»
    participant CK as :IClock
    participant FC as :FeeCalculator
    participant PS as :PaymentService
    participant DIS as :DamageInspectionService
    participant RA as :RebalanceAdvisor
    participant DHS as :DeviceHealthService
    participant KS as 키오스크 :IKiosk
    participant UN as 이용자앱 :IUserNotifier

    LEC->>RTC: handleLockResult(command, state)
    alt state = Locked
        RTC->>CK: now()
        Note over RTC: Dock.bikeId 설정, Bike.dockId 설정
        alt ReturnLock (대여 반납)
            RTC->>Repo: rentalRepo.findActiveByBike(bikeId)
            RTC->>FC: calculate(startTime, returnTime, hadReservation)
            Note over RTC: Rental.complete(dockId, returnTime, fee), Bike status Inspecting
            RTC->>Repo: rentalRepo.save(rental)
            RTC->>Repo: bikeRepo.save(bike)
            RTC->>Repo: dockRepo.save(dock)
            RTC->>KS: showReturnResult(stationId, dockId, bikeId, fee)
            RTC->>UN: notifyReturnConfirmed(userId, rentalId, fee)
            opt fee > 0
                RTC->>PS: chargeUsageFee(userId, rentalId, fee)
            end
        else RebalanceReturnLock (재배치 거치)
            RTC->>Repo: rebalancingRepo.findActiveByBike(bikeId)
            Note over RTC: Rebalancing.place(dockId, now), Bike status Inspecting
            RTC->>Repo: rebalancingRepo.save(rebalancing)
            RTC->>Repo: bikeRepo.save(bike)
            RTC->>Repo: dockRepo.save(dock)
        else AbnormalLock (이상 반납)
            RTC->>Repo: bikeRepo.save(bike)
            RTC->>Repo: dockRepo.save(dock)
        end
        RTC->>RA: recalculate(stationId)
        opt ReturnLock 또는 RebalanceReturnLock
            RTC->>DIS: inspect(bikeId, dockId)
        end
    else state = Fault 또는 타임아웃 (3a)
        RTC->>DHS: reportFault(lockDeviceId, detail)
        RTC->>KS: showMessage(stationId, 다른 거치대 반납 안내)
        opt ReturnLock
            RTC->>UN: notifyReturnNotConfirmed(userId, bikeId, message)
        end
    end
```

**SD-03c 이용 요금 결제** (`PaymentService::chargeUsageFee`)

```mermaid
sequenceDiagram
    participant RTC as :ReturnController
    participant PS as :PaymentService
    participant Repo as «repositories»
    participant ID as :IIdGenerator
    participant CK as :IClock
    participant PG as 결제 대행 :IPaymentGateway
    participant UN as 이용자앱 :IUserNotifier

    RTC->>PS: chargeUsageFee(userId, rentalId, amount)
    PS->>Repo: userRepo.findById(userId)
    PS->>ID: generate("ORD")
    PS->>PG: approvePayment(billingKey, orderId, amount)
    PG-->>PS: ApprovalResponse
    opt result = Error (7b)
        PS->>PG: getPaymentStatus(orderId)
        PG-->>PS: PaymentStatusResponse
    end
    alt 승인
        PS->>Repo: paymentRepo.save(payment Approved)
        PS->>UN: notifyPaymentResult(userId, orderId, true, amount)
    else 거절 (7a)
        PS->>Repo: paymentRepo.save(payment Unpaid)
        PS->>UN: notifyPaymentResult(userId, orderId, false, amount)
    else 결과 불명확
        PS->>CK: now()
        Note over PS: status Unknown, nextRequeryAt = now + 60초
        PS->>Repo: paymentRepo.save(payment Unknown)
    end
```

### SD-04 미결제 요금을 결제한다 (UC-04, SO-04)

```mermaid
sequenceDiagram
    actor UA as 이용자앱
    participant PC as :PaymentController
    participant PS as :PaymentService
    participant Repo as «repositories»
    participant PG as 결제 대행 :IPaymentGateway

    UA->>PC: payOutstanding(userId)
    PC->>PS: payOutstanding(userId)
    PS->>Repo: userRepo.findById(userId)
    PS->>Repo: paymentRepo.findUnpaidByUser(userId)
    alt 미결제 없음
        PS-->>PC: fail(NotFound)
        PC-->>UA: fail(NotFound)
    else 미결제 있음
        loop 미결제 건마다 (거절되면 중단)
            PS->>PG: approvePayment(billingKey, 기존 orderId, amount)
            PG-->>PS: ApprovalResponse
            opt result = Error
                PS->>PG: getPaymentStatus(orderId)
                PG-->>PS: PaymentStatusResponse
            end
            opt 승인
                PS->>Repo: paymentRepo.save(payment Approved)
            end
        end
        PS-->>PC: ok(PaymentSummary)
        PC-->>UA: ok(PaymentSummary)
    end
```

### SD-05 대여소 현황을 조회한다 (UC-05, SO-07)

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant AC as :AdminController
    participant Repo as «repositories»
    participant SSS as :StationStatusService
    participant DHS as :DeviceHealthService

    AA->>AC: getStationStatus(adminToken, stationId)
    AC->>Repo: adminRepo.findByToken(adminToken)
    alt 인증 실패
        AC-->>AA: fail(Unauthorized)
    else 인증 성공
        alt stationId 지정
            AC->>SSS: getStatus(stationId)
        else 전체
            AC->>SSS: listAllStatus()
        end
        SSS->>Repo: dockRepo.findByStation(stationId)
        SSS->>DHS: faultDeviceIds(stationId)
        SSS-->>AC: StationStatus
        AC-->>AA: ok(StationStatus 목록) 또는 fail(NotFound)
    end
```

### SD-06 잠금장치를 원격 제어한다 (UC-06, SO-08·SO-09, 결과는 SD-12에서 분배)

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant AC as :AdminController
    participant Repo as «repositories»
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant LK as 잠금장치 :ILockDevice

    alt 잠금
        AA->>AC: remoteLock(adminToken, dockId)
    else 해제
        AA->>AC: remoteUnlock(adminToken, dockId, purpose)
    end
    AC->>Repo: adminRepo.findByToken(adminToken)
    AC->>Repo: dockRepo.findById(dockId)
    AC->>Repo: pendingRepo.findByDock(dockId)
    opt 해제이고 자전거가 거치됨
        AC->>Repo: bikeRepo.findById(bikeId)
    end
    alt 인증 실패, 허용 범위 밖, 대기 명령 있음
        AC-->>AA: fail(Unauthorized / NotAllowed / CommandPending / NotFound)
    else 허용
        AC->>CK: now()
        AC->>ID: generate("CMD")
        AC->>Repo: pendingRepo.save(RemoteLock / RemoteUnlock)
        alt 잠금
            AC->>LK: lock(dockId)
        else 해제
            AC->>LK: unlock(dockId)
        end
        AC-->>AA: ok
    end
```

**SD-06b 원격 제어 결과 처리** (`AdminController::handleRemoteResult`)

```mermaid
sequenceDiagram
    participant LEC as :LockEventController
    participant AC as :AdminController
    participant Repo as «repositories»
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant DHS as :DeviceHealthService
    participant RA as :RebalanceAdvisor
    participant AN as 관리자앱 :IAdminNotifier

    LEC->>AC: handleRemoteResult(command, state)
    alt 성공 (Locked 또는 Unlocked)
        opt RemoteUnlock, purpose = Rebalance, 자전거 거치됨
            AC->>CK: now()
            AC->>ID: generate("RBL")
            Note over AC: Bike status Rebalancing(정비 필요 표시 유지), Dock.bikeId 해제
            AC->>Repo: rebalancingRepo.save(rebalancing)
            AC->>Repo: bikeRepo.save(bike)
            AC->>Repo: dockRepo.save(dock)
        end
        AC->>RA: recalculate(stationId)
        AC->>AN: notifyRemoteControlResult(dockId, true, message)
    else Fault 또는 타임아웃
        AC->>DHS: reportFault(lockDeviceId, detail)
        AC->>AN: notifyRemoteControlResult(dockId, false, message)
    end
```

### SD-07 재배치 추천 대여소를 조회한다 (UC-07, SO-10)

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant AC as :AdminController
    participant Repo as «repositories»
    participant RA as :RebalanceAdvisor

    AA->>AC: getRebalanceRecommendations(adminToken)
    AC->>Repo: adminRepo.findByToken(adminToken)
    alt 인증 실패
        AC-->>AA: fail(Unauthorized)
    else 인증 성공
        AC->>RA: recommendations()
        RA-->>AC: vector RebalanceRecommendation
        AC-->>AA: ok(추천 목록)
    end
```

### SD-08 정비 완료를 처리한다 (UC-08, SO-11)

```mermaid
sequenceDiagram
    actor AA as 관리자앱
    participant AC as :AdminController
    participant Repo as «repositories»

    AA->>AC: completeMaintenance(adminToken, bikeId)
    AC->>Repo: adminRepo.findByToken(adminToken)
    AC->>Repo: bikeRepo.findById(bikeId)
    alt 인증 실패, 자전거 없음, 정비 필요 아님
        AC-->>AA: fail(Unauthorized / NotFound / InvalidState)
    else 정비 필요 자전거
        Note over AC: Bike.setMaintenanceRequired(false)
        AC->>Repo: bikeRepo.save(bike)
        AC-->>AA: ok
    end
```

### SD-09 장비 상태를 감시한다 (UC-09, SO-12)

```mermaid
sequenceDiagram
    actor TM as Timer
    participant MC as :MonitoringController
    participant DHS as :DeviceHealthService
    participant Repo as «repositories»
    participant CK as :IClock
    participant PR as 장비 :IDeviceStatusProbe
    participant AN as 관리자앱 :IAdminNotifier
    participant RA as :RebalanceAdvisor

    TM->>MC: collectDeviceStatus()
    MC->>DHS: collectAll()
    DHS->>Repo: deviceRepo.findAll()
    DHS->>CK: now()
    loop 장비마다
        DHS->>PR: getStatus(deviceId)
        PR-->>DHS: DeviceStatusResponse
        alt Fault 또는 무응답 누적 3회 (정상이던 장비)
            Note over DHS: Device.health = Fault
            DHS->>AN: notifyDeviceFault(deviceId, detail)
        else Ok (고장이던 장비)
            Note over DHS: Device.health = Ok, missedCount = 0
            DHS->>AN: notifyDeviceRecovered(deviceId)
        end
        DHS->>Repo: deviceRepo.save(device)
    end
    MC->>RA: recalculateAll()
    MC-->>TM: ok
```

### SD-10 만료된 예약을 취소한다 + 주기 처리 (UC-10, SO-13)

```mermaid
sequenceDiagram
    actor TM as Timer
    participant MC as :MonitoringController
    participant Repo as «repositories»
    participant CK as :IClock
    participant UN as 이용자앱 :IUserNotifier
    participant LEC as :LockEventController
    participant PS as :PaymentService

    TM->>MC: onTick()
    MC->>CK: now()
    MC->>Repo: reservationRepo.findExpiredActive(now)
    loop 만료 예약마다
        Note over MC: Reservation status Expired, Bike status Available
        MC->>Repo: reservationRepo.save(reservation)
        MC->>Repo: bikeRepo.save(bike)
        MC->>UN: notifyReservationExpired(userId, reservationId)
    end
    MC->>Repo: pendingRepo.findExpired(now)
    loop 타임아웃 명령마다 (UC-02 4a, UC-03 3a, UC-06 4a)
        MC->>LEC: handleTimeout(command)
    end
    MC->>PS: processRequeries()
    MC-->>TM: ok
```

**SD-10b 결제 재조회** (`PaymentService::processRequeries`, UC-03 7b)

```mermaid
sequenceDiagram
    participant MC as :MonitoringController
    participant PS as :PaymentService
    participant Repo as «repositories»
    participant CK as :IClock
    participant PG as 결제 대행 :IPaymentGateway
    participant UN as 이용자앱 :IUserNotifier

    MC->>PS: processRequeries()
    PS->>CK: now()
    PS->>Repo: paymentRepo.findRequeryDue(now)
    loop 재조회 대상마다
        PS->>PG: getPaymentStatus(orderId)
        PG-->>PS: PaymentStatusResponse
        opt PG에 결제 기록 없음
            PS->>Repo: userRepo.findById(userId)
            PS->>PG: approvePayment(billingKey, 같은 orderId, amount)
            PG-->>PS: ApprovalResponse
        end
        alt 승인
            Note over PS: status Approved
            PS->>UN: notifyPaymentResult(userId, orderId, true, amount)
        else 거절 또는 재조회 3회 소진
            Note over PS: status Unpaid
            PS->>UN: notifyPaymentResult(userId, orderId, false, amount)
        else 여전히 불명확
            Note over PS: requeryCount + 1, nextRequeryAt = now + 60초
        end
        PS->>Repo: paymentRepo.save(payment)
    end
```

### SD-11 파손을 점검한다 (UC-11, Sub-function)

```mermaid
sequenceDiagram
    participant RTC as :ReturnController
    participant DIS as :DamageInspectionService
    participant Repo as «repositories»
    participant CM as 카메라 :ICamera
    participant DC as :IDamageClassifier
    participant CK as :IClock
    participant ID as :IIdGenerator
    participant AN as 관리자앱 :IAdminNotifier

    RTC->>DIS: inspect(bikeId, dockId)
    DIS->>Repo: dockRepo.findById(dockId)
    DIS->>Repo: bikeRepo.findById(bikeId)
    DIS->>CM: capture(dockId)
    CM-->>DIS: CaptureResult
    DIS->>CK: now()
    DIS->>ID: generate("INS")
    alt 촬영 성공
        DIS->>DC: classify(image)
        DC-->>DIS: DamageVerdict
        alt Damaged
            Note over DIS: Bike.maintenanceRequired = true, status Available
            DIS->>AN: notifyMaintenanceRequired(bikeId)
        else Normal
            Note over DIS: Bike status Available (정비 필요 표시는 유지)
        end
    else 촬영 실패 (2a)
        Note over DIS: 결과 Unavailable, Bike status Available
        DIS->>AN: notifyDeviceFault(cameraDeviceId, capture failed)
    end
    DIS->>Repo: inspectionRepo.save(inspection)
    DIS->>Repo: bikeRepo.save(bike)
```

### SD-12 잠금장치 이벤트 분배 (SO-06, UC-02·UC-03·UC-06 공통)

```mermaid
sequenceDiagram
    actor LKE as 잠금장치
    participant LEC as :LockEventController
    participant Repo as «repositories»
    participant RNC as :RentalController
    participant RTC as :ReturnController
    participant AC as :AdminController

    LKE->>LEC: onLockStateChanged(dockId, state)
    LEC->>Repo: pendingRepo.findByDock(dockId)
    alt 대기 명령 없음
        LEC-->>LKE: fail(NotFound) (무시)
    else 대기 명령 있음
        LEC->>Repo: pendingRepo.remove(commandId)
        alt RentUnlock
            LEC->>RNC: handleUnlockResult(command, state)
        else ReturnLock, RebalanceReturnLock, AbnormalLock
            LEC->>RTC: handleLockResult(command, state)
        else RemoteLock, RemoteUnlock
            LEC->>AC: handleRemoteResult(command, state)
        end
        LEC-->>LKE: ok
    end
```

`handleTimeout(command)`(SD-10에서 호출)은 `pendingRepo.remove(commandId)` 뒤 `state = Fault`로 위와 같은 분배를 한다.

---

## 5. State Dynamics Viewpoint

### 5.1 Bike.status

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Reserved: reserveBike 임시 확보
    Reserved --> Available: 결제 실패 / 예약 만료 / 다른 자전거 대여로 취소
    Available --> Rented: UNLOCKED (RentUnlock)
    Reserved --> Rented: UNLOCKED (본인 예약)
    Rented --> Inspecting: LOCKED (ReturnLock)
    Available --> Rebalancing: UNLOCKED (RemoteUnlock, Rebalance)
    Rebalancing --> Inspecting: LOCKED (RebalanceReturnLock)
    Inspecting --> Available: 판정 완료 (정상 / 파손 / 촬영 실패)
```

`maintenanceRequired`는 status와 별개의 표시다. 파손 판정 시 true가 되고 `completeMaintenance`로만 false가 된다. 대여 가능 조건은 `status == Available && !maintenanceRequired`이다(`Bike::isRentable`).

### 5.2 Reservation.status

```mermaid
stateDiagram-v2
    [*] --> Active: 수수료 승인
    Active --> Used: 본인 자전거 대여 시작
    Active --> Cancelled: 다른 자전거 대여 시작
    Active --> Expired: onTick, expiresAt 지남
```

### 5.3 Rental.status

```mermaid
stateDiagram-v2
    [*] --> Active: UNLOCKED
    Active --> Returned: LOCKED (ReturnLock)
```

### 5.4 Payment.status

```mermaid
stateDiagram-v2
    [*] --> Approved: 승인
    [*] --> Unpaid: 거절
    [*] --> Unknown: 결과 불명확
    Unknown --> Approved: 재조회·재요청 승인
    Unknown --> Unpaid: 거절 또는 재조회 3회 소진
    Unpaid --> Approved: payOutstanding 승인
```

### 5.5 Device.health

```mermaid
stateDiagram-v2
    [*] --> Ok
    Ok --> Fault: FAULT 응답 / 무응답 3회 / 잠금·해제 실패·타임아웃
    Fault --> Ok: getStatus OK (자동 복귀)
```

---

## 6. Logical Viewpoint (Class Diagram)

### 6.1 Class Diagram

4장의 모든 SD에 나온 객체·메시지를 반영한 하나의 Class Diagram이다. 연관 표기: `-->` 의존 주입된 참조(Association), `..|>` 실현(Realization), `..>` 사용 의존(Dependency).

```mermaid
classDiagram
    direction TB

    %% ---------------- boundary / app ----------------
    class Application {
        -InMemoryDataStore store
        -SimulationOutbox outbox
        -ManualClock clock
        +Application(config SystemConfig, feePolicy FeePolicy)
        +run(port int) void
    }
    class HttpApiServer {
        -mutex requestMutex
        +HttpApiServer(controllers, store, simulators, clock, outbox, seeder)
        +start(port int) void
        +stop() void
        -handleUserApi() void
        -handleAdminApi() void
        -handleDeviceApi() void
        -handleTimerApi() void
        -handleSimulationApi() void
    }

    %% ---------------- controller ----------------
    class ReservationController {
        +searchStations(lat double, lng double) Result~vector~StationSummary~~
        +reserveBike(userId string, stationId string) Result~ReservationInfo~
    }
    class RentalController {
        +rentBike(userId string, bikeId string) Result~RentalAccepted~
        +handleUnlockResult(command PendingLockCommand, state LockState) void
    }
    class ReturnController {
        +onTagRead(dockId string, bikeId string) Status
        +handleLockResult(command PendingLockCommand, state LockState) void
    }
    class LockEventController {
        +onLockStateChanged(dockId string, state LockState) Status
        +handleTimeout(command PendingLockCommand) void
        -dispatch(command PendingLockCommand, state LockState) void
    }
    class PaymentController {
        +payOutstanding(userId string) Result~PaymentSummary~
    }
    class AdminController {
        +getStationStatus(adminToken string, stationId optional~string~) Result~vector~StationStatus~~
        +remoteLock(adminToken string, dockId string) Status
        +remoteUnlock(adminToken string, dockId string, purpose UnlockPurpose) Status
        +getRebalanceRecommendations(adminToken string) Result~vector~RebalanceRecommendation~~
        +completeMaintenance(adminToken string, bikeId string) Status
        +handleRemoteResult(command PendingLockCommand, state LockState) void
        -authenticate(adminToken string) optional~Admin~
    }
    class MonitoringController {
        +collectDeviceStatus() Status
        +onTick() Status
    }

    %% ---------------- service ----------------
    class StationStatusService {
        +searchNearby(lat double, lng double) vector~StationSummary~
        +getStatus(stationId string) Result~StationStatus~
        +listAllStatus() vector~StationStatus~
        -distanceMeters(lat1, lng1, lat2, lng2) double
    }
    class PaymentService {
        +hasUnpaid(userId string) bool
        +chargeReservationFee(userId string, reservationId string) Result~Payment~
        +chargeUsageFee(userId string, rentalId string, amount Money) void
        +payOutstanding(userId string) Result~PaymentSummary~
        +processRequeries() void
    }
    class FeeCalculator {
        -FeePolicy policy
        +calculate(start Timestamp, end Timestamp, hadReservation bool) Money
    }
    class RebalanceAdvisor {
        -current vector~RebalanceRecommendation~
        +recalculate(stationId string) void
        +recalculateAll() void
        +recommendations() vector~RebalanceRecommendation~
    }
    class DamageInspectionService {
        +inspect(bikeId string, dockId string) void
    }
    class DeviceHealthService {
        +collectAll() void
        +reportFault(deviceId string, detail string) void
        +isDockOperational(dockId string) bool
        +faultDeviceIds(stationId string) vector~string~
    }

    %% ---------------- domain ----------------
    class User {
        +userId string
        +contact string
        +billingKey string
    }
    class Admin {
        +adminId string
        +token string
    }
    class Station {
        +stationId string
        +name string
        +latitude double
        +longitude double
        +minBikeCount int
        +kioskDeviceId string
    }
    class Dock {
        +dockId string
        +stationId string
        +bikeId optional~string~
        +readerDeviceId string
        +lockDeviceId string
        +cameraDeviceId string
        +hasBike() bool
    }
    class Bike {
        +bikeId string
        +status BikeStatus
        +maintenanceRequired bool
        +dockId optional~string~
        +isRentable() bool
    }
    class Reservation {
        +reservationId string
        +userId string
        +bikeId string
        +stationId string
        +reservedAt Timestamp
        +expiresAt Timestamp
        +status ReservationStatus
        +feeOrderId string
        +isExpired(now Timestamp) bool
    }
    class Rental {
        +rentalId string
        +userId string
        +bikeId string
        +startDockId string
        +returnDockId optional~string~
        +startTime Timestamp
        +returnTime optional~Timestamp~
        +fee Money
        +status RentalStatus
        +reservationId optional~string~
        +complete(dockId string, returnTime Timestamp, fee Money) void
    }
    class Payment {
        +orderId string
        +userId string
        +type PaymentType
        +amount Money
        +status PaymentStatus
        +approvalNo string
        +relatedId string
        +requeryCount int
        +nextRequeryAt Timestamp
    }
    class Device {
        +deviceId string
        +type DeviceType
        +stationId string
        +dockId optional~string~
        +health DeviceHealth
        +missedCount int
        +lastCollectedAt Timestamp
    }
    class DamageInspection {
        +inspectionId string
        +bikeId string
        +dockId string
        +imageId string
        +inspectedAt Timestamp
        +result InspectionResult
    }
    class Rebalancing {
        +rebalancingId string
        +bikeId string
        +adminId string
        +fromDockId string
        +toDockId optional~string~
        +releasedAt Timestamp
        +placedAt optional~Timestamp~
        +place(dockId string, at Timestamp) void
        +isActive() bool
    }
    class RebalanceRecommendation {
        +stationId string
        +reasons vector~RecommendationReason~
        +dockedBikeCount int
        +emptyDockCount int
        +totalDockCount int
        +calculatedAt Timestamp
    }
    class PendingLockCommand {
        +commandId string
        +type CommandType
        +dockId string
        +bikeId optional~string~
        +userId optional~string~
        +adminId optional~string~
        +purpose UnlockPurpose
        +issuedAt Timestamp
        +deadline Timestamp
    }
    class FeePolicy {
        +unitMinutes int = 10
        +feePerUnit Money = 250
        +reservationFee Money = 500
    }
    class SystemConfig {
        +reservationHoldSec int = 900
        +searchRadiusMeters double = 500
        +minBikeRatio double = 0.2
        +dockShortageRatio double = 0.1
        +lockTimeoutSec int = 10
        +paymentRequeryMax int = 3
        +paymentRequeryIntervalSec int = 60
        +missedThreshold int = 3
    }
    class Result~T~ {
        +ok(value T)$ Result~T~
        +fail(code ErrorCode, message string)$ Result~T~
        +isOk() bool
        +value() T
        +error() ErrorCode
        +message() string
    }
    class StationSummary {
        +stationId string
        +name string
        +distanceMeters double
        +availableBikeCount int
        +emptyDockCount int
        +feePolicy FeePolicy
    }
    class StationStatus {
        +stationId string
        +totalDockCount int
        +dockedBikeCount int
        +emptyDockCount int
        +faultDeviceIds vector~string~
    }
    class ReservationInfo {
        +reservationId string
        +bikeId string
        +stationId string
        +expiresAt Timestamp
    }
    class RentalAccepted {
        +bikeId string
        +dockId string
    }
    class PaymentSummary {
        +paidCount int
        +remainingAmount Money
    }

    %% ---------------- enums ----------------
    class ErrorCode {
        <<enumeration>>
        InvalidInput
        NotFound
        Unauthorized
        ActiveReservationExists
        ActiveRentalExists
        OutstandingPayment
        NoAvailableBike
        BikeNotRentable
        ReservedByOther
        DockUnavailable
        BikeNotDocked
        PaymentDeclined
        CommandPending
        NotAllowed
        InvalidState
    }
    class BikeStatus {
        <<enumeration>>
        Available
        Reserved
        Rented
        Rebalancing
        Inspecting
    }
    class ReservationStatus {
        <<enumeration>>
        Active
        Used
        Expired
        Cancelled
    }
    class RentalStatus {
        <<enumeration>>
        Active
        Returned
    }
    class PaymentType {
        <<enumeration>>
        ReservationFee
        UsageFee
    }
    class PaymentStatus {
        <<enumeration>>
        Approved
        Unpaid
        Unknown
    }
    class DeviceType {
        <<enumeration>>
        TagReader
        Lock
        Camera
        Kiosk
    }
    class DeviceHealth {
        <<enumeration>>
        Ok
        Fault
    }
    class LockState {
        <<enumeration>>
        Locked
        Unlocked
        Fault
    }
    class CommandType {
        <<enumeration>>
        RentUnlock
        ReturnLock
        RebalanceReturnLock
        AbnormalLock
        RemoteLock
        RemoteUnlock
    }
    class UnlockPurpose {
        <<enumeration>>
        None
        General
        Rebalance
    }
    class InspectionResult {
        <<enumeration>>
        Normal
        Damaged
        Unavailable
    }
    class RecommendationReason {
        <<enumeration>>
        BikeShortage
        DockShortage
    }

    %% ---------------- port ----------------
    class IPaymentGateway {
        <<interface>>
        +approvePayment(billingKey string, orderId string, amount Money) ApprovalResponse
        +getPaymentStatus(orderId string) PaymentStatusResponse
    }
    class ApprovalResponse {
        +result PgResult
        +approvalNo string
        +reason string
    }
    class PaymentStatusResponse {
        +found bool
        +result PgResult
        +approvalNo string
    }
    class PgResult {
        <<enumeration>>
        Approved
        Declined
        Error
    }
    class ILockDevice {
        <<interface>>
        +lock(dockId string) void
        +unlock(dockId string) void
    }
    class ICamera {
        <<interface>>
        +capture(dockId string) CaptureResult
    }
    class CaptureResult {
        +success bool
        +imageId string
        +image string
    }
    class IKiosk {
        <<interface>>
        +showReturnResult(stationId string, dockId string, bikeId string, fee Money) void
        +showMessage(stationId string, message string) void
    }
    class IDeviceStatusProbe {
        <<interface>>
        +getStatus(deviceId string) DeviceStatusResponse
    }
    class DeviceStatusResponse {
        +outcome ProbeOutcome
        +detail string
    }
    class ProbeOutcome {
        <<enumeration>>
        Ok
        Fault
        NoResponse
    }
    class IUserNotifier {
        <<interface>>
        +notifyRentalStarted(userId string, rentalId string, startTime Timestamp) void
        +notifyRentalFailed(userId string, bikeId string, reason string) void
        +notifyReturnConfirmed(userId string, rentalId string, fee Money) void
        +notifyReturnNotConfirmed(userId string, bikeId string, message string) void
        +notifyPaymentResult(userId string, orderId string, approved bool, amount Money) void
        +notifyReservationExpired(userId string, reservationId string) void
    }
    class IAdminNotifier {
        <<interface>>
        +notifyDeviceFault(deviceId string, detail string) void
        +notifyDeviceRecovered(deviceId string) void
        +notifyMaintenanceRequired(bikeId string) void
        +notifyAbnormalReturn(dockId string, bikeId string) void
        +notifyRemoteControlResult(dockId string, success bool, message string) void
    }
    class IClock {
        <<interface>>
        +now() Timestamp
    }
    class IIdGenerator {
        <<interface>>
        +generate(prefix string) string
    }
    class IDamageClassifier {
        <<interface>>
        +classify(image string) DamageVerdict
    }
    class DamageVerdict {
        <<enumeration>>
        Normal
        Damaged
    }

    %% ---------------- repository ----------------
    class IUserRepository {
        <<interface>>
        +findById(userId string) optional~User~
    }
    class IAdminRepository {
        <<interface>>
        +findByToken(token string) optional~Admin~
    }
    class IStationRepository {
        <<interface>>
        +findById(stationId string) optional~Station~
        +findAll() vector~Station~
    }
    class IDockRepository {
        <<interface>>
        +findById(dockId string) optional~Dock~
        +findByStation(stationId string) vector~Dock~
        +save(dock Dock) void
    }
    class IBikeRepository {
        <<interface>>
        +findById(bikeId string) optional~Bike~
        +save(bike Bike) void
    }
    class IReservationRepository {
        <<interface>>
        +findActiveByUser(userId string) optional~Reservation~
        +findActiveByBike(bikeId string) optional~Reservation~
        +findExpiredActive(now Timestamp) vector~Reservation~
        +save(reservation Reservation) void
    }
    class IRentalRepository {
        <<interface>>
        +findActiveByUser(userId string) optional~Rental~
        +findActiveByBike(bikeId string) optional~Rental~
        +save(rental Rental) void
    }
    class IPaymentRepository {
        <<interface>>
        +findByOrderId(orderId string) optional~Payment~
        +findUnpaidByUser(userId string) vector~Payment~
        +findRequeryDue(now Timestamp) vector~Payment~
        +save(payment Payment) void
    }
    class IDeviceRepository {
        <<interface>>
        +findById(deviceId string) optional~Device~
        +findAll() vector~Device~
        +save(device Device) void
    }
    class IInspectionRepository {
        <<interface>>
        +save(inspection DamageInspection) void
    }
    class IRebalancingRepository {
        <<interface>>
        +findActiveByBike(bikeId string) optional~Rebalancing~
        +save(rebalancing Rebalancing) void
    }
    class IPendingCommandRepository {
        <<interface>>
        +findByDock(dockId string) optional~PendingLockCommand~
        +findExpired(now Timestamp) vector~PendingLockCommand~
        +save(command PendingLockCommand) void
        +remove(commandId string) void
    }

    %% ---------------- infrastructure ----------------
    class InMemoryDataStore {
        +addStation(station Station) void
        +addUser(user User) void
        +addAdmin(admin Admin) void
        +clear() void
        +listStations() vector~Station~
        +listDocks() vector~Dock~
        +listBikes() vector~Bike~
        +listReservations() vector~Reservation~
        +listRentals() vector~Rental~
        +listPayments() vector~Payment~
        +listDevices() vector~Device~
        +listInspections() vector~DamageInspection~
    }
    class SimulationOutbox {
        +push(channel string, operation string, payloadJson string) void
        +drain() vector~OutboxMessage~
        +clear() void
    }
    class OutboxMessage {
        +seq long
        +channel string
        +operation string
        +payloadJson string
    }
    class SimulatedPaymentGateway {
        +setMode(mode PgMode) void
        +chargeCount(orderId string) int
        +reset() void
    }
    class PgMode {
        <<enumeration>>
        Approve
        Decline
        Error
        ApproveButLost
    }
    class SimulatedLockDevice
    class SimulatedCamera {
        +setNextResult(mode CaptureMode) void
    }
    class CaptureMode {
        <<enumeration>>
        Normal
        Damaged
        Fail
    }
    class SimulatedKiosk
    class SimulatedDeviceStatusProbe {
        +setOutcome(deviceId string, outcome ProbeOutcome) void
        +reset() void
    }
    class SimulatedUserNotifier
    class SimulatedAdminNotifier
    class ManualClock {
        +set(t Timestamp) void
        +advance(seconds long) void
    }
    class SequentialIdGenerator {
        +reset() void
    }
    class StubDamageClassifier
    class SampleDataSeeder {
        +seed(store InMemoryDataStore) void
    }

    %% ---------------- relationships ----------------
    Application --> HttpApiServer
    Application ..> SampleDataSeeder
    HttpApiServer --> ReservationController
    HttpApiServer --> RentalController
    HttpApiServer --> ReturnController
    HttpApiServer --> LockEventController
    HttpApiServer --> PaymentController
    HttpApiServer --> AdminController
    HttpApiServer --> MonitoringController
    HttpApiServer --> InMemoryDataStore
    HttpApiServer --> SimulationOutbox
    HttpApiServer --> SampleDataSeeder

    LockEventController --> RentalController
    LockEventController --> ReturnController
    LockEventController --> AdminController
    MonitoringController --> LockEventController
    MonitoringController --> DeviceHealthService
    MonitoringController --> PaymentService
    MonitoringController --> RebalanceAdvisor
    ReservationController --> StationStatusService
    ReservationController --> PaymentService
    ReservationController --> DeviceHealthService
    RentalController --> PaymentService
    RentalController --> DeviceHealthService
    RentalController --> RebalanceAdvisor
    ReturnController --> FeeCalculator
    ReturnController --> PaymentService
    ReturnController --> DamageInspectionService
    ReturnController --> DeviceHealthService
    ReturnController --> RebalanceAdvisor
    PaymentController --> PaymentService
    AdminController --> StationStatusService
    AdminController --> DeviceHealthService
    AdminController --> RebalanceAdvisor
    StationStatusService --> DeviceHealthService
    FeeCalculator --> FeePolicy

    RentalController --> ILockDevice
    ReturnController --> ILockDevice
    AdminController --> ILockDevice
    ReturnController --> IKiosk
    RentalController --> IUserNotifier
    ReturnController --> IUserNotifier
    MonitoringController --> IUserNotifier
    PaymentService --> IUserNotifier
    ReturnController --> IAdminNotifier
    AdminController --> IAdminNotifier
    DamageInspectionService --> IAdminNotifier
    DeviceHealthService --> IAdminNotifier
    PaymentService --> IPaymentGateway
    DamageInspectionService --> ICamera
    DamageInspectionService --> IDamageClassifier
    DeviceHealthService --> IDeviceStatusProbe

    InMemoryDataStore ..|> IUserRepository
    InMemoryDataStore ..|> IAdminRepository
    InMemoryDataStore ..|> IStationRepository
    InMemoryDataStore ..|> IDockRepository
    InMemoryDataStore ..|> IBikeRepository
    InMemoryDataStore ..|> IReservationRepository
    InMemoryDataStore ..|> IRentalRepository
    InMemoryDataStore ..|> IPaymentRepository
    InMemoryDataStore ..|> IDeviceRepository
    InMemoryDataStore ..|> IInspectionRepository
    InMemoryDataStore ..|> IRebalancingRepository
    InMemoryDataStore ..|> IPendingCommandRepository
    SimulatedPaymentGateway ..|> IPaymentGateway
    SimulatedLockDevice ..|> ILockDevice
    SimulatedCamera ..|> ICamera
    SimulatedKiosk ..|> IKiosk
    SimulatedDeviceStatusProbe ..|> IDeviceStatusProbe
    SimulatedUserNotifier ..|> IUserNotifier
    SimulatedAdminNotifier ..|> IAdminNotifier
    ManualClock ..|> IClock
    SequentialIdGenerator ..|> IIdGenerator
    StubDamageClassifier ..|> IDamageClassifier
    SimulatedPaymentGateway --> SimulationOutbox
    SimulatedLockDevice --> SimulationOutbox
    SimulatedCamera --> SimulationOutbox
    SimulatedKiosk --> SimulationOutbox
    SimulatedUserNotifier --> SimulationOutbox
    SimulatedAdminNotifier --> SimulationOutbox
    SimulationOutbox *-- OutboxMessage

    Station "1" o-- "1..*" Dock
    Dock "1" --> "0..1" Bike
    Dock "1" --> "3" Device
    Reservation --> Bike
    Rental --> Bike
    Payment ..> Rental : relatedId
    Reservation --> Payment
    Rebalancing --> Bike
    DamageInspection --> Bike
    PendingLockCommand --> Dock
```

Class Diagram에서 생략한 의존(가독성)
- 모든 Controller와 Domain Service는 필요한 `I*Repository`, `IClock`, `IIdGenerator`, `SystemConfig`를 생성자로 주입받는다. 어떤 클래스가 어떤 Repository를 쓰는지는 6.2 표와 4장 SD의 `xxxRepo.` 메시지로 정의한다.
- Controller와 Service는 반환 타입으로 DTO(`StationSummary` 등)와 `Result<T>`를 사용한다(`..>` 생략).

### 6.2 클래스 책임과 주입 의존

| 클래스 | 책임 | 주입받는 Repository / Port |
|---|---|---|
| ReservationController | SO-01, SO-02. 예약 가능 여부 판단, 자전거 지정과 임시 확보 | user, reservation, rental, dock, bike / IIdGenerator, IClock |
| RentalController | SO-03. 대여 승인, 해제 명령, 해제 결과 처리 | user, bike, dock, reservation, rental, pending / ILockDevice, IUserNotifier, IIdGenerator, IClock |
| ReturnController | SO-05. 반납·재배치·이상 거치 판별, 잠금 명령, 잠금 결과 처리 | station, dock, bike, rental, rebalancing, pending / ILockDevice, IKiosk, IUserNotifier, IAdminNotifier, IIdGenerator, IClock |
| LockEventController | SO-06. 대기 명령을 찾아 유형별로 분배, 타임아웃 분배 | pending |
| PaymentController | SO-04 | 없음(PaymentService 사용) |
| AdminController | SO-07~SO-11. 관리자 인증, 원격 제어 허용 범위(D-13) 판단, 원격 제어 결과 처리 | admin, dock, bike, rebalancing, pending / ILockDevice, IAdminNotifier, IIdGenerator, IClock |
| MonitoringController | SO-12, SO-13. 장비 수집 위임, 예약 만료, 타임아웃과 결제 재조회 위임 | reservation, bike, pending / IUserNotifier, IClock |
| StationStatusService | 대여소 검색(거리, 수량), 관리자용 현황 집계 | station, dock, bike / FeePolicy, SystemConfig |
| PaymentService | 결제 승인, 재조회, 재요청, 미결제 관리(orderId 멱등) | user, payment / IPaymentGateway, IUserNotifier, IIdGenerator, IClock |
| FeeCalculator | `max(0, ceil(분/unitMinutes) × feePerUnit − 예약수수료)` (최소 1단위) | FeePolicy |
| RebalanceAdvisor | 대여소별 거치 수 < minBikeCount → BikeShortage, 빈 거치대 비율 < 10% → DockShortage | station, dock / IClock, SystemConfig |
| DamageInspectionService | 촬영, 판정, 점검 기록, 자전거 상태 갱신 | dock, bike, inspection / ICamera, IDamageClassifier, IAdminNotifier, IIdGenerator, IClock |
| DeviceHealthService | 상태 수집, 고장 판정·복구, 거치대 운영 가능 여부(리더기·잠금장치·카메라 모두 Ok) | device, dock / IDeviceStatusProbe, IAdminNotifier, IClock, SystemConfig |
| HttpApiServer | REST 요청을 Controller로 넘기고(7.1), 시뮬레이션 제어(7.2)를 처리한다. mutex로 직렬화 | 모든 Controller, InMemoryDataStore, Simulated*, ManualClock, SimulationOutbox, SampleDataSeeder |
| Application | Composition Root. 객체를 만들고 연결한 뒤 서버를 실행 | 전부 |
| SampleDataSeeder | 시뮬레이션 초기 데이터(대여소 3곳, 거치대 15개, 자전거, 이용자 3명, 관리자 1명, 장비) 생성 | InMemoryDataStore |

---

## 7. Interface Viewpoint

### 7.1 System Operation ↔ REST ↔ Controller

모든 요청과 응답은 JSON이다. 응답 형식은 `{ "ok": bool, "error": ErrorCode, "message": string, "data": ... }`이다.

| SO | REST | Controller 오퍼레이션 |
|---|---|---|
| SO-01 | `POST /api/user/stations/search` {lat, lng} | `ReservationController::searchStations` |
| SO-02 | `POST /api/user/reservations` {userId, stationId} | `ReservationController::reserveBike` |
| SO-03 | `POST /api/user/rentals` {userId, bikeId} | `RentalController::rentBike` |
| SO-04 | `POST /api/user/payments/outstanding` {userId} | `PaymentController::payOutstanding` |
| SO-05 | `POST /api/device/tag-read` {dockId, bikeId} | `ReturnController::onTagRead` |
| SO-06 | `POST /api/device/lock-state` {dockId, state} | `LockEventController::onLockStateChanged` |
| SO-07 | `POST /api/admin/station-status` {adminToken, stationId?} | `AdminController::getStationStatus` |
| SO-08 | `POST /api/admin/remote-lock` {adminToken, dockId} | `AdminController::remoteLock` |
| SO-09 | `POST /api/admin/remote-unlock` {adminToken, dockId, purpose} | `AdminController::remoteUnlock` |
| SO-10 | `POST /api/admin/recommendations` {adminToken} | `AdminController::getRebalanceRecommendations` |
| SO-11 | `POST /api/admin/maintenance-complete` {adminToken, bikeId} | `AdminController::completeMaintenance` |
| SO-12 | `POST /api/timer/collect-device-status` | `MonitoringController::collectDeviceStatus` |
| SO-13 | `POST /api/timer/tick` | `MonitoringController::onTick` |

### 7.2 시뮬레이션 제어 API (System Test 전용)

| REST | 처리 |
|---|---|
| `GET /` | `simulator/web` 정적 파일 제공 |
| `GET /sim/outbox` | `SimulationOutbox::drain()`. 시스템이 외부로 보낸 명령·알림 목록 |
| `GET /sim/state` | `InMemoryDataStore::list*()`, `RebalanceAdvisor`, `ManualClock`의 현재 상태 |
| `POST /sim/clock` {set? \| advanceSec?} | `ManualClock::set` / `advance` |
| `POST /sim/payment-mode` {mode} | `SimulatedPaymentGateway::setMode` |
| `POST /sim/camera-next` {mode} | `SimulatedCamera::setNextResult` |
| `POST /sim/device-status` {deviceId, outcome} | `SimulatedDeviceStatusProbe::setOutcome` |
| `POST /sim/reset` | 저장소·Outbox·시뮬레이터 초기화, `SampleDataSeeder::seed`, `RebalanceAdvisor::recalculateAll` |

### 7.3 SRS 외부 인터페이스 ↔ Port

| SRS IF | Port 오퍼레이션 | 시뮬레이터 구현 |
|---|---|---|
| IF-P1 `approvePayment` | `IPaymentGateway::approvePayment` | SimulatedPaymentGateway: orderId별 장부로 멱등 승인. 모드 Approve / Decline / Error / ApproveButLost(승인 후 응답 유실) |
| IF-P2 `getPaymentStatus` | `IPaymentGateway::getPaymentStatus` | 장부 조회 |
| IF-L1, IF-L2 `lock`, `unlock` | `ILockDevice::lock`, `unlock` | Outbox(channel `lock`) |
| IF-L3 `onLockStateChanged` | SO-06 | 브라우저가 Outbox를 보고 수동 또는 자동으로 호출 |
| IF-R1 `onTagRead` | SO-05 | 브라우저에서 호출 |
| IF-C1 `capture` | `ICamera::capture` | 다음 결과 모드(Normal / Damaged / Fail). image 문자열에 "DAMAGED" 포함 여부로 판정 |
| IF-K1, IF-K2 | `IKiosk::showReturnResult`, `showMessage` | Outbox(channel `kiosk`) |
| IF-D1 `getStatus` | `IDeviceStatusProbe::getStatus` | 장비별 설정 결과(Ok / Fault / NoResponse) |
| IF-U5 `notify` | `IUserNotifier::*` | Outbox(channel `userApp`) |
| IF-A6 `notify` | `IAdminNotifier::*` | Outbox(channel `adminApp`) |
| IF-T1, IF-T2 | SO-12, SO-13 | 브라우저 타이머 또는 수동 버튼 |

---

## 8. 추적성과 일관성

### 8.1 Use-Case → SSD → SD → Class

| UC | SSD의 System Operation | SD | 주요 클래스 |
|---|---|---|---|
| UC-01 | searchStations, reserveBike | SD-01 | ReservationController, StationStatusService, PaymentService |
| UC-02 | rentBike, onLockStateChanged | SD-02, SD-02b, SD-12 | RentalController, LockEventController |
| UC-03 | onTagRead, onLockStateChanged | SD-03, SD-03b, SD-03c, SD-12 | ReturnController, FeeCalculator, PaymentService |
| UC-04 | payOutstanding | SD-04 | PaymentController, PaymentService |
| UC-05 | getStationStatus | SD-05 | AdminController, StationStatusService |
| UC-06 | remoteLock, remoteUnlock, onLockStateChanged | SD-06, SD-06b, SD-12 | AdminController, LockEventController |
| UC-07 | getRebalanceRecommendations | SD-07 | AdminController, RebalanceAdvisor |
| UC-08 | completeMaintenance | SD-08 | AdminController |
| UC-09 | collectDeviceStatus | SD-09 | MonitoringController, DeviceHealthService |
| UC-10 | onTick | SD-10, SD-10b | MonitoringController, PaymentService, LockEventController |
| UC-11 | (UC-03에서 포함) | SD-11 | DamageInspectionService |

### 8.2 SSD ↔ SD I/O 일치 점검

| 점검 | 결과 |
|---|---|
| SSD의 System Operation 13개가 SD의 시작 메시지로 모두 나타남 | 일치(SO-01~SO-13) |
| SSD의 외부 API 호출이 SD에서 같은 이름의 Port 오퍼레이션으로 나타남 | 일치: approvePayment, getPaymentStatus, lock, unlock, capture, showReturnResult, showMessage, getStatus |
| SSD의 알림 출력이 SD의 Notifier 오퍼레이션으로 나타남 | 일치: 반납 확정·결제 결과·반납 미확정·예약 만료 → IUserNotifier / 장비 고장·복구·정비 필요·이상 반납 → IAdminNotifier |
| SSD에서 잠금 이벤트 뒤에 오던 응답(대여 시작, 원격 제어 결과) | 비동기 설계(DD-03)에 따라 `notifyRentalStarted`·`notifyRentalFailed`, `notifyRemoteControlResult`로 전달 |
| 요청 거부(SSD의 거부 응답) | `Result::fail(ErrorCode)`로 즉시 반환 |

### 8.3 Domain Model ↔ Design Class 일치 점검

| Domain Model 개념 | Design Class | 비고 |
|---|---|---|
| User, Admin, Station, Dock, Bike, Reservation, Rental, Payment, FeePolicy, Device, DamageInspection, Rebalancing, RebalanceRecommendation | 같은 이름의 Entity 클래스 | 속성 이름과 의미 유지. `User.rentalRestricted`는 `PaymentService::hasUnpaid`로 파생 |
| Notification | `IUserNotifier`, `IAdminNotifier`의 오퍼레이션 | 알림은 저장하지 않고 Port로 내보냄 |
| (설계에서 추가) PendingLockCommand, SystemConfig, Result, DTO | 비동기 명령 추적, 설정값(NFR-07), 결과 반환용 | Domain Model 개념이 아닌 설계 클래스 |
| External: 이용자앱, 관리자앱, 인식 리더기, Timer | `HttpApiServer` 엔드포인트 → Controller | 입력 Actor |
| External: 잠금장치 | `ILockDevice`(명령) + SO-06(이벤트) | 양방향 |
| External: 카메라, 키오스크, 결제 대행 | `ICamera`, `IKiosk`, `IPaymentGateway` | 출력 대상 |
| External: 장비 상태 | `IDeviceStatusProbe` | 리더기·잠금장치·카메라·키오스크 공통 getStatus |

### 8.4 QAS → 설계 전술

| QAS | 전술 | 설계 요소 |
|---|---|---|
| QAS-01, 02 (응답 시간) | 비동기 명령, 결제 전 통지 | PendingLockCommand, ReturnController 순서(통지 → 결제) |
| QAS-03 (파손 점검 시간) | 반납 처리 안에서 바로 점검 | DamageInspectionService |
| QAS-04 (확장성) | 저장소·장비 연동 추상화 | I*Repository, IDeviceStatusProbe |
| QAS-05 (가용성) | 상태를 Repository에 두어 무상태 Controller | InMemoryDataStore 교체 가능 |
| QAS-06 (고장 탐지) | 주기 수집, 무응답 카운트, 즉시 고장 보고 | DeviceHealthService, `reportFault` |
| QAS-07 (결제 정확성) | 멱등키, 재조회, 같은 orderId 재요청 | PaymentService, Payment.requeryCount |
| QAS-08 (기밀성) | 카드번호 미보관, 빌링키만 보관 | User.billingKey (전송 구간 TLS는 배포 시 적용) |
| QAS-09 (인증) | 모든 관리자 SO에서 토큰 확인 | AdminController::authenticate |
| QAS-10 (AI 정확도) | 판정 모듈 교체 가능 | IDamageClassifier |
| QAS-11 (변경 용이성) | Port 인터페이스 뒤에 장비 구현 숨김 | ILockDevice 등 Port + Simulated* 구현 |
