# CountFlow Current State and Baselines

## 상태 기준

이 문서는 2026-11-30 기준 프로젝트 연속성을 위해 작성되었다.

현재 GitHub 저장소에는 문서가 우선 구성되어 있다.

실제 Android source worktree는 별도 로컬/작업 환경에 존재해 왔다.

따라서 아래 current candidate 상태 중 소스 자체를 이 저장소에서 재검증하지 못한 항목은 REPORTED 상태로 취급한다.

## Frozen historical baseline

- F7 PASS
- F8 PASS
- F9 PASS
- F10J PASS
- F10 PASS
- P5 PASS / FINAL CLOSURE COMPLETE
- P6 Sprint 0 PASS
- P6 Sprint 1 PASS
- P6 Sprint 2 PASS / CLOSED
- P6 Sprint 3 PASS / CLOSED

Sprint 3 APK SHA-256:

`C99321F42DFD12ABD8DE2A98B66B3E60367D0F697FEC0B18B6770CE73611A911`

Sprint 3 evidence:

`5042/5042 MATCH`

Manifest SHA-256:

`42058CAF0D3429F6A23CBE7F8B89DC2D24F8446CE5BAA30D67A2093CFFD793C9`

## P6 Sprint 0

Notification / Widget architecture와 commercial design-system foundation을 도입했다.

핵심:

- stable notification identity
- permission state
- WorkManager policy
- widget snapshot boundary
- event-driven update
- shared tokens

## P6 Sprint 1

Production notification core.

핵심:

- durable notification ledger
- Room migration
- stable work identity
- permission adapter
- channels
- worker/recovery/reconciliation
- no INTERNET
- no exact alarm
- no FGS

## P6 Sprint 2

Notification UX & scheduling closure.

핵심:

- global preference와 OS permission 분리
- contextual permission request
- denial/settings recovery
- per-tracker reminder
- edit/cancel/disable
- exactly-once behavior
- Samsung OEM path
- V3 differential performance baseline

## P6 Sprint 3

Widget production closure.

핵심:

- WidgetUpdateCoordinator
- WidgetSnapshotBuilder
- projection source
- Glance dumb renderer
- DataStore instance state
- event-driven unique WorkManager
- Compact/Standard/Expanded
- one-screen configuration
- physical regression
- notification regression
- Samsung launcher E2E
- paired performance
- rollback/evidence closure

## P6 Sprint 4

현재:

`IN PROGRESS / NOT CLOSED`

과거 초기 candidate는 SOL Final Review에서 FAIL했다.

주요 발견:

- paired PRE/CURRENT performance 미실행
- Unified Editor preview 계약 불완전
- movedOut defect
- cross-surface occurrence semantics 불완전
- HolidaySubscription production E2E 불완전
- usability journey 증거 부족
- full physical/accessibility/visual evidence 미봉인
- evidence/rollback 문제
- Spotless failure

후속 remediation에서 여러 source-level 문제는 수정되었다.

## 최신 보고된 UX-C remediation 상태

REPORTED:

- Samsung SM-S948N
- Android 17 / API 37
- Run A: 13/13 PASS
- Run B: 13/13 PASS
- crash 0
- ANR 0
- host unit/lint build success

하지만:

- Gradle connected suite: UTP access denied
- direct equivalent: 150 tests / 20 failures
- paired performance: NOT SEALED
- PRE raw: 15/15
- CURRENT raw: 10/15
- Insights harness route mismatch
- reversed pair not completed
- FINAL_REPORT_ALLOWED = NO

## UI/UX 상태

기존 remediation의 공식 분류:

`targeted commercial UX reconstruction`

유지된 부분:

- navigation shell
- Home/Today/Calendar/Detail IA 일부
- ViewModel/repository boundary
- persistence
- notification infrastructure

재구성된 부분:

- Unified Editor preview
- saved baseline restoration
- requested/effective notification semantics
- holiday policy/source/freshness
- cross-surface occurrence/completion semantics
- accessibility/test semantics

사용자 요구:

이 상태를 최종 UI로 인정하지 않는다.

다음 목표:

`APP_WIDE_FULL_RECONSTRUCTION`

## 현재 release state

- P6 Sprint 4: NOT CLOSED
- Sprint 5: NOT STARTED
- Sprint 5 entry: NOT ALLOWED
- Billing: NOT STARTED
- Ads: NOT STARTED
- PRO: NOT STARTED
- Final report: NOT ALLOWED

## 가격

- Monthly: ₩7,900
- Annual: ₩55,000
- Lifetime: ₩99,000
