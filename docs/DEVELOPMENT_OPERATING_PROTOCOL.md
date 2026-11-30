# CountFlow Development Operating Protocol

## 기본 역할

GPT는 기본 핵심 개발자다.

GPT가 우선 담당한다.

- architecture
- product design
- implementation
- refactor
- bug analysis
- test design
- security review
- performance analysis
- CI review
- documentation
- code review
- regression analysis

Codex는 최소 사용한다.

Codex가 필요한 대표 상황:

- 사용자 PC 로컬 환경에서만 재현 가능
- Android Studio/Gradle local-only 문제
- ADB/physical device 실행
- 실제 local performance capture
- 로컬 파일/환경과 강하게 결합된 대규모 실행

## Dirty worktree 보호

다음 명령 또는 동등 동작을 임의 실행하지 않는다.

- git reset
- git clean
- mass checkout
- mass delete
- 사용자 변경사항 덮어쓰기

사용자 명시 요청 없이 main에 병합하지 않는다.

사용자 명시 요청 없이 commit하지 않는다.

문서 저장소처럼 사용자가 직접 저장을 요청한 경우는 예외다.

## 구현과 검증 분리

기능 구현 중 매 작업마다 full validation을 반복하지 않는다.

Implementation phase:

- compile
- smoke
- 최소 필요한 regression

Validation phase:

- full host gate
- connected suite
- physical UX
- visual/accessibility matrix
- performance
- evidence
- rollback

## 동일 모델 작업 통합

같은 모델이 연속해서 담당하는 작업은 하나의 모델 Phase로 묶는다.

예:

Terra implementation
+
Terra legacy cleanup
+
Terra refactor
+
Terra minimal host smoke

= ONE TERRA PHASE

Section 완료를 모델 handoff로 취급하지 않는다.

같은 모델을 다시 선택하라고 요구하지 않는다.

## 중간보고 절대 금지

현재 모델의 통합 Phase가 완료되기 전 사용자-facing 중간보고를 만들지 않는다.

금지:

- Current / Result / Next
- 부분 완료 목록
- 부분 PASS 보고
- checkpoint summary
- evidence path 보고
- "계속 진행하겠다"라고 말하고 종료
- IN PROGRESS 상태에서 turn 종료를 정상 완료처럼 처리

핵심:

`TOOL_COMPLETION != TURN_COMPLETION`

`WORK_ITEM_COMPLETION != TURN_COMPLETION`

`BUILD_SUCCESS != TURN_COMPLETION`

도구가 끝나면 다음 작업을 선택한다.

## 유효한 정상 종료

정상 종료는 다음만 허용한다.

- CURRENT MODEL PHASE COMPLETE
- STRUCTURAL ESCALATION REQUIRED
- USER PHYSICAL ACTION REQUIRED
- SAFETY BLOCKED
- execution environment hard-stop

일반 compile/test 오류는 blocker가 아니다.

## Phase termination state machine

`PHASE_RUNNING`
→ `SELECT_WORK`
→ `EXECUTE`
→ `RECORD_RESULT`
→ `CHECK_PHASE_TERMINAL`

FALSE:
→ `SELECT_WORK`

TRUE:
→ `PHASE_COMPLETE`
→ terminal response

금지 상태:

`TOOL_FINISHED → STATUS_REPORT → STOP`

## ACTIVE_WORK_STATE

강제 turn 종료에 대비해 `ACTIVE_WORK_STATE.md`를 작게 유지한다.

포함:

- CURRENT_MODEL
- CURRENT_UNIFIED_PHASE
- LAST_COMPLETED_ATOMIC_ITEM
- CURRENT_WORK_ITEM
- NEXT_EXECUTABLE_ITEM
- COMPLETED_MAJOR_SURFACES
- REMAINING_MAJOR_SURFACES
- KNOWN_BLOCKERS
- BUILDABLE_STATE
- FINAL_VALIDATION_STATUS
- NEXT_MODEL_BOUNDARY

긴 history 또는 로그를 넣지 않는다.

## 강제 턴 종료 복구

환경이 강제로 turn을 끝내면 Phase COMPLETE를 선언하지 않는다.

다음 실행:

1. ACTIVE_WORK_STATE 읽기
2. 필요한 contract 읽기
3. current source 확인
4. next executable item 수행

긴 recap은 만들지 않는다.

## 테스트 원칙

- 기존 시험을 약화하지 않는다.
- 실패를 숨기지 않는다.
- fixture failure와 product failure를 구분한다.
- isolated PASS를 full-suite PASS로 승격하지 않는다.
- 환경 실패를 product regression으로 오인하지 않는다.
- 반대로 환경 실패를 이유로 미실행 검증을 PASS 처리하지 않는다.

## 보고 원칙

최종 보고는 실제 증거가 있는 결과만 기록한다.

다음을 구분한다.

- VERIFIED
- REPORTED
- NOT RUN
- BLOCKED
- DEFERRED
- HISTORICAL

확인되지 않은 사항은 추측하지 않는다.
