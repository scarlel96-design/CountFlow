# CountFlow Architecture

## 계층 계약

기본 흐름:

`UI → UseCase/Coordinator → Domain → Repository → DataSource`

금지:

- UI에서 DAO 직접 호출
- ViewModel에 Android Context 주입
- pure domain에 Android 타입 유입
- UI가 recurrence/holiday/override 계산을 독자적으로 재구현

## Domain

핵심 도메인은 Android 독립적이어야 한다.

주요 개념:

- Tracker
- TrackerOccurrence
- Completion
- Recurrence
- OccurrenceOverride
- HolidayPolicy
- SpecialDay
- ShiftOccurrence
- OccurrencePresentation
- CalendarDayProjection

## Occurrence 의미 단일화

한 occurrence의 의미를 surface마다 따로 계산하지 않는다.

공통 presentation semantics는 최소 다음을 표현한다.

- occurrence identity
- tracker identity
- title
- scheduled date/time
- effective date/time
- completion/state
- adjustment
- adjustment reason
- related SpecialDay
- relative label
- freshness
- accessibility summary

Home, Today, Calendar, Detail, Widget, Notification Preview가 같은 의미를 사용한다.

## Calendar Projection

장기 구조:

`TrackerOccurrence`
`ShiftOccurrence`
`SpecialDay`
`ExternalEvent`

→ `CalendarProjectionHub`

→ `CalendarDayProjection`

→ Calendar UI / Today / Widget / Notification / Insights

Sprint 4 production 범위의 핵심은 TrackerOccurrence + SpecialDay다.

Shift는 후속 통합 대상으로 유지한다.

ExternalEvent와 ICS는 미래 계약으로 둔다.

## CalendarProjectionHub 주의점

moved occurrence는 effective day의 moved-in과 scheduled day의 moved-out을 모두 표현해야 한다.

effectiveDate만으로 grouping하면 scheduled day의 moved-out이 사라질 수 있다.

이 결함은 과거 Sprint 4 review에서 실제로 발견되었으므로 회귀 방지 대상이다.

## Holiday / SpecialDay

Provider 후보:

- Korea official: KASI
- Worldwide: Jollyday
- future ICS: iCal4j
- user special days: CountFlow

HolidaySubscription은 설정 데이터다.

최소 개념:

- country ISO 3166-1
- optional subdivision ISO 3166-2
- category toggles
- enabled
- display/style
- source version

derived cache나 projection row 자체를 sync truth로 취급하지 않는다.

KASI live networking은 privacy/security/network gate 전에는 추가하지 않는다.

INTERNET permission도 같은 gate 전에는 추가하지 않는다.

## Kizitonwose / Jollyday

Kizitonwose는 calendar mechanics adapter 후보일 뿐이다.

앱 전체 Compose 버전을 강제로 내리거나 dependency graph를 왜곡해서 도입하지 않는다.

Jollyday는 SpecialDayProvider 뒤의 후보 구현이다.

Android runtime, desugaring, R8, APK/DEX size, startup, accuracy, license를 검증한 후 도입한다.

## Persistence

- Room은 runtime structured data truth
- DataStore는 settings/state
- WorkManager는 OS-friendly background scheduling
- destructive Room migration 금지
- migration은 명시적으로 검증

과거 notification ledger 전환 후 Room v8 계약이 존재한다.

실제 현재 schema는 소스 확인 후 기록한다.

## Notification

원칙:

- stable delivery key
- fixed channels
- durable notification ledger
- WorkManager scheduling
- max retry policy
- boot/clock/timezone/locale/package recovery
- reconciliation
- permission state와 app preference 분리
- exact tracker/occurrence deep link
- no free text logic inside worker

기본적으로 exact alarm, foreground service, polling을 사용하지 않는다.

## Widget

기본 흐름:

`data → repository → use case → WidgetSnapshot → Glance`

Glance renderer는 계산을 하지 않는 dumb renderer로 유지한다.

업데이트는 event-driven으로 한다.

분 단위 polling, periodic abuse, exact alarm, FGS는 사용하지 않는다.

privacy-hidden 상태는 materialization 전에 차단한다.

## Shift

장기 구조:

`ShiftTemplate + RotationPattern + AnchorDate + ShiftOverride → ShiftOccurrence`

미래 projection을 bounded cache로 만든다.

## Pay Estimate

장래 구조:

`PayProfile + PayRuleSet + ShiftOccurrence → temporal segmentation → PayEstimateEngine → gross breakdown`

금액은 fixed/integer money를 사용한다.

대한민국 급여 규칙을 나중에 추가하더라도 법적 payroll 확정치가 아니라 estimate로 명확히 표시한다.

## Cloud Sync

후보:

- Supabase
- supabase-kt

원칙:

- local-first
- Room remains runtime truth
- revision
- mutation id
- tombstone
- outbox

network/privacy/security gate 전에는 연결하지 않는다.

## Encryption

백업 암호화 후보는 Tink다.

custom cryptography는 구현하지 않는다.
