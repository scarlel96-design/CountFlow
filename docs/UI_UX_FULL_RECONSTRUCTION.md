# CountFlow App-wide UI/UX Full Reconstruction

## 현재 판정

기존 Sprint 4 UI/UX 작업은 다음으로 분류한다.

- TARGETED_COMMERCIAL_UX_RECONSTRUCTION
- PARTIAL
- APP_WIDE_UI_UX_REPLACEMENT = NOT COMPLETE

과거 candidate는 Editor preview, holiday/notification semantics, cross-surface occurrence semantics, accessibility/test semantics를 크게 개선했다.

하지만 기존 navigation shell과 여러 화면 구조를 유지했고, app-wide visual/structural replacement까지 완료하지 않았다.

따라서 최종 목표는 다음이다.

`UI_UX_CHANGE_TYPE = APP_WIDE_FULL_RECONSTRUCTION`

## 전면 재설계의 의미

전면 재설계는 domain/data/infra를 전부 다시 만드는 것이 아니다.

유지:

- CountEngine
- RecurrenceEngine
- OccurrenceOverride
- Completion truth
- Room
- DataStore
- Repository
- WorkManager
- Notification scheduling
- Widget infrastructure
- CalendarProjection domain
- SpecialDay provider boundary
- 이미 검증된 business rules

교체 또는 대규모 재구성:

- App shell
- Navigation presentation
- Screen hierarchy
- Visual hierarchy
- Interaction flow
- Design system
- Typography
- Spacing
- Color roles
- Component system
- Home
- Today
- Calendar
- Unified Editor
- Tracker Detail
- Settings
- Onboarding
- Insights presentation
- Widget visual mapping
- Notification preview presentation

## 기존 UI 취급

기존 UI는 visual baseline이 아니다.

기존 화면은 FUNCTION INVENTORY로만 사용한다.

자동 보존 금지:

- card stack
- long settings feed
- prototype layout
- 기존 버튼 배치
- 기존 section order
- 기존 spacing
- 기존 grouping
- 기능 개발 순서대로 붙은 화면 구조

## Design Language

CountFlow는 다음 철학을 합성한다.

iOS/macOS:

- content-first
- precision
- craft
- natural motion
- context preservation

One UI:

- glanceability
- one-hand reachability
- viewing and interaction zones
- comfortable information rhythm

Windows / Fluent:

- predictable navigation
- calm geometry
- clear hierarchy
- adaptive organization

어느 플랫폼도 그대로 복제하지 않는다.

CountFlow 고유 모티프:

- cycle
- pulse
- orbit
- sequence
- timeline
- ring
- progress arc
- layer
- rhythm

모티프는 progress, sequence, selection, movement를 설명할 때만 사용한다.

## Visual 금지 규칙

- pink-heavy global surface 금지
- card-per-row 금지
- nested cards 금지
- decorative floating surface 남발 금지
- glassmorphism 남발 금지
- 의미 없는 gradient 금지
- radius 크기만으로 premium 표현 금지
- raw enum/provider/debug revision 노출 금지
- 항상 펼쳐진 holiday/recurrence button grid 금지

Grouping은 먼저 다음으로 해결한다.

- typography
- spacing
- divider
- alignment
- semantic hierarchy

## App-wide IA

Primary destinations:

1. Home
2. Today
3. Calendar
4. Insights

Create는 contextual primary action이다.

Settings는 secondary destination이다.

Contextual routes:

- Tracker Detail
- Occurrence Detail
- Unified Schedule Editor
- focused settings
- History
- Shift
- Memory

## Navigation

Compact:

- 4-item bottom navigation
- Create는 강조된 contextual action
- Settings는 top action
- one-hand reachability 우선

Medium:

- navigation rail
- 동일 destination truth
- Create 강조 action
- Settings rail bottom

Expanded:

- permanent/compact rail
- max-width content
- list/detail 또는 calendar/day multi-pane
- stretched single column 금지

각 primary destination은 자신의 scroll/selection context를 보존한다.

System Back은 transient surface → contextual route → origin 순으로 돌아간다.

Editor 저장 후 origin context를 복원한다.

## Home

기존 summary-card stack을 사용하지 않는다.

첫 hierarchy:

1. current date/context
2. Flow Focus
3. Needs Attention
4. Coming Up
5. Tracker Progress

사용자는 앱 실행 후 수 초 안에 다음을 이해해야 한다.

- 무엇이 중요한가
- 다음 occurrence가 무엇인가
- 지금 할 수 있는 action은 무엇인가

## Today

action-oriented surface다.

순서:

1. Needs Attention
2. Now
3. Later
4. Completed

비어 있는 group은 렌더링하지 않는다.

## Calendar

semantic calendar를 사용한다.

day cell은 필요한 경우 다음 의미를 표현한다.

- today
- selected
- occurrence density
- completion
- holiday
- moved-in
- moved-out
- skipped
- override
- stale/freshness

Compact:

- calendar
- selected-day contextual surface

Medium:

- calendar
- day list

Expanded:

- calendar
- selected day/detail pane

## Unified Schedule Editor

Create와 Edit는 동일 editor/state reducer를 사용한다.

사용 흐름:

`what → when → recurrence → notification → holiday/exceptions if needed → real preview → save`

항상 보이는 핵심:

- Title
- Date/start
- Meaning/type
- Recurrence summary
- Notification summary
- Result Preview
- Save

Progressive disclosure:

- recurrence detail
- notification detail
- holiday policy
- overrides
- advanced options

Preview는 부가 텍스트가 아니다.

사용자가 "이 설정이면 실제로 이렇게 된다"를 저장 전에 확인하는 핵심 feedback surface다.

Preview는 canonical recurrence/holiday/override truth를 사용한다.

UI에서 별도 계산을 만들지 않는다.

## Tracker Detail

기존 long configuration feed를 제거한다.

상단 hierarchy:

- tracker status
- next occurrence
- progress

그 아래:

- history
- insights
- contextual features
- focused edit/actions

설정은 focused page 또는 sheet로 분리한다.

## Settings

Root index + focused pages:

- General
- Appearance
- Notifications
- Calendar & Special Days
- Calendar Connections
- Widgets
- Data & Backup
- Privacy & Security
- Accessibility
- Advanced
- About

Holiday source/subscription과 tracker-specific holiday behavior를 구분한다.

## Onboarding

긴 설정 form을 사용하지 않는다.

기본 3단계:

1. CountFlow가 하는 일 설명
2. 기본 region/calendar context
3. 첫 일정 만들기

고급 holiday/source 옵션은 Settings로 보낸다.

## Insights

top-level destination이다.

단순 chart dump 금지.

Hierarchy:

- Summary
- Key Trends
- Consistency
- Forecast
- Detailed Analysis

## Widget / Notification

기능 infrastructure는 유지한다.

앱과 다음을 통일한다.

- typography
- spacing
- status wording
- occurrence semantics
- date/effective-date meaning
- adjustment explanation
- accent treatment

## Accessibility

설계 단계부터 지원한다.

- 200% font
- non-color semantics
- TalkBack
- minimum 48dp touch target
- keyboard / D-pad where applicable
- motion reduction
- exact date in relative labels
- progress numeric text

## Adaptive

Compact / Medium / Expanded는 별도 layout strategy를 가진다.

단순 width stretch를 금지한다.

## UI 상태

주요 화면은 최소 다음 상태를 설계한다.

- Loading
- Empty
- Content
- Recoverable Error
- Fatal Error
- Permission Denied
- Stale/Unavailable Data

## 구현 우선 정책

현재 Full Reconstruction 동안:

`IMPLEMENTATION_FIRST = TRUE`

무거운 최종 검증은 UI implementation 완료 뒤 별도 validation phase에서 수행한다.

구현 중 허용:

- compile
- type/syntax check
- 필요한 최소 unit test
- route/screen smoke
- state wiring smoke
- formatting correction

구현 중 금지:

- 반복 full connected suite
- paired performance closure
- 대규모 evidence capture
- final accessibility matrix
- release rollback closure
- Sprint final report

## 완료 기준

다음이 모두 production route에 연결되어야 한다.

- App Shell / Navigation
- Home
- Today
- Calendar
- Unified Editor
- Tracker Detail
- Settings Root
- focused Settings
- Onboarding
- Insights
- Widget visual mapping
- Notification preview mapping

Legacy prototype composition이 주요 route의 visual/structural baseline으로 남아 있으면 FAIL이다.
