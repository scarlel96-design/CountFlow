# CountFlow Validation and Release Gates

## 기본 원칙

구현 중 검증을 과도하게 반복하지 않는다.

UI/UX Full Reconstruction이 완료된 후 본격 validation을 수행한다.

## 역사적 기준선

다음 Gate는 과거 공식 상태에서 닫힌 기준선으로 취급한다.

- F7: PASS
- F8: PASS
- F9: PASS
- F10J: PASS
- F10: PASS
- P5: PASS / FINAL CLOSURE COMPLETE
- P6 Sprint 0: PASS
- P6 Sprint 1: PASS
- P6 Sprint 2: PASS / CLOSED
- P6 Sprint 3: PASS / CLOSED

후속 Sprint 4 candidate 실패는 위 닫힌 기준선을 소급 강등하지 않는다.

## 현재 Sprint 4

- P6 Sprint 4: IN PROGRESS / NOT CLOSED
- Sprint 5 entry: NOT ALLOWED
- FINAL_REPORT_ALLOWED: NO

## Full Reconstruction 이후 검증 순서

1. Host gate
2. Full connected suite
3. Physical UX journey
4. Light/Dark
5. 200% font
6. Compact/Medium/Expanded
7. TalkBack / non-color semantics / touch targets
8. Widget
9. Notification
10. process recreation/death
11. performance
12. paired differential performance
13. evidence integrity
14. rollback
15. SOL final review

## Host gate

기본적으로 다음을 포함한다.

- core tests
- Android host tests
- Kotlin compile
- AndroidTest compile
- unit/integration tests
- Lint
- Detekt
- Spotless
- architecture/security static checks

구체적인 task 이름은 현재 Gradle 구조를 확인해서 사용한다.

## Connected suite

Gradle UTP 실패와 test-level failure를 구분한다.

UTP runner가 시작되지 못한 경우:

- 제품 PASS 아님
- 제품 FAIL로 단순 변환하지 않음
- direct equivalent를 별도 증거로 사용할 수 있음
- full connected gate는 NOT SEALED 유지

## Physical UX

기능 smoke와 stateful journey proof를 구분한다.

주요 journey는 최소 다음을 확인한다.

- 초기 상태
- 사용자 action
- reducer/state event
- persistence
- presentation result
- final route
- cross-surface semantic equality

태그 존재만으로 usability PASS 처리하지 않는다.

## Accessibility

최종 matrix:

- Light
- Dark
- font 100%
- font 200%
- Compact
- Medium
- Expanded
- TalkBack
- non-color status
- 48dp touch target
- keyboard/D-pad where applicable
- motion reduction

## Performance 기준

기준 방법:

`COUNTFlow_PHYSICAL_DIFFERENTIAL_V3_RAW_GFXINFO`

동일 기기/펌웨어/harness에서:

- Home
- Calendar
- Insights
- 각 5 independent windows
- window당 최소 60 frames

필수 pair order:

1. PRE → CURRENT
2. CURRENT → PRE

Guardrail:

- P50 CURRENT <= PRE × 1.20
- P95 CURRENT <= PRE × 1.15

둘 다 통과해야 한다.

CURRENT-only 또는 PRE-only 결과를 paired PASS로 승격하지 않는다.

## Sprint 3 frozen baseline

Sprint 3 APK SHA-256:

`C99321F42DFD12ABD8DE2A98B66B3E60367D0F697FEC0B18B6770CE73611A911`

Sprint 3 evidence:

`5042/5042 MATCH`

Evidence manifest SHA-256:

`42058CAF0D3429F6A23CBE7F8B89DC2D24F8446CE5BAA30D67A2093CFFD793C9`

## Evidence

최종 evidence audit는 최소 다음을 명시한다.

- missing
- mismatch
- unlisted
- rawSerial
- staleEmulatorAlias
- temporary scripts

원본 physical evidence와 sanitized review/release evidence를 구분할 수 있다.

원본 증거를 사후 수정해서 깨끗하게 보이게 만들지 않는다.

## Rollback

최종 rollback 검증은 별도 copy에서 수행한다.

목표:

- baseline exact restoration
- closed baseline behavior restoration
- current candidate working tree 보존

개별 파일 복사만으로 전체 Sprint rollback을 증명했다고 주장하지 않는다.

## Final Review

SOL final review 전에는:

- Sprint 4 PASS
- F10/F10J/P5 promotion
- Sprint 5 entry
- final report

를 승인하지 않는다.

최종 review는 구현 범위, 실제 physical evidence, performance, accessibility, evidence integrity, rollback을 함께 본다.
