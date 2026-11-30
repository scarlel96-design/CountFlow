# CountFlow Context Bootstrap Protocol

## 목적

이 문서는 새 세션이 저장된 ChatGPT 메모리나 과거 대화 기억 없이 CountFlow 작업을 복구하기 위한 시작점이다.

## 시작 절차

1. `docs/README.md`를 읽는다.
2. `docs/ACTIVE_WORK_STATE.md`를 읽는다.
3. 현재 작업과 관련된 설계 문서를 읽는다.
4. 현재 소스와 문서가 일치하는지 확인한다.
5. 과거 PASS/FAIL을 임의로 재해석하지 않는다.
6. 남은 첫 실행 가능 작업부터 시작한다.

## 상태 복구 규칙

다음 정보를 반드시 구분한다.

- HISTORICAL CLOSED BASELINE
- CURRENT CANDIDATE
- CURRENT PHASE
- VERIFIED RESULT
- REPORTED BUT NOT REVERIFIED RESULT
- DEFERRED WORK
- BLOCKER
- NEXT EXECUTABLE WORK

"이전 세션에서 그렇게 말했다"는 이유만으로 상태를 확정하지 않는다.

## 상태 충돌 처리

문서 간 충돌이 있으면 다음 순서를 적용한다.

1. 가장 최근 사용자 지시
2. ACTIVE_WORK_STATE
3. 가장 최근 승인된 contract/handoff
4. 최신 실제 검증 결과
5. 과거 보고서

예를 들어 Sprint 4 후보의 성능 실패는 이미 닫힌 Sprint 3 또는 이전 F10/F10J/P5를 소급 강등하지 않는다.

## 원본 자료 사용

원본 설계 계약, 검증 보고서, 채팅 기록이 저장소에 존재하면 요약보다 원본을 우선 읽는다.

요약에 없는 사항을 추측해서 추가하지 않는다.

## 작업 재개 시 금지

- 전체 프로젝트를 처음부터 다시 설계하지 않는다.
- 완료된 작업을 이유 없이 재구현하지 않는다.
- dirty worktree를 초기화하지 않는다.
- `git reset`, `git clean`, 대량 checkout/delete를 사용하지 않는다.
- 기존 시험을 약화하거나 삭제해서 PASS를 만들지 않는다.
- 사용자가 요청하지 않은 main 병합을 하지 않는다.

## 강제 턴 중단 복구

실행 환경이 턴을 강제로 끝내면 Phase 완료로 간주하지 않는다.

다음 실행에서:

1. ACTIVE_WORK_STATE를 읽는다.
2. CURRENT_WORK_ITEM과 NEXT_EXECUTABLE_ITEM을 확인한다.
3. 긴 recap을 만들지 않는다.
4. 바로 작업을 계속한다.

## 완료 판정

도구 실행 종료, 파일 수정 완료, build 성공, 부분 test PASS는 Phase 완료가 아니다.

현재 모델의 통합 범위가 모두 완료되었을 때만 정상 handoff를 생성한다.
