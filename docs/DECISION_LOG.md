# CountFlow Decision Log

이 문서는 장기 결정만 기록한다.

세부 구현 history는 chat-history 또는 Sprint 문서에 둔다.

## Product

### D-001 — Standalone alarm 제외

CountFlow는 독립 Alarm 앱이 아니다.

일정과 연결된 reminder/notification만 제공한다.

### D-002 — Pricing frozen

- Monthly PRO ₩7,900
- Annual PRO ₩55,000
- Lifetime PRO ₩99,000

### D-003 — Disruptive ads 금지

interstitial, app-open, full-screen, forced video 광고를 사용하지 않는다.

## Architecture

### D-010 — Layer boundary

`UI → UseCase/Coordinator → Domain → Repository → DataSource`

UI direct DAO, Context in ViewModel, Android type in pure domain을 금지한다.

### D-011 — Shared occurrence semantics

Home, Today, Calendar, Detail, Widget, Notification Preview는 동일 occurrence 의미를 사용한다.

### D-012 — CalendarProjectionHub

Calendar 계산은 UI가 아니라 projection layer에서 수행한다.

### D-013 — Network gate

KASI live networking, Supabase 등은 별도 privacy/security/network gate 전에는 production 연결하지 않는다.

### D-014 — No custom crypto

Backup encryption은 Tink 같은 검증된 라이브러리를 우선한다.

## UI/UX

### D-020 — Functional prototype is not visual baseline

기존 UI는 기능 inventory로만 사용한다.

### D-021 — App-wide full reconstruction required

targeted reconstruction을 최종 완료로 인정하지 않는다.

Home, Today, Calendar, Editor, Detail, Settings, Onboarding, Insights, Widget/Notification presentation까지 재구성한다.

### D-022 — Commercial design synthesis

iOS/macOS, One UI, Windows/Fluent의 장점을 참고하지만 그대로 복제하지 않는다.

### D-023 — Card overload 금지

spacing/typography/alignment를 우선하고 모든 row를 card로 만들지 않는다.

## Development workflow

### D-030 — GPT primary developer

Codex 사용량을 최소화한다.

GPT가 핵심 개발자 역할을 맡는다.

Codex는 local-only execution과 physical-device 작업 중심으로 사용한다.

### D-031 — Same model work merged

같은 모델의 연속 작업은 하나의 통합 Phase로 묶는다.

### D-032 — No intermediate report stop

중간보고를 위해 작업을 멈추지 않는다.

IN PROGRESS이면 현재 모델 범위의 다음 작업을 계속한다.

### D-033 — Implementation and validation separated

특히 Full UI/UX Reconstruction에서는 구현을 먼저 끝내고 final validation을 나중에 수행한다.

## Usage efficiency

### D-040 — Caveman staged adoption

Stage 1부터 측정한다.

효율과 안정성이 확인될 때만 Stage 2 → 3 → 4로 확대한다.

### D-041 — Optimize completed-work cost

단순 토큰 절감률이 아니라 완료된 정확한 작업당 총 사용량을 최적화한다.

## Release

### D-050 — Historical gates are immutable history

후속 candidate failure는 과거 closed baseline을 소급 강등하지 않는다.

### D-051 — No final report before closure

Sprint 4의 implementation, physical, performance, evidence, rollback, final review가 끝나기 전 FINAL_REPORT_ALLOWED=NO를 유지한다.
