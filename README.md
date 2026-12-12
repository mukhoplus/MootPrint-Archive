# MootPrint 🐾

> **스마트폰 백그라운드 위치 기록, 동기화 및 경로 시각화 통합 플랫폼**

MootPrint는 사용자의 이동 경로와 상태(배터리, 충전 여부, 네트워크 등)를 백그라운드에서 정교하게 수집하여 서버에 보관하고, 관리자 웹 화면과 모바일 앱에서 시간순 경로로 시각화하는 통합 위치 추적 서비스입니다.

본 저장소(MootPrint-Archive)는 **Android 모바일 앱 `MootPrint`**, **백엔드 API 서버 `MootPrint-Server`**, **관리자 웹 대시보드 `MootPrint-Admin`**로 구성된 전체 시스템의 최신 아키텍처, 핵심 기능, 컴포넌트 구조 및 변경 이력을 통합 관리합니다.

---

## 🏛️ 전체 시스템 아키텍처

```mermaid
flowchart TD
    subgraph Client ["Android 모바일 클라이언트 (MootPrint v2.6.5)"]
        Sensors["GPS / Network / Activity Recognition"] --> Tracker["HybridLocationManager\n(15분 정시 무조건 + 5분 조건부)"]
        Tracker --> RoomDB["Room Database v5\n(ownerKey 격리, serverId 유니크, timezoneOffset, source)"]
        RoomDB --> SyncEngine["LocationRepository & LocationHistorySyncWorker\n(업로드 + 커서 기반 이력 Pull)"]
        FcmWorker["MootPrintFirebaseMessagingService & OnDemandLocationWorker\n(FCM 수신 · 한시적 포그라운드 단발 측위 · 토큰 동기화)"] --> RoomDB
        DiagLog["LocationDiagnosticLogger & UploadWorker\n(일일 00시 로그 업로드 + 7일 보충 전송)"]
        UI_App["MapActivity / StatsActivity\n(Naver Map / Google Maps)"]
    end

    subgraph Server ["백엔드 서버 (MootPrint-Server v1.3.2-SNAPSHOT)"]
        ApiLogFilter["ApiCallLoggingFilter\n(전체 요청/응답·요청자 캡처)"] --> IpBlockFilter["IpBlockFilter\n(DB 규칙 캐시 기반 스캐너·민감경로·반복 404 IP 차단)"]
        IpBlockFilter --> AuthFilter["Security / JWT / AdminApiKeyAuthFilter"]
        AuthFilter --> Controller["Location / Stats / DiagnosticLog / ApiLog / BlockedIp / BlockRule / OnDemand V2 Controllers"]
        Controller --> Service["LocationService\n(중복 방지, Instant 정렬, 커서 동기화)"]
        Controller --> OnDemandSvc["OnDemandLocationService & FirebaseFcmPushSender\n(FCM High-Priority 발송 · 단발 위치 응답 수집)"]
        Controller --> StatsSvc["RegionStatsService & RegionStatsBatchService\n(Jackson Streaming 인덱스 + 비동기 배치)"]
        Controller --> LogSvc["DiagnosticLogService\n(logs/local/{사용자이름}_{userId}/ 원자적 저장)"]
        ApiLogFilter --> ApiLogSvc["ApiCallLogService\n(logs/api/yyyy-MM-dd.jsonl 저장·마스킹)"]
        Controller --> ApiLogSvc
        Service --> MySQL[("MySQL DB\n(location, region_visit_stats, blocked_ips, block_rules, user_push_tokens, on_demand_location_*)")]
        OnDemandSvc --> MySQL
        StatsSvc --> MySQL
        IpBlockFilter --> MySQL
        TimeHelper["LocationTimeHelper\n(기기 로컬 시각 + timezone_offset)"] -.-> Service
    end

    subgraph Admin ["관리자 웹 앱 (MootPrint-Admin v1.4.10)"]
        WebPage["Next.js App Router (React 19)"]
        Proxy["Next.js API Routes (서버 프록시)"]
        SortEngine["locationService & regionStatsService & diagnosticLogService & apiCallLogService & blockedIpService & blockRuleService & onDemandLocationService"]
        MapDisplay["NaverMap / RegionStatsMap (TopoJSON)"]
        CardDisplay["LocationCard / Stats Sidebar / API·Local·Blocked IP·On-Demand Tabs"]

        WebPage --> Proxy
        Proxy --> Controller
        Proxy --> SortEngine
        SortEngine --> MapDisplay
        SortEngine --> CardDisplay
    end

    SyncEngine -- "REST API (위치 저장 · 커서 동기화)" --> ApiLogFilter
    FcmWorker -- "REST API (푸시 토큰 등록 · 온디맨드 위치 응답)" --> ApiLogFilter
    DiagLog -- "Multipart 업로드 (진단 로그)" --> ApiLogFilter
    OnDemandSvc -. "FCM High-Priority Data Message" .-> FcmWorker
```

---

## 📱 1. Android 모바일 앱 (`MootPrint`)

사용자의 일상 이동 경로를 배터리 소모를 최소화하면서 누락 없이 정밀 수집하는 모바일 클라이언트입니다.

- **버전**: `2.6.5` (`versionCode 29`)
- **타깃 SDK**: Android SDK 36 (Min SDK 26)

### 1.1 핵심 기능 및 추적 메커니즘

- **하이브리드 위치 추적 시스템**:
  - **15분 단위 정시 필수 기록 (00, 15, 30, 45분)**: 알람 슬롯(`scheduled_at`) 기준으로 Doze 지연이 발생해도 정시 기록으로 자동 승격. 완전 정지 상태(`!isMoving && !hasMoved`)에서는 신뢰 가능한 OS 캐시(`CACHE_STATIC`)를 우선 기록하여 GNSS 기동을 생략하되, 유의미한 이동(`> 50m`) 또는 네트워크·Wi-Fi BSSID 전환 직후 스탈/캐시 폴백으로 저장된 경우에는 기준점 확정을 보류(`UNVERIFIED_BASELINE`)하고 다음 정지 15분 슬롯에서 최대 2회까지 신선한 좌표를 보정 측위하여 도착 전 좌표 고착을 방지. 이동 중이거나 GPS 수신 실패 시에는 OS 최근 위치 캐시(`lastLocation` $\rightarrow$ `getLastKnownLocation`) 폴백까지 수행해 기록 정합성 보장.
  - **5분 단위 조건부 기록 (05, 10, 20, 25분 등)**: `Activity Recognition API`와 OS 패시브 위치를 조합하여 실제 이동 중(지하철 등 포함)일 때만 수집. `Still_ENTER` 누락 고착을 막기 위해 활동별 TTL(`IN_VEHICLE` 20분, `ON_BICYCLE` 15분, `WALKING`/`RUNNING` 10분) 및 신뢰 실측 연속 2회 정지 자동 해제를 적용하며, 도보 중 동일 비종량제 Wi-Fi BSSID 유지 및 오차 보정 유효 거리(`EffectiveDist`)로 실내 드리프트와 중복 저장을 방지.
  - 실제 이동 중(`moving=true`) 1차 측위가 실패하거나 미갱신·저정밀 캐시 수신 시 백그라운드 상태라면 재측위 수행 동안만 한시적으로 `FOREGROUND_SERVICE_TYPE_LOCATION` 포그라운드 승격(`setForeground`)을 적용해 OS 위치 스로틀링을 우회한 뒤 2차 GNSS(15s) $\rightarrow$ 3차 BALANCED(7s) $\rightarrow$ 4차 능동 FLP+`LocationManager` 병렬 폴백(10초)을 순차 시도하며, 정지 직후(`moving=false, hasMoved=true`) 슬롯에서는 재측위 루프를 생략.
- **백그라운드 생명주기 및 절전 최적화 대응**:
  - `Exact Alarm` $\rightarrow$ `WorkManager` 백업 체인 전환 지원.
  - 신규 설치·재로그인 직후 즉시 1회 초기 기록(`START_TRACKING`) 및 권한/GPS 미준비(`ENV_NOT_READY`) 상태에서도 알람 체인을 유지하다 환경 준비 즉시 기록(`ENV_READY`) 복구 지원.
  - `TrackingWatchdogWorker`: 15분 주기로 알람 체인 생존 상태를 감시하고 끊김 발생 시 자동 복구.
  - `BootReceiver`: 로그인 사용자에 한해 부팅 완료(`BOOT_COMPLETED`), Exact Alarm 권한 변경, 앱 업데이트(`MY_PACKAGE_REPLACED`) 시 추적 체인 자동 승계 및 복구.
  - **배터리 최적화 해제 권한 플로우 (`MainActivity`)**: 전경 위치·백그라운드 위치·신체 활동 권한 이후 단계로 배터리 최적화 해제 여부를 점검해 안내 다이얼로그 및 시스템 `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 팝업을 호출하고, 거부 시 앱 설정 폴백(`SettingsReturnTarget.BATTERY_OPTIMIZATION`) 및 대화형 v2 재인증 순서를 조율.
- **해외 타임존 이동 및 오프라인 일괄 전송 정렬 보호**:
  - `TimezoneOffsetUtils` / `OfflineTimezoneResolver` / `TimezoneGrid`: 측정 시점의 타임존 오프셋(`timezoneOffset`)을 캡처하여 보관하며, 비행기 모드 등 오프라인 상태에서는 내장 경량 타임존 격자(`tz_grid.bin`) 및 공해상 경도(`round(lon / 15)`) 기반으로 측정 좌표의 타임존 오프셋을 자동 매핑.
  - 오프라인 상태(비행기 모드 등)에서 수집된 기록이 해외 착륙 후 일괄 전송될 때 동기화 시점의 기기 타임존으로 시간이 왜곡되는 문제를 방지하고, 측정 당시 오프셋 기준 단말기 로컬 시각(`toRecordLocalDateTime`)으로 직렬화 전송.
- **FCM 기반 온디맨드 현재 위치 응답 (`MootPrintFirebaseMessagingService`, `OnDemandLocationWorker`, `PushTokenSyncWorker`, `PushTokenStore`)**:
  - **v2 세션 자동 유지 (`AuthSessionManager`, `AuthSessionCoordinator`, `AuthReconnectNotifier`)**: 토큰 갱신 요청~저장을 `NonCancellable` 구간으로 처리해 워커가 중단돼도 회전된 토큰을 잃지 않으며, 세션이 끊기면 저장된 로그인 이메일로 계정을 지정한 `silentSignIn()`(`setAccountName`)으로 이전 계정에 자동 재로그인. 사용자 조작이 필요한 실패(`SIGN_IN_REQUIRED` 등)는 알림 1회로 안내.
  - v2 로그인·세션 복구·앱 시작·`onNewToken` 시 최신 FCM 토큰을 백그라운드 `WorkManager`(`NetworkType.CONNECTED`)로 서버에 무중복 등록하고, 로그아웃 시 즉시 비활성화.
  - 서버의 High-Priority Data-only FCM 위치 요청 수신 시 만료 시각과 현재 로그인 `publicId` 일치 여부를 검증한 뒤 `requestId` 기준 고유 `Expedited` 워커를 실행.
  - 기존 5분/15분 정기 추적 상태(`DuplicatePreventionHelper`, `ActivityTransitionReceiver`)에 영향을 주지 않고 한시적 포그라운드 승격(`FOREGROUND_SERVICE_TYPE_LOCATION`) 기반 3단계(`GPS` $\rightarrow$ `BALANCED 네트워크` $\rightarrow$ `OS 캐시`) 단발 측위를 수행하여 응답 콜백을 전송하고, 서버가 반환한 `savedLocationId`와 함께 로컬 Room 타임라인에 `isSynced = true`, `source = ON_DEMAND`로 저장(`IGNORE` 방식으로 기존 기록 비덮어쓰기). 온디맨드 기록은 타임라인에는 표시되지만 `LocationDao.getLastLocation`에서 제외되어 15분 정기·5분 이동 기록, `TrackingWatchdogWorker`, 재로그인 기준점 복원의 기준점으로 사용되지 않음.
  - 서버 응답 전송 실패(5xx/429/네트워크) 시 만료 시각 여유가 있을 때만 워커 내 1회 지연 재전송(1.5초)을 수행하고, `CancellationException`은 재전파하여 워커 취소를 정상 처리.
- **로컬 저장소 및 마이그레이션**:
  - `LocationDatabase`: Room DB v1 $\rightarrow$ v2 $\rightarrow$ v3 $\rightarrow$ v4 $\rightarrow$ v5 비파괴 마이그레이션(`MIGRATION_1_2`, `MIGRATION_2_3`, `MIGRATION_3_4`, `MIGRATION_4_5`) 적용. v5에서 기록 출처 `source` 컬럼(`NULL` = 정기 기록, `ON_DEMAND` = 서버 요청 기록)을 추가. `ownerKey`(정규화된 이메일 우선으로 v1/레거시 $\leftrightarrow$ v2 간 연속성 보장) 기반 계정별 데이터 격리와 `serverId` + `UNIQUE(ownerKey, serverId)` 인덱스를 추가하고, `LegacyLocationOwnerPolicy`로 기존 미귀속 기록을 업그레이드 후 첫 로그인 계정에 1회 안전 귀속.
  - **서버 이력 자동 동기화 (`LocationHistorySyncWorker`, `LocationHistorySyncStore`, `LocationHistoryMerger`)**: 로그인·v2 세션 확보·앱 재시작 시 백그라운드 `WorkManager`(`NetworkType.CONNECTED`, 명시적 로그인 시 `REPLACE`)가 커서 기반으로 1,000건씩 이력을 오름차순 Pull하며, `401` 토큰 갱신 재시도, 중지/취소 시 조기 완료 오판 방지 및 자동 재시도, 동기화 중 로그아웃/계정 전환 가드, `±1초` 및 좌표 오차 허용 범위 내 기존 로컬 레코드 무중복 연결, 동기화 진행 UI(`LocationHistorySyncEvents`) 갱신을 수행.
  - **경쟁 조건 없는 로그아웃 정리 (`AuthRepository`, `LocationScheduler`, `AuthSessionWorker`, `DuplicatePreventionHelper`, `ActivityTransitionReceiver`)**: 로그아웃 시 서버 토큰 폐기 요청 전에 로컬 프로필·세션·실행/대기 중인 모든 위치·인증·로그·동기화 워커 및 중복 방지·활동 상태를 즉시 정리.
  - `DuplicatePreventionHelper`: SharedPreferences 기반 메모리 캐싱으로 중복 검사 시 DB 부하 제거.
- **사용자 인터페이스 (UI)**:
  - `MapActivity`: Naver Map(기본) 및 Google Maps 듀얼 렌더러 지원, 날짜별 궤적 조회, 시간 및 UTC 타임존 라벨 표기, 서버 이력 동기화 중 상단 `LinearProgressIndicator` 및 미도착 날짜 `"동기화 중…"` 상태 표시.
  - `StatsActivity`: 국내 행정구역(기초 시·군·구 / 광역 시·도) 방문 통계 지도, 정복률 및 최근 업데이트 시각 요약, `NAVER | OpenStreetMap` 상단 범례 배치, `상세 목록` 버튼 기반 PC형 상세 카드·검색·상태 필터(`전체`/`방문`/`경유`/`미방문`)·정렬 순번(`#{num}`) 목록 및 상세 BottomSheet 제공.
  - `MainActivity`: 서버 이력 동기화 중 사용자 카드 내 실시간 누적 건수 및 1회성 시작/완료 토스트 표시, Google Drive 내 `mootprint-<버전>-release.apk`만 비교하여 최신 버전 여부를 확인.
- **진단 및 안정성 도구**:
  - `LocationDiagnosticLogger`: 별도 권한 없이 `Downloads/MootPrint`에 7일 보존 주기로 판정 및 수집 사유를 기록 (개인정보 보호를 위해 위·경도 좌표는 제외).
  - `DiagnosticLogUploadWorker` / `DiagnosticLogUploadScheduler` / `DiagnosticLogUploadStore`: 매일 `00:01~00:05` `WorkManager`(`NetworkType.CONNECTED`) 체인으로 전일 및 최근 7일 미전송 로그 파일을 서버 진단 로그 업로드 API로 자동 업로드하고, `401` 시 JWT 갱신 재시도 및 지수 백오프 재시도를 수행.

---

## 🔧 2. 백엔드 API 서버 (`MootPrint-Server`)

모바일 클라이언트로부터 실시간 및 배치 위치 데이터를 수신하고 무결성을 검증하여 영구 보관하며, 관리자 및 클라이언트의 조회를 담당합니다.

- **버전**: `1.3.3-SNAPSHOT`
- **기술 스택**: Spring Boot 3.5.3, Kotlin, Spring Data JPA, MySQL 8.0+, Spring Security, Firebase Admin SDK

### 2.1 핵심 기능 및 아키텍처

- **위치 데이터 수신 및 이력 동기화 API**:
  - 단건 저장: `LocationSaveRequest`
  - 일괄(Batch) 저장: `LocationBatchRequest`
  - **커서 기반 이력 동기화 (`LocationV2Controller`, `LocationService`, `LocationRepository`, `LocationSyncDtos`)**: 커서 기반 동기화 API를 통해 `ROLE_USER` JWT 소유자의 위치 기록을 ID 오름차순 키셋 페이지네이션(최대 1,000건)으로 반환하며, `recordedAtEpochMs`·`nextAfterId`·`hasMore`를 함께 제공. 각 항목(`LocationSyncItem`) 및 날짜별 조회(`LocationInfo`) 응답에 기록 출처 `source`(`NULL` = 정기 기록, `ON_DEMAND` = 온디맨드 기록)를 포함.
- **중복 방지 메커니즘**:
  - 일괄 전송 패킷 내부의 중복(`distinctBy { Triple(recordedAt, latitude, longitude) }`) 제거.
  - DB 레벨 중복 체크: `existsByUserAndRecordedAtAndLatitudeAndLongitude`를 통해 멱등성 보장.
- **하위 호환성 및 기존 데이터(20만 건) 보존 정책**:
  - 신규 컬럼 `timezone_offset VARCHAR(10) NULL DEFAULT '+09:00'` 적용.
  - 기존 20만 건의 KST 데이터는 일괄 변경하지 않고 `NULL` 또는 누락 시 `+09:00`(KST)으로 자동 폴백 처리.
- **타임존 정렬 역전 방지 (절대시간 정렬)**:
  - `LocationTimeHelper`: 단말기 로컬 기록 시각(`recorded_at`)과 오프셋(`timezone_offset`)을 결합해 UTC 기준의 절대 시각(`Instant`)으로 환산.
  - `LocationService.getLocationsByDate`: 요청된 날짜 범위의 데이터를 조회한 뒤, 절대 시각 오름차순(동일 시각일 경우 `id` 오름차순)으로 정렬하여 반환함으로써 해외 이동 시 시간 역전 현상을 원천 방지.
- **보안 및 인증**:
  - `CustomAuthFilter`, `ApiV2SecurityConfig`, `AdminApiKeyAuthFilter`를 통한 v2 JWT 및 관리자 API Key 인증 지원.
  - 리프레시 토큰 회전(`AuthV2Service`): 갱신 시 행 잠금(`PESSIMISTIC_WRITE`)으로 직렬화하고, 회전 직후 유예 시간(`mootprint.jwt.refresh-token-reuse-grace`, 기본 `PT5M`) 안의 구 토큰 재사용은 후계 토큰이 아직 쓰이지 않았을 때만 재발급 (응답 유실 복구).
- **국내 행정구역 방문 통계 및 배치 처리**:
  - `RegionSpatialIndex`: `sigungu-backend.geo.json` 로딩 시 Jackson Streaming API(`JsonParser`)로 Feature 단위 파싱을 수행하여 제한된 JVM 힙 메모리(240MiB)에서도 `OutOfMemoryError` 없이 공간 인덱스를 구축.
  - `RegionSessionAnalyzer` / `RegionStatsService`: 위치 로그의 시·군·구 및 시·도 단위 방문(`VISITED`)·경유(`PASSED`)·미방문(`NONE`) 판정 및 체류일·누적 체류 시간 집계.
  - `RegionStatsBatchService` / `RegionStatsScheduler`: 매일 새벽 3시 자동 증분 집계 및 관리자 수동 집계(`INCREMENTAL`, `FULL_REAGGREGATE`, `FULL_REMAP`) 지원. 수동 집계는 비동기 실행(`202 Accepted`) 후 작업 상태를 조회.
- **로컬 진단 로그 저장 및 어드민 다운로드 (`DiagnosticLogService`, `DiagnosticLogV2Controller`, `AdminDiagnosticLogV2Controller`)**:
  - **진단 로그 업로드 API**: Bearer JWT로 인증된 사용자의 로컬 진단 로그 파일을 `logs/local/{정제된이름}_{userId}/mootprint_log_yyyy-MM-dd.txt` 경로에 임시 파일 경유 원자적(`ATOMIC_MOVE` / `REPLACE_EXISTING`)으로 저장. (최대 5MB, 경로 이탈·바이너리 차단)
  - **어드민 진단 로그 조회/다운로드 API**: `X-Admin-Api-Key` 인증 기반으로 사용자별 로그 목록 조회(이름 변경 이전 `_{userId}` 폴더 포함), 개별 `.txt` 다운로드, 다건 선택 `.zip` 스트리밍 다운로드를 제공.
- **서버 API 호출 로그 기록 및 어드민 조회 (`ApiCallLoggingFilter`, `ApiCallLogService`, `AdminApiCallLogV2Controller`)**:
  - `ApiCallLoggingFilter`가 `Ordered.HIGHEST_PRECEDENCE`로 모든 HTTP API 요청(앱·레거시·어드민 포함)을 캡처하고, `ApiV2SecurityConfig` 내 컨텍스트 캡처 필터로 인증 주체(`USER` JWT `subject` 또는 `ADMIN`)를 식별하여 `logs/api/yyyy-MM-dd.jsonl`에 JSON Lines 형식으로 일별 저장 (대량 위치 동기화 응답은 힙 메모리 보호를 위해 `ContentCachingResponseWrapper` 버퍼링을 우회).
  - 요청자 정보(`requesterType`, `requesterUserId`, `requesterPublicId`, `requesterName`, `clientIp`, `userAgent`), `method`/`endpoint`, 쿼리 파라미터, 요청 바디 요약, HTTP 상태·성공 여부·응답 시간(`durationMs`) 및 실패 시 에러 코드/메시지를 기록하며, 토큰·비밀번호·인증 키는 `[MASKED]` 처리하고 대용량 배열(6건 이상)과 멀티파트 업로드는 메타정보 위주로 요약.
  - **어드민 API 호출 로그 조회/다운로드 API**: `X-Admin-Api-Key` 인증 기반으로 저장된 날짜 목록 조회, 날짜별 내역 검색·필터(`source`/`success`/`method`/`clientIp`/`query`/`includeAdminLogApis`/페이징), `.jsonl` 원본 파일 다운로드를 제공 (`includeAdminLogApis=false` 시 어드민 로그·차단 IP 관리 API 호출 전체 제외).
- **IP 자동 차단 및 어드민 차단 관리 (`IpBlockFilter`, `IpBlockService`, `IpBlockConfig`, `AdminBlockedIpV2Controller`, `BlockedIp`, `V4__blocked_ips.sql`)**:
  - `IpBlockFilter`가 `Ordered.HIGHEST_PRECEDENCE + 1`로 동작하며, 신뢰 프록시 검증 후 `X-Real-IP` 우선(미존재 시 `X-Forwarded-For` 우측 끝 IP 폴백)으로 클라이언트 IP를 식별.
  - 스캐너 User-Agent, 민감 경로, 미인증 반복 `404`/`405` 응답(60초 내 10회, 일부 기본 정적 경로 제외)을 탐지해 인메모리 캐시와 `blocked_ips` 테이블에 영구 차단(`403 IP_BLOCKED`)을 기록하며, 어드민 API 경로와 화이트리스트 IP는 우회.
  - 어드민 차단 IP 관리 API(`X-Admin-Api-Key` 인증)로 차단 IP 검색·필터링·수동 등록(만료 시각 지정 지원)·해제를 제공하고, `GlobalExceptionHandler`에서 `HttpRequestMethodNotSupportedException`을 `405 METHOD_NOT_ALLOWED`로 반환.
- **차단 규칙 DB 관리 (`BlockRule`, `BlockRuleRepository`, `AdminBlockRuleV2Controller`, `IpBlockService`, `V5__block_rules.sql`)**:
  - 스캐너 User-Agent·민감 경로·쿼리·확장자 패턴을 코드 상수 대신 `block_rules` 테이블(`rule_type`, `pattern`, `enabled`, `description`)로 관리하고, 서버 기동 시 테이블이 비어 있을 때만 기본 규칙을 1회 시딩.
  - 활성 규칙을 불변 스냅샷(`@Volatile`)으로 메모리에 유지하며, 어드민 API로 규칙을 추가·수정·삭제하면 트랜잭션 커밋 직후 캐시를 교체해 재시작 없이 즉시 반영 (단일 서버 기준).
  - 어드민 규칙 관리 API는 기존 `/api/v2/admin/**` 규칙(`X-Admin-Api-Key` + `ROLE_ADMIN`)으로 보호. 패턴은 소문자로 정규화하고 최소 길이·형식을 검증하며, 앱 정상 경로·일반 User-Agent와 충돌하는 패턴은 `400`으로 거부, 중복은 `409`로 응답. 규칙 관리 API 호출은 `includeAdminLogApis=false` 조회 시 제외.
- **FCM 기반 온디맨드 현재 위치 요청 및 비동기 응답 수집 (`OnDemandLocationService`, `FirebaseFcmPushSender`, `OnDemandClientV2Controller`, `AdminOnDemandLocationV2Controller`, `V7__on_demand_location.sql`)**:
  - 사용자당 최신 활성 기기 FCM 토큰 1건을 `user_push_tokens` 테이블로 관리하며, 동일 단말에서 계정 전환 시 기존 계정의 토큰 바인딩을 자동 해제하고 로그아웃 및 `UNREGISTERED` 응답 시 즉시 비활성화.
  - 어드민 위치 요청 발행 API(`X-Admin-Api-Key` 인증)를 통해 특정 사용자(`SINGLE_USER`, 숫자 ID 또는 UUID `publicId`) 또는 전체 사용자(`ALL_USERS`) 대상 배치 요청을 생성하고, Firebase Admin SDK `sendEach()`(500건 단위 청크)로 High-Priority Data-only FCM 명령을 발송 (요청 쿨다운 및 TTL 만료 자동 전환 적용).
  - 클라이언트 위치 응답 콜백 API(`ROLE_USER` JWT 소유자 검증) 수신 시 `on_demand_location_requests` 상태를 갱신하고, `LocationService`를 통해 서버 타임라인(`location`)에 `source = ON_DEMAND`로 동시 적재(`V8__location_source.sql`, 지역 방문 통계에는 출처와 무관하게 포함)한 뒤 생성된 `savedLocationId`를 반환하여 클라이언트 로컬 DB와 이중 저장 없이 정합성을 유지.

---

## 🌐 3. 관리자 웹 대시보드 (`MootPrint-Admin`)

저장된 위치 로그를 날짜별로 검색하고 시간순 이동 궤적과 상세 디바이스 상태를 시각적으로 분석하는 관리자 웹 애플리케이션입니다.

- **버전**: `1.4.10`
- **기술 스택**: Next.js 15.5.7 (App Router), React 19, TypeScript, Tailwind CSS 4, Naver Maps API v3, TopoJSON Client, Axios, Lucide React

### 3.1 핵심 기능 및 UI/UX

- **지도 시각화 (`NaverMap.tsx`)**:
  - 네이버 지도 API v3 기반의 동적 렌더링.
  - 시간 순서에 따른 번호 마커 표시 및 이동 궤적 폴리라인(주황색) 연결.
  - 레이아웃을 반영한 스마트 지도 중심점 계산 및 마지막 기록 위치 자동 포커스.
  - 마커 클릭 시 목록 카드 하이라이트 및 카드 클릭 시 지도 중심 이동의 양방향 인터랙션.
- **타임존 기반 시간순 정렬 및 화면 표기 (`locationService.ts`)**:
  - `parseRecordedEpochMs`: `recordedAt` 로컬 시각과 `timezoneOffset`(기본값 `+09:00`)을 결합하여 절대 UTC Epoch 밀리초를 계산하고 정렬하여 시간 역전 방지.
  - `formatLocalRecordedTime`: 단말기 로컬 시각의 `HH:mm:ss`를 가감 없이 정확히 표시하며, `+09:00` 이외의 타임존일 경우 `(UTC+8)`, `(UTC+4)` 등 오프셋 라벨을 명시.
- **위치 목록 카드 (`LocationCard.tsx`)**:
  - 위치 순번, 기록 시각, 위·경도 좌표, 배터리 잔량 및 충전 상태, 네트워크 종류(WiFi/LTE/None)와 연결망 이름 직관적 표시.
- **CORS 프록시 (Next.js API Routes)**:
  - Next.js 서버 라우트를 통한 백엔드 API 호출로 브라우저 CORS 문제 해결 및 `X-Admin-Api-Key` 헤더 전달.
- **국내 행정구역 방문 통계 대시보드 (`src/app/stats/page.tsx`, `RegionStatsMap.tsx`)**:
  - Naver Map v3 + TopoJSON(`sido-client.topo.json`, `sigungu-client.topo.json`) 기반 경량 폴리곤 렌더링.
  - 사용자별 기초(시·군·구) / 광역(시·도) 방문 통계 조회, 검색 및 상태 필터 탭(`전체`, `방문`, `경유`, `미방문`) 지원.
  - 정렬 기준(`방문 > 경유 > 미방문`, `체류일 > 체류시간 > 코드`) 적용, 목록 내 순번(`#{num}`) 표시, 조회 시 최상단 정렬 지역 기본 선택.
  - 수동 집계 모드(`최신 로그만 반영`, `방문 규칙으로 재계산`, `처음부터 전체 재집계`) 비동기 실행 및 2초 간격 상태 폴링, `?` 도움말 팝업, 모바일 헤더(`<-` 아이콘 전용 뒤로 가기) 지원.
- **진단 로그 및 위치 요청 통합 관리 (`src/app/logs/page.tsx`, `ApiLogsPanel.tsx`, `LocalLogsPanel.tsx`, `BlockedIpsPanel.tsx`, `OnDemandLocationPanel.tsx`, `apiCallLogService.ts`, `diagnosticLogService.ts`, `blockedIpService.ts`, `onDemandLocationService.ts`)**:
  - `Header`의 `위치 요청`·`진단 로그` 링크로 진입하며 상단 `API 로그` / `로컬 로그` / `차단 IP` / `위치 요청` 탭 전환을 제공 (`?userId=...` 파라미터 존재 시 `로컬 로그` 탭, `?tab=blocked` 시 `차단 IP` 탭, `?tab=on-demand` 시 `위치 요청` 탭 자동 선택).
  - **API 로그**: 날짜 입력 및 저장된 날짜 파일 선택, 소스(`APP`/`ADMIN`/`LEGACY`/`OTHER`)·결과(`성공`/`실패`)·Method·키워드·`어드민/차단 IP 로그 조회 API 포함` 여부 필터, 건수 요약 카드, 반응형 테이블 및 페이지네이션, 네이티브 `<dialog>` 상세 보기 모달(`이 IP 차단` 연동 포함), `.jsonl` 원본 파일 다운로드를 지원.
  - **로컬 로그**: 숫자 ID 또는 UUID `publicId` 기반 사용자 업로드 로그 목록 조회, 개별 `.txt` 다운로드 및 체크박스 다중 선택 기반 `.zip` 일괄 다운로드 지원.
  - **차단 IP**: IP/상세 사유 검색 및 차단 사유(`SCANNER_UA`/`SENSITIVE_PATH`/`REPEATED_404`/`MANUAL`) 필터, 요약 카드, 수동 차단 등록(IPv4/IPv6·엔드포인트 차단 규칙 동시 등록 및 중복 규칙 안내·상세 사유·만료 시각) 및 차단 해제 확인 `<dialog>` 모달, 차단 IP별 API 호출 내역(`clientIp` 정확 일치 기준) 조회 모달 및 `API 로그 탭에서 열기` 연동을 지원.
  - **위치 요청**: 특정 사용자(숫자 ID 또는 UUID `publicId`) 단건 요청 및 전체 사용자 일괄 요청(네이티브 `<dialog>` 확인 모달 포함), TTL 설정, 미완료 배치 2.5초 주기 순차(`setTimeout`) 자동 폴링(요청 순번·`AbortController` 기반 경합 방지), 상태별 집계 카드(`수신 완료`/`응답 대기`/`실패`/`시간 만료`/`기기 미등록`), 컨테이너 쿼리 반응형 결과 테이블(좌표·정밀도·측위 소스·배터리·네트워크·실패 사유 및 네이버/구글 지도 바로가기)을 지원.
  - 전 화면(`Header`, `/stats`, `/logs`)의 사용자 ID 입력칸에 최소 너비와 통일된 플레이스홀더(`사용자 ID 입력`), 1줄 유지 반응형 헤더 및 `지역 통계`·`진단 로그` 그룹 줄바꿈, `/stats`·`/logs` 페이지 드래그 방지(`select-none`)를 적용.

---

## 📋 4. 주요 변경 이력 (Version History)

### develop 선반영 (2026-12-12)

- **Android 앱 (`MootPrint` `develop`)**:
  - **미사용 `LocationTrackingService` 및 잔여 참조 제거**: 실행 경로(`startService`/`startForegroundService`/`bindService`)에서 호출되지 않던 `LocationTrackingService`, `LocationTrackingServiceConfigTest`, `AndroidManifest.xml` 서비스 선언, `HybridLocationManager`의 관련 메서드·상태 필드(`startForegroundService`/`stopForegroundService`/`isForegroundServiceRunning`/`foregroundServiceActive`) 및 미사용 문자열(`feature_foreground`)·주석·문서 설명을 제거하고 실제 구조(`AlarmManager` + `ActivityTransitionReceiver` + `LocationWorker` + `TrackingWatchdogWorker`) 기준으로 정리 (워커 포그라운드 승격용 `FOREGROUND_SERVICE`/`FOREGROUND_SERVICE_LOCATION` 권한 및 `SystemForegroundService` 선언은 유지)

### v2.6.5 (2026-12-12)

- **Android 앱 (`MootPrint` v2.6.5, `versionCode 29`)** *(실행되지 않는 서비스에 적용되어 실제 동작 변화 없음)*:
  - **서비스 위치 요청 중복 재등록 제거 (`LocationTrackingService`)**: `AppliedRequest` 및 `computeRequestConfig` 순수 함수 분리와 `synchronized(requestLock)` 멱등화로 설정이 동일할 때 반복 `removeLocationUpdates` → `requestLocationUpdates`를 방지. `batteryReceiver` 정수 퍼센트 변화 필터링·`scale <= 0` 가드, `startLocationTracking()` 중복 등록 제거, `addOnFailureListener` 비동기 실패 롤백 및 `[SERVICE]` 진단 로그 추가
  - **장시간 정지 시 `BALANCED` 전환 (`LocationTrackingService`)**: 15분 이상 정지(`stationarySinceElapsedMs`, `SystemClock.elapsedRealtime()`) 지속 시 `PRIORITY_BALANCED_POWER_ACCURACY`로 낮추고 이동 감지 시 즉시 `HIGH/1m`로 복귀. 50m 정확도 게이트(`isMovementTrustworthy`, `shouldSkipServiceRecord`)로 실내 Wi-Fi 흔들림에 의한 오탐·오기록을 방어하며 오차 초과 대이동(`distanceM > accuracyM + 100m`)은 통과

### v2.6.4 / v1.3.3-SNAPSHOT (2026-12-10)

- **Android 앱 (`MootPrint` v2.6.4, `versionCode 28`)**:
  - **토큰 갱신 응답 유실 방지 (`AuthSessionCoordinator`, `AuthSessionManager`)**: 리프레시 요청과 새 세션 저장을 `withContext(NonCancellable)`로 묶어 `LocationWorker` 등 호출 작업이 중단돼도 서버가 회전한 토큰을 저장하도록 수정. 인증 전용 `OkHttpClient`에 타임아웃(connect 15초·read 30초·write 15초·call 40초)을 명시 (위치 업로드 클라이언트는 변경 없음)
  - **이전 계정으로 자동 재로그인 (`AuthSessionManager.createGoogleSignInClient`, `fetchFreshGoogleIdTokenSilently`)**: 세션 복구 시 프로필 이메일로 `GoogleSignInOptions.setAccountName`을 지정한 `silentSignIn()`을 먼저 시도하고, 실패하면 기존 계정 미지정 방식으로 1회 재시도. 다중 계정 기기에서 `SIGN_IN_REQUIRED(4)`로 복구가 반복 실패하던 문제 대응. 돌아온 계정이 프로필과 다르면 사용하지 않음(`SILENT_SIGNIN_ACCOUNT_MISMATCH`). 최초 로그인 화면은 기존처럼 계정 선택 유지
  - **계정 재연결 알림 (`AuthReconnectNotifier`)**: 자동 복구가 `SILENT_SIGNIN_4` / `SILENT_SIGNIN_ACCOUNT_MISMATCH`로 실패하면 "계정 다시 연결 필요" 알림을 실패 구간당 1회 표시(탭 시 앱 실행 → 기존 재인증 흐름), 세션 확보·로그아웃 시 자동 제거
  - **정지 15분 정기 기록 캐시 재사용 보강 (`LocationWorker`, `DuplicatePreventionHelper`)**: 활동 인식이 차량 이동을 놓쳐 정지로 판단된 상태에서 직전 좌표가 그대로 재사용되던 문제(버스 이동 중 08:40·08:45 동일 좌표)를 막기 위해, 5분 조건부 슬롯이 실제 이동(>50m)을 기록한 직후(12분 이내)의 15분 정기 기록은 측위 경로만 이동 중 기록과 동일하게 처리(캐시 미사용, 신선도 검증·GNSS 재측위·포그라운드 승격·네트워크 보완). 또한 같은 Wi-Fi가 아닐 때 정지 캐시가 직전 기록에서 100m 넘게 벗어나고 정확도도 30m보다 나쁘면(실내 기지국·Wi-Fi 좌표 튐, 귀가 후 22:45·23:00 사례) 캐시·BALANCED 재확인을 건너뛰고 캐시 불허 새 측위로 진행하며, 새 측위가 같은 캐시를 돌려주면 채택하지 않음. 정확한 캐시와 평소 정지 기록은 기존과 동일하며, 판단 결과를 `[WORKER] stationary_cache_bypass reason=RECENT_MOVEMENT|JUMP`로 기록
  - **진단 로그 보강 (`LocationDiagnosticLogger`, `LocationWorker`)**: `[AUTH] v2_refresh_ok / v2_refresh_unauthorized / v2_refresh_transient`, `v2_recover_hinted_failed`, `reconnect_notification_shown`, 워커 중단 시 `[WORKER] stopped ... reason=`(Android 12+ `stopReason`) 기록
- **백엔드 서버 (`MootPrint-Server` v1.3.3-SNAPSHOT)**:
  - **리프레시 토큰 재사용 유예 (`AuthV2Service`, `RefreshToken`, `RefreshTokenRepository`, `JwtProperties`)**: `refresh_token`에 `revoke_reason`(`ROTATED`/`LOGOUT`)·`replaced_by_hash` 컬럼 추가(`V9__refresh_token_reuse_grace.sql`, 배포 전 수동 적용, 기존 행 null). 갱신 조회를 `PESSIMISTIC_WRITE` 잠금으로 직렬화하고, 회전 후 `mootprint.jwt.refresh-token-reuse-grace`(기본 `PT5M`, `PT0S`면 비활성) 이내에 구 토큰이 다시 오면 마지막 후계 토큰이 미사용일 때만 새 토큰 쌍을 재발급(`REFRESH_GRACE_REISSUE` 로그). 로그아웃 토큰·기존 행·유예 경과·후계 사용 후 재사용은 기존과 동일하게 `401 INVALID_REFRESH_TOKEN`
- **배경 (2026-12-10 사례)**: 15:15 토큰 회전 응답을 앱이 저장하지 못해 다음 갱신이 401로 끊기고, 계정 미지정 `silentSignIn()`이 다중 계정 기기에서 `SIGN_IN_REQUIRED(4)`로 반복 실패해 약 3시간(13건) 위치가 서버에 저장되지 않음(로컬 보존 후 재로그인 시 업로드). v2 로그인 프로필은 레거시 `userId`가 0이라 레거시 폴백도 동작하지 않았으며, 레거시 제거 방침에 따라 폴백은 확장하지 않음

### v2.6.3 / v1.3.2-SNAPSHOT (2026-12-09)

- **Android 앱 (`MootPrint` v2.6.3, `versionCode 27`)**:
  - **온디맨드 기록 출처 구분 및 정기 기록 판단 분리 (`LocationRecord`, `LocationDatabase`, `LocationDao`, `LocationHistoryMerger`, `OnDemandLocationWorker`)**: 로컬 기록에 `source` 컬럼(`NULL` = 정기 기록, `ON_DEMAND` = 서버 요청 기록)을 추가하고 Room DB를 v5로 마이그레이션(`MIGRATION_4_5`, 기존 기록 보존). `LocationDao.getLastLocation`에서 `ON_DEMAND` 기록을 제외해 15분 정기·5분 이동 기록, `LocationTrackingService`, `TrackingWatchdogWorker`, 재로그인 기준점 복원이 온디맨드 기록을 기준점으로 사용하지 않도록 분리하고, 온디맨드 기록은 타임라인에 그대로 표시. 이력 동기화 시 서버 `source`를 로컬 기록에 반영하고, 온디맨드 로컬 저장을 `IGNORE` 방식으로 변경해 기존 기록 덮어쓰기를 방지
- **백엔드 서버 (`MootPrint-Server` v1.3.2-SNAPSHOT)**:
  - **위치 기록 출처 컬럼 추가 (`V8__location_source.sql`, `Location`, `LocationService`, `OnDemandLocationService`)**: `location.source` 컬럼을 추가하고 온디맨드 응답 저장 시 `ON_DEMAND`로 기록. 이력 동기화(`LocationSyncItem`) 및 날짜별 조회(`LocationInfo`) 응답에 `source`를 포함하고, 기존 온디맨드 기록 백필 SQL을 제공 (지역 방문 통계는 출처와 무관하게 기존과 동일하게 집계)

### v2.6.2 / v1.3.1-SNAPSHOT / v1.4.10 (2026-12-09)

- **Android 앱 (`MootPrint` v2.6.2, `versionCode 26`)**:
  - **정기 기록 판단과 온디맨드 기록 분리 (`LocationWorker`)**: 초기·동시 정시 기록 중복 스킵 판단과 5분 이동 기록 거리 검사(`DuplicatePreventionHelper.shouldRecordNow`)가 DB 마지막 기록 대신 `DuplicatePreventionHelper`의 정기 기록 기준점(마지막 기록 시각·좌표)을 사용하도록 변경해 온디맨드 기록이 정기 기록 판단에 영향을 주지 않도록 분리
  - **온디맨드 응답 안정화 (`OnDemandLocationWorker`, `OnDemandLocationModels`, `PushTokenSyncWorker`)**: Expedited 작업을 Android 12(S) 이상에서만 지정, 응답 전송 실패 시 만료 여유가 있을 때만 워커 내 1회 지연 재전송, 측위 Task 취소(`addOnCanceledListener`) 시 대기 고착 방지, `CancellationException` 재전파, 응답 `accepted` 필드 nullable 처리
- **백엔드 서버 (`MootPrint-Server` v1.3.1-SNAPSHOT)**:
  - **온디맨드 발송 결과 반영 레이스 컨디션 해결 (`OnDemandLocationService`, `OnDemandLocationRequestRepository`)**: FCM 발송 결과 저장을 `PENDING` 상태일 때만 전이하는 원자적 조건부 UPDATE(`transitionStatusIfCurrent`)로 변경해 빠른 클라이언트 응답(`COMPLETED`/`FAILED`)이 덮어써지지 않도록 보강
  - **FCM 토큰 오비활성화 방지 (`FirebaseFcmPushSender`, `AuthV2Service`)**: `INVALID_ARGUMENT` 오류를 `UNREGISTERED`로 취급하지 않도록 수정하고, 만료되지 않은 리프레시 토큰으로 로그아웃한 경우에만 푸시 토큰을 비활성화
  - **인덱스 및 스케줄링 보강 (`V7__on_demand_location.sql`, `OnDemandLocationBatch`, `OnDemandLocationRequest`, `SchedulingConfig`)**: 쿨다운·최근 요청 조회용 인덱스(`idx_odl_batches_scope_time`, `idx_odl_batches_requested_at`, `idx_odl_requests_user_time`) 추가, 통계 배치 비활성화 설정과 무관하게 스케줄링(온디맨드 만료 처리 등)이 항상 동작하도록 변경
- **관리자 웹 (`MootPrint-Admin` v1.4.10)**:
  - **위치 요청 패널 안정화 (`OnDemandLocationPanel.tsx`, `onDemandLocationService.ts`, `/api/location-requests` 프록시)**: 목록·상세 조회 중복 API 호출과 폴링 레이스 컨디션을 요청 순번·`AbortController`로 해결하고, 느린 응답 시 abort 루프를 막기 위해 폴링을 `setInterval`에서 순차 `setTimeout`으로 전환. 로딩 상태 고착 및 이전 오류 메시지 잔존 수정, 프록시 타임아웃(조회 15초·발송 30초)·`limit`(1~50) 검증 및 배치 ID UUID 형식 검증 추가

### v2.6.1 (2026-12-09)

- **Android 앱 (`MootPrint` v2.6.1, `versionCode 25`)**:
  - **로그아웃·재로그인 푸시 토큰 동기화 보강 (`AuthRepository`, `AuthSessionManager`, `PushTokenStore`, `PushTokenSyncWorker`, `MootPrintFirebaseMessagingService`, `OnDemandLocationWorker`)**: 로그아웃 시 `AuthSessionManager.logoutV2` 연동·온디맨드 워커 취소·토큰 동기화 상태 초기화를 수행하고, 로그인 시 프로필 저장 완료 직후 예약 및 영속 `force_sync_pending` 플래그(`APP_START` 일반 진입 시 `KEEP` 정책)로 재로그인 시 토큰 재등록 누락(`NO_ACTIVE_DEVICE` 고착)을 해결. 세션과 프로필 간 `publicId` 자가 복구 및 측위·동기화 중 로그아웃/계정 전환 가드를 추가
  - **재로그인 초기 중복 기록 차단 및 화면 즉시 갱신 (`AuthRepository`, `LocationWorker`, `LocationScheduler`, `LocationRepository`, `MapActivity`)**: 재로그인 시 Room DB의 마지막 기록 시각을 `DuplicatePreventionHelper`에 복원하고, `LocationWorker` 실행 직렬화(`Mutex`) 및 15분 이내 `INITIAL_*` 중복·10초 이내 동일 위치 정시 충돌 스킵 가드를 추가해 로컬·서버 기록 수 불일치를 방지. 위치 저장 및 온디맨드 응답 적재 시 `LocationHistorySyncEvents.notifySynced` 및 `MapActivity.onResume` 갱신을 연동
- **백엔드 서버 (`MootPrint-Server` v1.3.0-SNAPSHOT 보완)**:
  - **로그아웃 및 FCM 비활성화 경합 방어 (`AuthV2Service`, `OnDemandLocationService`)**: 미폐기(`revokedAt == null`) 리프레시 토큰 로그아웃 시에만 활성 푸시 토큰을 비활성화하고, FCM 발송 중 `UNREGISTERED` 응답 시 발송에 사용된 토큰과 일치하는 경우에만 비활성화하도록 보강 (트랜잭션 3단계 분리, 조회 read-only 전환, `PESSIMISTIC_WRITE` 동시성 제어 및 `fgStatus` 컬럼 확장 포함)

### v2.6.0 / v1.3.0-SNAPSHOT / v1.4.9 (2026-12-09)

- **Android 앱 (`MootPrint` v2.6.0, `versionCode 24`)**:
  - `firebase-messaging` 연동 및 온디맨드 위치 요청 수신·응답 파이프라인 추가 (`MootPrintFirebaseMessagingService`, `OnDemandLocationPayload`, `OnDemandLocationWorker`, `PushTokenSyncWorker`, `PushTokenStore`, `OnDemandLocationModels`)
  - v2 로그인·앱 시작·토큰 갱신 시 FCM 토큰 자동 동기화 및 로그아웃 시 Best-effort 토큰 비활성화 연동
  - High-Priority FCM 요청 수신 시 만료 시각·계정(`publicId`) 검증 후 한시적 포그라운드 승격 기반 3단계 단발 측위 수행, 권한/위치 꺼짐/타임아웃 실패 코드 회신 및 응답 성공 시 `savedLocationId` 기반 로컬 타임라인 무중복 저장 (기존 정기 추적 로직과 완전 격리)
- **백엔드 서버 (`MootPrint-Server` v1.3.0-SNAPSHOT)**:
  - Firebase Admin SDK 연동 및 온디맨드 현재 위치 요청·응답 아키텍처 추가 (`V7__on_demand_location.sql`, `UserPushToken`, `OnDemandLocationBatch`, `OnDemandLocationRequest`, `FirebaseFcmPushSender`, `OnDemandLocationService`, 클라이언트/어드민 v2 컨트롤러)
  - 사용자당 단일 활성 FCM 토큰 관리(동일 기기 계정 전환 시 기존 바인딩 정리 및 `UNREGISTERED` 자동 비활성화), 특정 사용자(`SINGLE_USER`)·전체 사용자(`ALL_USERS`) High-Priority Data-only FCM 발송 및 쿨다운/TTL 만료 처리, 클라이언트 응답 수신 시 서버 `location` 타임라인 동시 적재(`savedLocationId` 반환) 및 차단 규칙 앱 정상 경로 보호 샘플 확장
- **관리자 웹 (`MootPrint-Admin` v1.4.9)**:
  - 온디맨드 위치 요청 프록시 라우트 및 `onDemandLocationService` 추가
  - 상단 `Header`의 `위치 요청` 바로가기 및 `/logs?tab=on-demand` 탭(`OnDemandLocationPanel.tsx`) 추가: 특정/전체 사용자 위치 요청 발송(전체 발송 확인 `<dialog>` 모달), 미완료 배치 자동 폴링, 상태 요약 카드 및 반응형 응답 결과 테이블(좌표·정밀도·배터리·네트워크·실패 사유·외부 지도 연동) 제공

### v1.2.9-SNAPSHOT / v1.4.8 (2026-12-08)

- **백엔드 서버 (`MootPrint-Server` v1.2.9-SNAPSHOT)**:
  - API 호출 로그 분석 기반 우선 추가 권장 차단 규칙 14건(`EXTENSION` `.msi`, `.zip`, `.tar.gz`, `.tgz`, `.rar`, `.7z` 6건 및 `SEGMENT_PATH` `/dns-query`, `/resolve`, `/doh`, `/portal`, `/forum`, `/forums`, `/community`, `/board` 8건)을 DB 마이그레이션(`V6__extra_block_rules.sql`)과 `IpBlockService` 기본 규칙(`DEFAULT_RULES`)에 반영
- **관리자 웹 (`MootPrint-Admin` v1.4.8)**:
  - `/api/block-rules` 프록시 라우트 및 `blockRuleService` 추가
  - API 로그 상세 모달의 `"이 IP 차단"` 및 차단 IP 추가 모달에서 엔드포인트 차단 규칙을 함께 전송하도록 연동하고, 이미 등록된 규칙(`409 BLOCK_RULE_ALREADY_EXISTS`)인 경우 실패 처리 대신 안내 메시지로 표시

### v2.5.3 (2026-12-05)

- **Android 앱 (`MootPrint` v2.5.3, `versionCode 23`)**:
  - 비행기 모드 등 오프라인 상태에서 내장 경량 타임존 격자(`tz_grid.bin`, `OfflineTimezoneResolver`, `TimezoneGrid`) 및 공해상 경도(`round(lon / 15)`) 기반 좌표 타임존 오프셋 자동 매핑, 달력 기록 일자 조회(`getRecordedDaysInMonth`)의 기록 당시 타임존 기준 통일 및 측위 보완

### v2.5.2 (2026-12-05)

- **Android 앱 (`MootPrint` v2.5.2)**:
  - **이동 중 재측위 시 한시적 포그라운드 승격 (`LocationWorker`, `AndroidManifest.xml`, `LocationDiagnosticLogger`)**: `isMoving == true`이고 앱이 백그라운드에 있는 상태에서 1차 측위가 실패(`null`)하거나 스탈(`>60s`)·저정밀(`>=100m`)로 재측위가 필요한 경우에 한해 WorkManager `SystemForegroundService`(`FOREGROUND_SERVICE_TYPE_LOCATION`)로 잠깐 승격(`setForeground`)하여 OS 백그라운드 위치 스로틀링을 우회한 뒤 고정밀 GNSS를 재측위하고, 워커 종료와 함께 알림을 즉시 해제하도록 개선 (정지 중 또는 1차에서 신선한 좌표를 이미 확보한 경우에는 승격·알림 노출 없음, 승격 결과 `fg=OK`/`ERR` 진단 로그 추가)

### v2.5.1 (2026-12-05)

- **Android 앱 (`MootPrint` v2.5.1)**:
  - **귀가·장소 이동 직후 스탈 폴백의 `CACHE_STATIC` 고착 방지 (`LocationWorker`, `DuplicatePreventionHelper`)**: 백그라운드 측위 스로틀링 등으로 유의미한 이동(`> 50m`) 또는 네트워크·Wi-Fi BSSID 전환 직후 스탈/캐시 폴백 좌표가 저장될 때 새 `wifiBssid` 확정을 보류(`last_baseline_unverified`)하도록 수정(동일 장소 `<= 50m` 실내 단거리 이동은 기존 `CACHE_STATIC` 유지). 이후 정지 15분 정기 슬롯에서 백그라운드 쿼터 회복 후 신선한 좌표(`age <= 60s` 및 기존 캐시보다 최신 시각)를 최대 2회까지 보정 측위(`UNVERIFIED_BASELINE`)하고, 깊은 지하 등 완전 음영 구역에서는 2회 상한 도달 시 기준점을 확정해 배터리 소모를 방지. 또한 일반 `CACHE_UNTRUSTED` 단발 `BALANCED` 측위에서도 동결된 동일 시각 캐시(`SAME`) 반환을 배제하도록 신선도 검증을 보강

### v1.2.8-SNAPSHOT (2026-12-06)
- **백엔드 서버 (`MootPrint-Server` v1.2.8-SNAPSHOT)**:
  - 스캐닝 의심 경로 및 스캐너 User-Agent 차단 기준 보강, 대소문자 불일치로 매칭되지 않던 기존 규칙 수정
  - 차단 규칙(스캐너 User-Agent·민감 경로·쿼리·확장자)을 DB(`block_rules`)로 관리하고 어드민 API로 즉시 반영하도록 변경 (`V5__block_rules.sql` 추가, 기본 규칙은 빈 테이블일 때만 시딩)

### v1.2.7-SNAPSHOT (2026-12-03)
- **백엔드 서버 (`MootPrint-Server` v1.2.7-SNAPSHOT)**:
  - 해킹 및 스캐닝 차단 경로 및 자동 차단 규칙 추가

### v1.2.6-SNAPSHOT / v1.4.7 (2026-12-01)

- **백엔드 서버 (`MootPrint-Server` v1.2.6-SNAPSHOT)**:
  - **어드민 차단 IP API 로그 필터 범위 확장 (`ApiCallLogService`)**: `includeAdminLogApis=false` 조회 시 어드민 차단 IP 관리 API의 전체 메서드(`GET`/`POST`/`DELETE`) 호출(`201`, `409`, `204` 등)을 제외하고, `includeAdminLogApis=true`일 때만 포함되도록 수정.
  - **`clientIp` 정확 일치 필터 추가 (`AdminApiCallLogV2Controller`, `ApiCallLogService`)**: 어드민 API 호출 로그 조회 API에 선택적 `clientIp` 쿼리 파라미터를 추가해, 통합 검색(`query`)과 분리하여 해당 IP가 실제로 요청한 내역(`entry.clientIp` 정확 일치)만 필터링할 수 있도록 개선.
- **관리자 웹 (`MootPrint-Admin` v1.4.7)**:
  - **차단 IP 호출 내역 `clientIp` 필터 연동 (`BlockedIpsPanel.tsx`, `apiCallLogService.ts`, `apiCallLog.ts`, API 로그 프록시 라우트)**: 차단 IP별 호출 내역 모달 조회 시 통합 검색 `query` 대신 `clientIp` 파라미터를 전달해 요청 본문·오류 메시지·유사 IP가 섞이지 않고 해당 IP의 실제 요청 내역만 표시되도록 수정.

### v1.2.5-SNAPSHOT / v1.4.6 (2026-11-30)

- **백엔드 서버 (`MootPrint-Server` v1.2.5-SNAPSHOT)**:
  - **IP 자동 차단 및 어드민 차단 관리 (`IpBlockFilter`, `IpBlockService`, `IpBlockConfig`, `AdminBlockedIpV2Controller`, `BlockedIp`, `V4__blocked_ips.sql`)**: 스캐너 User-Agent·민감 경로·미인증 반복 `404`/`405`(60초 10회) 요청을 자동 차단(`403 IP_BLOCKED`)하고, 신뢰 프록시 기반 `X-Real-IP` 우선 클라이언트 IP 추출 및 차단 IP 조회·등록·해제 관리 API를 추가.
  - **HTTP 메서드 오류 응답 개선 (`GlobalExceptionHandler`)**: 지원하지 않는 HTTP 메서드 요청 시 `500 INTERNAL_ERROR` 대신 `405 METHOD_NOT_ALLOWED`를 반환하도록 수정.
  - **어드민 로그 조회 API 필터 확장 (`ApiCallLogService`)**: `includeAdminLogApis=false` 조회 시 어드민 차단 IP 목록 조회(`GET`) 호출도 함께 제외하도록 보완 (`POST`/`DELETE` 변경 이력은 유지).
- **관리자 웹 (`MootPrint-Admin` v1.4.6)**:
  - **진단 로그 관리 내 차단 IP 관리 탭 추가 (`BlockedIpsPanel.tsx`, `blockedIpService.ts`, 차단 IP 프록시 라우트, `ApiLogsPanel.tsx`, `LocalLogsPanel.tsx`, `logs/page.tsx`)**: `/logs` 페이지에 `차단 IP` 탭을 추가해 차단된 IP 목록·사유별 필터·수동 등록·해제 확인 모달, 차단 IP별 API 호출 내역 모달, `API 로그` 상세 모달과의 상호 이동(`이 IP 차단` / `API 로그 탭에서 열기`) 및 `어드민/차단 IP 로그 조회 API 포함` 필터·`로컬 로그` 입력 문구 간소화를 구현.

### v2.5.0 / v1.2.4-SNAPSHOT (2026-11-29)

- **Android 앱 (`MootPrint` v2.5.0)**:
  - **계정별 로컬 DB 격리 및 로그아웃 정리 (`LocationDatabase`, `LocationDao`, `LocationRepository`, `LegacyLocationOwnerPolicy`, `AuthRepository`, `UserProfile`, `UserPreferences`)**: Room DB v4 비파괴 마이그레이션(`MIGRATION_3_4`)으로 `ownerKey` 컬럼·인덱스를 도입해 다중 계정 간 로컬 기록 노출 및 타 계정 오업로드를 차단하고, `LegacyLocationOwnerPolicy`로 v1/v2/v3 기존 기록을 첫 로그인 계정에 1회 안전 귀속. 로그아웃 시 로컬 프로필·세션 및 대기 중인 위치/인증/로그 워커와 중복 방지·활동 상태를 서버 요청 전에 즉시 정리하고, `UserPreferences` 계정 전환 시 잔여 식별자 누수를 차단
  - **배터리 최적화 해제 팝업 복원 (`MainActivity`)**: 전경·백그라운드·신체 활동 권한 이후 단계로 배터리 최적화 해제 안내 및 시스템 `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 다이얼로그를 연결하고, 거부 시 앱 설정 폴백(`SettingsReturnTarget.BATTERY_OPTIMIZATION`) 및 대화형 v2 재인증 순서를 조율
  - **서버 위치 이력 커서 Pull, 무중복 병합 및 동기화 진행 UI (`LocationHistorySyncWorker`, `LocationHistorySyncStore`, `LocationHistoryMerger`, `MainActivity`, `MapActivity`, `MapViewModel`)**: 로그인·v2 세션 복구·앱 시작 시 백그라운드 `WorkManager`(명시적 로그인 시 `REPLACE`)로 1,000건씩 서버 이력을 오름차순 Pull해 `serverId`(`UNIQUE(ownerKey, serverId)`) 및 기존 로컬 기록 연결(`±1초`·좌표 허용 오차)로 중복 없이 병합하고, 401 토큰 갱신 재시도·중지/취소 재시도 보호·중간 로그아웃/계정 전환 가드를 적용. 동기화 진행 시 `MainActivity` 사용자 카드 내 실시간 진행 건수·1회성 시작/완료 토스트와 `MapActivity` 상단 `LinearProgressIndicator`·`"동기화 중…"` 안내 및 실시간 지도 갱신을 제공
- **백엔드 서버 (`MootPrint-Server` v1.2.4-SNAPSHOT)**:
  - **커서 기반 위치 동기화 API (`LocationV2Controller`, `LocationService`, `LocationRepository`, `LocationSyncDtos`, `ApiCallLoggingFilter`)**: 커서 기반 위치 동기화 엔드포인트를 추가해 `ROLE_USER` JWT 기반 본인 위치 기록을 최대 1,000건 단위 키셋 페이지네이션으로 제공하고, `ApiCallLoggingFilter`에서 해당 경로의 응답 메모리 버퍼링을 제외

### v1.2.3-SNAPSHOT / v1.4.4 (2026-11-29)

- **Android 앱 (`MootPrint` - `feature/diagnostic-log-upload`)**:
  - **매일 00시 로컬 진단 로그 자동 업로드 (`DiagnosticLogUploadScheduler`, `DiagnosticLogUploadWorker`, `DiagnosticLogUploadStore`, `LocationDiagnosticLogger`)**: 매일 로컬 `00:01~00:05` `WorkManager`(`NetworkType.CONNECTED`) 체인으로 전일 및 최근 7일 내 미전송 로그 파일을 서버 진단 로그 업로드 API로 업로드. MediaStore(`Downloads/MootPrint/`) 및 앱 외부 `logs/` 폴백 읽기와 `401` 시 JWT 토큰 갱신 재시도를 지원하며, `MainActivity`·`BootReceiver`와 생명주기를 연동
- **백엔드 서버 (`MootPrint-Server` v1.2.3-SNAPSHOT)**:
  - **진단 로그 저장 및 어드민 다운로드 API (`DiagnosticLogService`, `DiagnosticLogV2Controller`, `AdminDiagnosticLogV2Controller`)**: 인증 사용자별 `logs/local/{정제된이름}_{userId}/` 디렉토리에 원자적 파일 저장(최대 5MB, `413` 예외 처리)을 구현하고, 어드민 목록 조회·개별 `.txt` 다운로드·선택 일자 `.zip` 스트리밍 다운로드 API를 추가
  - **API 호출 로그 기록 및 어드민 조회 API (`ApiCallLoggingFilter`, `ApiCallLogService`, `AdminApiCallLogV2Controller`)**: 전체 HTTP 요청/응답(요청자 정보, method/endpoint, 마스킹·요약된 파라미터/바디, 상태 코드, 성공 여부, 소요 시간, 오류 정보)을 `logs/api/yyyy-MM-dd.jsonl`에 저장하고, 날짜 목록·필터링 조회·원본 `.jsonl` 다운로드 API를 추가
- **관리자 웹 (`MootPrint-Admin` v1.4.4)**:
  - **사용자별 진단 로그 관리 페이지 (`/logs`, 진단 로그 프록시 라우트, `Header.tsx`, `stats/page.tsx`)**: 사용자 ID 검색 기반 로그 목록 조회, 개별 및 다중 선택 ZIP 다운로드 기능을 추가하고, 헤더 반응형 레이아웃(`지역 통계`·`진단 로그` 그룹 줄바꿈, 입력칸 최소 너비, 플레이스홀더 통일) 및 `/stats`·`/logs` 드래그 방지(`select-none`)를 적용
  - **진단 로그 탭 전환(`API 로그` / `로컬 로그`) 및 API 호출 로그 뷰어 (`ApiLogsPanel.tsx`, `LocalLogsPanel.tsx`, API 로그 프록시 라우트)**: `/logs` 페이지에 `API 로그`·`로컬 로그` 전환 탭을 도입하고, 날짜별 API 호출 내역 검색·필터링·상세 `<dialog>` 모달·`.jsonl` 원본 다운로드 기능을 추가

### v2.4.0 (2026-11-28)

- **Android 앱 (`MootPrint`)**:
  - **앱 업데이트 복구 및 구버전 작업 정리 (`BootReceiver`, `HybridLocationManager`, `TrackingWatchdogWorker`)**: `MY_PACKAGE_REPLACED` 수신 시 로그인 여부를 확인한 뒤 로그인 사용자에 한해 알람·활동 전환·워치독 체인과 `AuthSessionWorker`를 즉시 재시작해 업데이트 후 기록 공백을 방지. `TrackingWatchdogWorker`가 `STALE_HEARTBEAT` 복구 시 누락된 15분 정각 슬롯(`catchUpSlotAt`)을 전달하도록 보완하고, `ensureAlarmChainScheduled()`와 워치독에서도 구버전 `hybrid_location_periodic` 잔여 작업을 취소하도록 개선
  - **알람 프로필 조회 오류 방어 (`LocationAlarmReceiver`)**: `UserPreferences` 조회 실패(`isFailure`)를 로그아웃으로 오인해 추적 체인과 워치독을 영구 중지하던 문제를 수정하고, 읽기 오류 시 다음 5분 알람을 유지한 채 진단 로그(`USER_PREFS_READ_ERROR`)를 기록하도록 보강
  - **권한 설정 복귀 및 가이드 팝업 흐름 개선 (`MainActivity`, `DeviceOptimizationHelper`)**: 설정 이동 대상을 `SettingsReturnTarget`(전경 위치·백그라운드 위치·활동 인식·GPS)으로 분리하고 `onSaveInstanceState`로 상태를 보존해 설정 복귀 시 다음 권한 단계 누락·재질문을 방지. 설정 가이드 `showAllGuides()`에서 "확인" 클릭 시에만 다음 권한 가이드를 표시해 "설정으로 이동"/취소 시 팝업 중첩을 차단
  - **정지 캐시 우선 조건 정교화 및 DB v1 마이그레이션 (`LocationWorker`, `LocationDatabase`)**: `INITIAL_*`·`EXACT_ALARM_ENV_READY` 트리거, `ACTIVITY_RECOGNITION` 미허용, 기준 네트워크 미존재(`lastRecordedNetworkType == null`) 시 15분 캐시 우선 사용을 제외하고, 비신뢰 캐시 보완 `BALANCED` 측위 시 신선도 제한(`ACTIVE_NETWORK_MAX_AGE_MS`)과 정확한 소스 라벨(`NET_REFRESH`/`COARSE`)을 적용. `MIGRATION_1_2` 추가로 v1→v3 직접 업데이트 시에도 로컬 기록이 유지되도록 개선

### v2.3.6 (2026-11-28)

- **Android 앱 (`MootPrint`)**:
  - **신규 설치자 알림 체인 및 초기 기록 보장 (`HybridLocationManager`, `LocationAlarmReceiver`, `TrackingWatchdogWorker`)**: 첫 추적 시작 시 직전 기록이 없거나 로그아웃 후 15분 이상 공백이 있으면 즉시 1회 초기 기록(`START_TRACKING`)을 실행. 위치·백그라운드 권한 또는 GPS가 미준비된 상태(`ENV_NOT_READY`)에서는 알람 체인을 중단하지 않고 대기 상태를 유지하며, 환경이 준비되는 즉시 알람 또는 워치독이 1회 기록(`ENV_READY`)을 트리거하도록 개선
  - **온보딩 권한 흐름 및 대략적 위치 지원 (`MainActivity`, `LocationWorker`)**: `ACCESS_COARSE_LOCATION` 단독 허용 시에도 위치 권한을 인정하고, `LocationWorker`가 `isCoarseOnly` 환경에서 정확도 임계치로 인한 무한 재측위·실패를 겪지 않도록 보완. 백그라운드 위치·신체활동 권한 다이얼로그 취소 시에도 다음 권한 단계와 추적 컨트롤 초기화가 끊기지 않도록 수정
  - **로그인 상태 경쟁 조건 및 부팅 복구 정합성 개선 (`MainViewModel`, `AuthRepository`, `BootReceiver`)**: Google 로그인 진행 중(`isSigningIn`) `LoginState.Idle` 덮어쓰기 방지 및 로그인 완료 후 프로필 동기화 보완. `BootReceiver`는 로그인된 사용자(`hasServerIdentity`)인 경우에만 추적 체인과 워치독을 재시작하고, `LocationAlarmReceiver`는 미로그인 상태일 때 알람 체인을 정리하도록 수정

### v2.3.5 (2026-11-28)

- **Android 앱 (`MootPrint`)**:
  - **정지 상태 판별 기준 강화 (`ActivityTransitionReceiver`, `LocationWorker`)**: `Still_ENTER` 누락으로 `moving=true`가 장기 고착되는 현상을 차단하기 위해 활동별 TTL(`IN_VEHICLE` 20분, `ON_BICYCLE` 15분, `WALKING`/`RUNNING` 10분) 자동 해제 및 신뢰 가능한 실측(`!isStaleFallback && acc <= 100m`) 연속 2회 정지 시 자동 정지(`STATIONARY_AUTO_STOP`) 전환 추가. 고속 이동·야외 도보 중 `STALE_AGE_FALLBACK`이라도 50m 초과 유효 이동 시 TTL을 연장하고 터널 스탈 폴백 연속 시에는 정지 카운트를 누적하지 않도록 보호
  - **알람-워커 `moving` / `hasMoved` 상태 분리 (`LocationAlarmReceiver`, `LocationWorker`)**: `Still_ENTER` 직후(`moving=false, hasMoved=true`) 워커에서 `moving=true`로 덮어쓰여 7초 능동 폴백 공회전 및 `hasMoved` 미해제 루프가 발생하던 문제 수정
  - **정지 중 `15M_PERIODIC` 캐시 우선 (`LocationWorker`)**: `!isMoving && !hasMoved` 상태에서 동일 비종량제 Wi-Fi 유지 또는 15분 내 동일 망 캐시일 경우 GNSS를 깨우지 않고 `CACHE_STATIC`(`RECORDED_CACHE_STATIC`)으로 즉시 기록 (망 변경·장기 캐시 시 `BALANCED` 1회 보완, 캐시 미존재 시 기존 경로 폴백)
  - **실제 이동 중 능동 폴백 타임아웃 상향 (`LocationWorker`)**: 실제 `isMoving=true`일 때만 능동 FLP+`LocationManager` 병렬 폴백 타임아웃을 `7초 → 10초`로 상향해 고속 이동·음영 구간 포착력 보완
  - **실내 소규모 이동 필터링 (`DuplicatePreventionHelper`, `LocationAlarmReceiver`, `LocationWorker`)**: `WALKING` 중 동일 비종량제 Wi-Fi BSSID 유지(`INDOOR_WIFI`) 또는 신선·고정밀 패시브 50m 이내(`INDOOR_PASSIVE`) 시 5분 알람을 스킵하고, `IN_VEHICLE` 및 `acc > 100m` 구간을 제외한 도보 구간에 오차 보정 유효 거리(`EffectiveDist`) 적용 (`LocationDiagnosticLogger` 디버그 태그 확장 포함)

### v2.3.4 (2026-11-27)

- **Android 앱 (`MootPrint`)**:
  - `LocationWorker`가 `STALE_AGE` / `LOW_ACC` / `BEFORE_LAST` 사유로 재측위에 실패해 기존 캐시 폴백으로 넘어가기 직전, 백그라운드 `getCurrentLocation()` 단축 반환을 보완하기 위해 `PRIORITY_BALANCED_POWER_ACCURACY` 기반 능동 위치 업데이트(`requestLocationUpdates`)와 `LocationManager.NETWORK_PROVIDER` 단발 조회를 7초 타임아웃(`age < 10초`, `acc <= 800m` 수용)으로 추가 시도하도록 개선
  - `getCurrentLocationWithStatus()`에 1초 타임아웃 안전 마진을 적용하고 `refresh=..._FALLBACK[gnss=...,net=...,act=...]` 진단 사유 태그로 단계별 실패 원인을 로그에 기록하도록 보강
  - `StatsActivity` 통계 지도 초기 렌더링 지연을 줄이기 위해 행정구역 `LatLng` 변환 및 `PolygonOverlay` 객체 생성을 `Dispatchers.IO` 백그라운드로 이동하고, 현재 표시 레벨(시·군·구) 우선 부착 후 보조 레벨(시·도) 백그라운드 순차 준비 및 스타일 선적용으로 메인 스레드 부하를 개선

### v2.3.3 (2026-11-25)

- **Android 앱 (`MootPrint`)**:
  - `StatsActivity` 요약 카드에 최근 통계 업데이트 시각(`lastAggregatedAt`, KST `yyyy-MM-dd HH:mm`) 표시 추가
  - 방문 상태 범례 카드를 좌하단 `NAVER | OpenStreetMap` 지도 UI 상단에 겹치지 않도록 재배치
  - `상세 목록` 버튼을 눌러 PC 웹 대시보드와 동일하게 상단 고정 선택 지역 상세 정보(순위·코드·관할 시·군·구 진행도·4열 컴팩트 방문 지표), 고정 검색·상태 필터(`전체` / `방문` / `경유` / `미방문`), 하단 단독 스크롤 정렬 순번(`#{num}`) 목록을 조회하고 `위치 보기`로 해당 행정구역에 카메라를 포커스하는 기능 추가 (`RegionStatsListAdapter`, `RegionStatsFormatter`)
- **관리자 웹 (`MootPrint-Admin`)**:
  - `/stats` 선택 지역(시·군·구 / 광역 시·도) 상세 카드에서 위치 아이콘과 행정구역 코드 사이에 정렬 순번(`#{num}`) 표시 추가

### v2.3.2 (2026-11-25)

- **Android 앱 (`MootPrint`)**:
  - 무음 세션 복구 실패 시 로그아웃 없이 복구할 수 있도록 `MainActivity` 선제 재인증(실행당 1회) 및 `StatsActivity` 원탭 **"Google 계정 재인증"** 버튼 추가 (`AuthSessionManager.completeInteractiveV2Login`)
  - 인증 실패 원인 코드 분류(`SILENT_SIGNIN_*`, `V2_LOGIN_HTTP_*` 등) 및 `LocationDiagnosticLogger` `[AUTH]` 진단 로그 기록, `AuthRepository` 레거시 폴백 전 `silentSignIn()` 1회 재시도 추가
  - 사용자 카드 길게 누르기 로그아웃 다이얼로그 추가 및 로그아웃 시 `HybridLocationManager.stopLocationTracking()`(`stopService`) 호출로 위치 추적 체인 즉시 정지
  - v2 세션 복구 및 재접속 완료 직후 미동기화(`isSynced = false`) 위치 기록을 백그라운드에서 즉시 업로드(`flushUnsyncedLocationsAsync`)

### v2.3.1 (2026-11-25)

- **Android 앱 (`MootPrint`)**:
  - 구버전(api/v2 도입 전) 사용자 업데이트 직후 앱 실행(`MainViewModel`) 및 통계 조회(`RegionStatsRepository`) 시 Google `silentSignIn()` 기반 v2 JWT 세션 즉시 자동 발급 및 단일 비행(`recoveryMutex`) 중복 방지 (`AuthSessionManager`, `AuthSessionWorker`)
  - 만료·폐기된 Refresh Token(`SessionRevoked`) 발생 시 1회 자동 재발급 시도 및 실패 시 재로그인 안내 개선

### v2.3.0 / v1.2.2-SNAPSHOT / v1.4.3 (2026-11-24 ~ 2026-11-25)

- **공통 (국내 행정구역 방문 통계 시스템 구축)**:
  - 국내 시·군·구 및 광역(시·도) 단위 `VISITED` / `PASSED` / `NONE` 판정, 정복률, 체류일 및 누적 체류 시간 통계 기능 도입.
- **Android 앱 (MootPrint v2.3.0)**:
  - `StatsActivity` 추가: Naver Map 기반 국내 시·군·구 / 시·도 방문 통계 시각화.
  - 지역 상세 BottomSheet(`dialog_region_detail.xml`) 개선: 도시 코드 제거 후 정렬 순번(`#{num}`) 표시, 둥근 상태 뱃지(`bg_status_badge.xml`) 및 텍스트 가로·세로 중앙 정렬 적용.
  - `MainActivity`: 최신 앱 버전 확인 시 `-release.apk` 파일만 비교하도록 정규식 개선.
- **백엔드 서버 (MootPrint-Server) v1.2.2-SNAPSHOT)**:
  - `RegionSpatialIndex`: Jackson Streaming API(`JsonParser`) 기반 Feature 단위 파싱으로 GeoJSON 로딩 시 힙 메모리 사용량 절감(`OutOfMemoryError` 해결).
  - `RegionStatsBatchService` / `AdminRegionStatsV2Controller`: 수동 집계 비동기 실행(`202 Accepted`) 및 상태 조회 API 추가.
- **관리자 웹 (MootPrint-Admin v1.4.3)**:
  - `/stats` 페이지 및 `RegionStatsMap.tsx` 추가: TopoJSON 경량화 + Naver Map v3 전환.
  - 지역 목록 정렬 기준(`방문 > 경유 > 미방문`, `체류일 > 체류시간 > 코드`) 적용, 목록 내 `#{num}` 순번 표시, 조회 시 최상단 정렬 지역 기본 선택.
  - 수동 집계 비동기 폴링, 직관적 모드 명칭 및 `?` 도움말 팝업, 모바일 헤더 뒤로 가기 버튼 간소화(`<-`) 적용.

### v2.0.1 (2026-11)

- **공통 (Architecture / Data Integrity)**:
  - 해외 타임존 이동 및 오프라인 일괄 전송 시 발생하는 시간 정렬 역전(Interleaving) 현상 해결.
  - 기존 20만 건의 한국 표준시(KST) 데이터에 영향을 주지 않는 하위 호환 구조 확립 (`timezone_offset` `NULL` / 누락 시 `+09:00` 자동 폴백).
- **Android 앱 (MootPrint)**:
  - `TimezoneOffsetUtils` 추가: 측정 시점 오프셋 캡처 및 오프라인 일괄 동기화 시 로컬 기록 시각 보존.
  - Room DB v3 마이그레이션(`MIGRATION_2_3`) 적용 (비파괴 컬럼 추가).
  - 앱 버전 `2.0.1` (`versionCode 6`) 릴리스.
- **백엔드 서버 (MootPrint-Server)**:
  - `Location` 엔티티 및 DTO에 `timezoneOffset` 추가.
  - `LocationTimeHelper`: 단말기 로컬 시각 + 타임존 오프셋 기반 절대 시각(`Instant`) 환산 및 정렬 로직 적용.
  - 버전 `1.0.1-SNAPSHOT` 반영.
- **관리자 웹 (MootPrint-Admin)**:
  - `locationService.ts`: `parseRecordedEpochMs` 기반 절대시간 정렬 및 `(UTC+X)` 타임존 라벨 포맷팅 적용.

### v1.6.1 (이전 안정 버전)

- 하이브리드 위치 추적 시스템 (15분 정시 무조건 + 5분 조건부 이동 기록) 안정화.
- Doze 모드 및 절전 대응을 위한 `TrackingWatchdogWorker` 및 부팅/업데이트 자동 승계 도입.
- 고속 이동 환경(KTX 등) 수집 누락 방지를 위한 위치 캐시 재요청 보완.
- MediaStore 기반 진단 로그(`LocationDiagnosticLogger`) 도입.

---

## 🛠️ 개발 및 실행 안내

### 사전 요구사항

- **Android**: Android Studio Ladybug+, JDK 17+, Android SDK 36
- **Backend**: JDK 17+, MySQL 8.0+
- **Admin**: Node.js 18+, npm

### 프로젝트별 실행 명령

```bash
# Android App (MootPrint)
cd MootPrint && ./gradlew assembleDebug

# Backend Server (MootPrint-Server)
cd MootPrint-Server && ./gradlew bootRun

# Web Admin (MootPrint-Admin)
cd MootPrint-Admin && npm install && npm run build && npm run start
```

### Git 브랜치 및 APK 배포 워크플로우 (`MootPrint`)

- **브랜치 구조 (간소화 Git Flow)**:
  - `main`: 배포 가능한 안정 버전만 유지 (직접 커밋 금지)
  - `develop`: 다음 릴리스를 위한 통합 개발 브랜치
  - `feature/*`, `fix/*`, `docs/*`: `develop`에서 분기해 작업 후 `develop`으로 PR 머지
  - `hotfix/*`: `main`에서 분기해 `main` PR 머지 후 `origin/main`을 `develop`에 동기화
- **PR Assignee / Label 규칙**: `gh pr create` 시 기본 Assignee(`@me`) 및 브랜치별 라벨(`feature/*`→`enhancement`, `fix/*`·`hotfix/*`→`bug`, `docs/*`→`documentation`, `develop -> main` 릴리스→`release`) 자동 적용
- **버전 상승 기준**: `versionName` (`MAJOR.MINOR.PATCH`) 및 배포 시 `versionCode +1` (문서·비릴리스 변경만 반영할 때는 버전 유지)
- **APK 자동 배포 (버전 상승 `main` 머지 시)**: `./gradlew assembleRelease` 빌드 후 Antigravity Google Drive 플러그인(`komogoon@gmail.com` 우선)으로 `MootPrint-배포 파일`(`1lSoTGNKw5Xka73j0nucDjGZJf08k0k51`) 폴더에 `mootprint-<버전>-release.apk` 형식으로 업로드 (문서·비릴리스 머지 시 생략)
