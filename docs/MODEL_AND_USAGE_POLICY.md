# CountFlow Model and Usage Efficiency Policy

## 목표

사용량 최소화 자체가 목적이 아니다.

목표:

`정확한 작업 1건을 완료하는 데 필요한 총 사용량 최소화`

재작업이 늘면 토큰 절감은 실패다.

## GPT 중심 운영

기본값:

GPT 직접 개발

Codex는 다음 경우에만 사용한다.

- local-only execution
- physical device
- ADB
- local Gradle/IDE environment
- 실제 performance capture
- GPT가 접근할 수 없는 로컬 자산

Codex에 전체 프로젝트를 다시 설명하지 않는다.

필요한 파일, 명령, acceptance criteria만 전달한다.

## 모델 분업

### SOL High

사용:

- architecture
- deep root-cause
- app-wide IA/UX
- security/sync/performance method decisions
- dangerous migration
- structural final review

### Terra High

사용:

- 설계가 동결된 일반 구현
- feature wiring
- Room/DataStore/Glance integration
- tests
- ordinary bug fixes
- refactor

구조적 문제가 나타나면:

`COMPLEXITY_ESCALATION_SOL_REQUIRED`

### Luna XHigh

사용:

- repetitive validation
- build/test matrix
- lint/detekt/Spotless
- evidence/hash/manifest
- rollback verification
- 단순 corrections

Luna는 architecture/UX/threshold를 바꾸지 않는다.

## 동일 모델 통합 규칙

SOL → SOL, Terra → Terra, Luna → Luna 연속 작업은 하나의 Phase로 합친다.

모델이 실제로 바뀔 때만 handoff한다.

## Caveman 단계적 도입

현재 기본 시작점:

`CAVEMAN_ADOPTION_STAGE = 1`

### Stage 1 — Observe / baseline

- aggressive compression 없음
- critical context lossless
- 반복 로그와 컨텍스트 비용 관찰
- 작업 품질 기준선 확보

### Stage 2 — Low-risk compression

우선 대상:

- 반복 Gradle 출력
- terminal output
- 큰 JSON/XML 결과
- 중복 성공 로그
- 오래된 session history 중 현재 Phase와 무관한 부분

원문 유지:

- current directive
- architecture/UX contract
- ACTIVE_WORK_STATE
- 핵심 수정 코드
- 중요한 diff
- root-cause stack trace
- migration/security decision
- final evidence/rollback decision

### Stage 3 — Efficiency comparison

측정:

- 총 사용량
- 작업 완료율
- 재시도
- 잘못된 수정
- regression
- context recovery 횟수
- 작업시간
- model escalation 횟수

토큰이 줄어도 재작업이 늘면 실패다.

### Stage 4 — Verified expansion

Stage 3 결과가 안정적일 때만:

- larger history compression
- 반복 코드 context
- large diff summary
- repository search result compression

을 제한적으로 확대한다.

## Stage 승격 조건

Stage 1 → 2:

반복 로그/컨텍스트가 실제 사용량 병목으로 확인된다.

Stage 2 → 3:

저위험 압축에서 오류/재작업 증가가 없다.

Stage 3 → 4:

여러 실제 작업에서 총 사용량 절감이 재현되고 품질 저하가 없다.

문제가 생기면 이전 Stage로 rollback한다.

## Context 효율

- 전체 repo를 매번 다시 읽지 않는다.
- 현재 작업 관련 파일부터 읽는다.
- immutable evidence는 필요할 때만 읽는다.
- 긴 로그는 error/warning/relevant context 우선.
- 같은 설계 설명을 반복 생성하지 않는다.
- final report는 모든 관련 Gate가 끝난 후 한 번 만든다.
