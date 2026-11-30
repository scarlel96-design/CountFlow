# CountFlow Source Integration Gate

## 현재 차단 상태

GitHub `scarlel96-design/CountFlow`의 현재 root에는 `docs/`만 존재한다.

현재 branch 검색 결과는 `main`과 GPT 작업 branch뿐이며, production Android/Kotlin source는 확인되지 않았다.

ChatGPT file/library 검색에서도 source archive 또는 다음 실제 source 파일은 확인되지 않았다.

- MainActivity.kt
- UnifiedScheduleEditor.kt
- AppViewModel.kt
- build.gradle(.kts)
- app/src/main
- shared/core

따라서 기존 로컬 제품을 추측해서 새로 생성하지 않는다.

## 왜 새 프로젝트를 임의 생성하지 않는가

과거 보고서에 따르면 실제 CountFlow에는 다음이 존재했다.

- KMP shared core
- Room schema/migrations
- DataStore
- WorkManager
- Glance
- notification ledger
- holiday/calendar/shift/memory/insights
- Android instrumentation
- 기존 P6 Sprint 0–4 작업

빈 GitHub 저장소에 새 Android 프로젝트를 생성하면 해당 구현과 별도 계보가 생길 수 있다.

이는 데이터 모델, migration, applicationId, test contract, source baseline을 깨뜨릴 위험이 있다.

## Source가 연결되면 수행할 첫 작업

1. repository root inventory
2. Gradle/module inventory
3. applicationId/package 확인
4. current Room schema 확인
5. current navigation graph 확인
6. production screen inventory
7. current design token inventory
8. legacy UI usage search
9. current tests/evidence harness mapping
10. App-wide replacement matrix 갱신

## Source 수용 방식

다음 중 하나면 충분하다.

- 실제 source tree를 이 GitHub repository에 push
- source archive를 대화에 upload
- 접근 가능한 Library file로 제공
- 연결된 source repository URL 제공

## Source 수용 후 보호 규칙

- 기존 source를 초기화하지 않는다.
- dirty changes를 삭제하지 않는다.
- 기존 migration을 재작성하지 않는다.
- 기존 tests를 약화하지 않는다.
- main에 직접 대규모 UI 구현을 하지 않는다.
- GPT work branch에서 구현한다.
- 실제 source baseline을 기록한 뒤 수정한다.

## 현재 판단

`SOURCE_INTEGRATION_GATE = BLOCKED_BY_SOURCE_AVAILABILITY`

이 상태는 사용자 승인 부족이 아니다.

실제 product source bytes가 현재 도구에서 접근 불가능하다는 기술적 차단이다.
