# CountFlow Documentation Index

이 디렉터리는 CountFlow를 대화 메모리 없이도 계속 개발할 수 있도록 유지하는 공식 프로젝트 문서 집합이다.

## 읽기 순서

새 GPT, Codex, Work 세션 또는 다른 개발자는 다음 순서로 읽는다.

1. `CONTEXT_BOOTSTRAP.md`
2. `ACTIVE_WORK_STATE.md`
3. `PROJECT_CHARTER.md`
4. `ARCHITECTURE.md`
5. `UI_UX_FULL_RECONSTRUCTION.md`
6. `DEVELOPMENT_OPERATING_PROTOCOL.md`
7. `MODEL_AND_USAGE_POLICY.md`
8. `VALIDATION_AND_RELEASE_GATES.md`
9. `STATE_AND_BASELINES.md`
10. `DECISION_LOG.md`
11. 필요할 때 `chat-history/`의 원본 대화 기록

## 문서 권위 우선순위

충돌이 있으면 다음 순서를 사용한다.

1. 사용자의 가장 최근 명시적 지시
2. `ACTIVE_WORK_STATE.md`
3. 가장 최근 날짜의 승인된 설계/결정 문서
4. 이 디렉터리의 현재 운영 문서
5. 과거 Sprint/Phase 보고서
6. 채팅 메모리 또는 모델 기억

과거 보고서는 역사적 증거다. 최신 상태를 자동으로 덮어쓰지 않는다.

## 기본 원칙

- 메모리에 의존하지 않는다.
- 확인되지 않은 상태를 PASS로 승격하지 않는다.
- 역사적으로 닫힌 Gate를 후속 후보 실패 때문에 소급 강등하지 않는다.
- 구현과 최종 검증을 분리한다.
- 동일 모델의 연속 작업은 하나의 통합 Phase로 실행한다.
- 중간보고를 위해 작업을 중단하지 않는다.
- 현재 제품 UI는 기능 목록이 아니라 상용 제품 경험을 기준으로 재구성한다.
- GPT를 기본 핵심 개발자로 사용하고 Codex 사용량은 최소화한다.

## 현재 최상위 상태

- P6 Sprint 4: IN PROGRESS / NOT CLOSED
- App-wide UI/UX Full Reconstruction: REQUIRED
- 기존 targeted commercial UX reconstruction: PARTIAL, 최종 목표 아님
- Final report: NOT ALLOWED
- Sprint 5 entry: NOT ALLOWED
- Billing / Ads / PRO: NOT STARTED
