# CountFlow App-wide Screen Replacement Matrix

## 목적

이 문서는 실제 source가 연결된 뒤 UI/UX Full Reconstruction을 구현하는 작업 순서를 고정한다.

기존 UI를 visual baseline으로 사용하지 않는다.

상태 값:

- NOT_INSPECTED
- LEGACY
- PARTIAL
- REPLACED
- BLOCKED_BY_SOURCE
- DEFERRED

## 현재 상태

실제 Android source가 이 GitHub 저장소에 없으므로 모든 source-level 상태는 우선 `BLOCKED_BY_SOURCE`다.

보고서만으로 REPLACED를 선언하지 않는다.

| Surface | 기존 구조 처리 | 목표 구조 | Source-level status |
|---|---|---|---|
| App Shell | 기존 shell 자동 보존 금지 | Compact bottom nav / Medium rail / Expanded rail+pane | BLOCKED_BY_SOURCE |
| Home | card stack 제거 | Flow Focus / Needs Attention / Coming Up / Tracker Progress | BLOCKED_BY_SOURCE |
| Today | 단순 목록 제거 | Needs Attention / Now / Later / Completed | BLOCKED_BY_SOURCE |
| Calendar | prototype grid 제거 | semantic calendar + selected-day contextual surface | BLOCKED_BY_SOURCE |
| Unified Editor | 기존 composition 제거 | what → when → recurrence → notification → holiday/exceptions → preview → save | BLOCKED_BY_SOURCE |
| Tracker Detail | long configuration feed 제거 | status / next occurrence / progress / history / insights / focused actions | BLOCKED_BY_SOURCE |
| Settings Root | mixed long page 제거 | root index | BLOCKED_BY_SOURCE |
| Settings Focused | 섹션 혼합 제거 | dedicated focused destinations | BLOCKED_BY_SOURCE |
| Onboarding | long form 제거 | 3-step introduction | BLOCKED_BY_SOURCE |
| Insights | chart dump 방지 | Summary / Trends / Consistency / Forecast / Details | BLOCKED_BY_SOURCE |
| Widget presentation | legacy styling 교체 | shared typography/status/occurrence semantics | BLOCKED_BY_SOURCE |
| Notification preview | 독립 표현 제거 | shared occurrence semantics | BLOCKED_BY_SOURCE |

## 구현 순서

실제 source가 들어오면 다음 순서를 사용한다.

1. Source inventory
2. Design token consolidation
3. App shell/navigation
4. Home
5. Today
6. Calendar
7. Unified Editor
8. Tracker Detail
9. Settings Root
10. Focused Settings
11. Onboarding
12. Insights
13. Widget presentation mapping
14. Notification presentation mapping
15. Legacy route decommission
16. Dead presentation cleanup
17. Minimal compile/smoke
18. Separate validation phase

## 각 Surface의 완료 조건

각 surface는 다음을 모두 만족해야 REPLACED다.

1. production route가 새 screen을 사용한다.
2. 기존 prototype composition이 unreachable 또는 제거되었다.
3. domain/data truth를 재구현하지 않는다.
4. common design tokens를 사용한다.
5. Compact/Medium/Expanded behavior가 정의된다.
6. 200% font에서 구조가 무너지지 않도록 작성한다.
7. Loading/Empty/Error/Stale 상태를 처리한다.
8. accessibility semantics를 코드 구조에 반영한다.
9. surface-local 계산으로 occurrence/holiday truth를 복제하지 않는다.

## Legacy removal 조건

Legacy component는 다음 조건에서만 제거한다.

- replacement production route가 연결됨
- 필요한 기능 parity가 있음
- data/domain dependency가 분리됨
- deep link/return context가 replacement로 이동됨
- 삭제가 persistence/domain behavior를 바꾸지 않음

## 금지

- 기존 screen에 색/간격만 바꾸고 REPLACED 선언
- test tag 추가만 하고 UX reconstruction 선언
- 기존 long screen 위에 새 card를 더 얹는 방식
- Compose UI에서 recurrence/holiday/override 계산 복제
- final validation을 화면별 구현 도중 반복
