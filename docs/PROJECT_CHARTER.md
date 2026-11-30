# CountFlow Project Charter

## 제품 목적

CountFlow는 일정, 반복 발생, 완료 기록, 달력 의미, 진행 상태를 하나의 일관된 경험으로 보여주는 Android 중심 제품이다.

사용자가 별도의 구현 개념을 번역하지 않고 다음 질문에 답할 수 있어야 한다.

1. 지금 무엇이 중요한가?
2. 다음 발생은 언제인가?
3. 날짜 또는 횟수가 왜 바뀌었는가?
4. 지금 무엇을 할 수 있는가?

## 주요 기능 영역

- D-Day 및 날짜 기반 카운트
- 반복 일정과 발생 회차
- 완료, 건너뜀, 이동, override
- 일정별 알림
- Home / Today / Calendar / Detail
- Widgets
- 통계와 Insights
- Holiday / SpecialDay
- Calendar Lens
- Shift
- Memory
- 장래 Pay Estimate
- 장래 Cloud Sync

## 명시적 제외

독립적인 전체 Alarm 앱 기능은 CountFlow 범위에서 제외한다.

CountFlow는 일정과 연결된 reminder/notification만 제공한다.

사용자는 별도 Alarm 프로젝트를 보유한다.

## 상용화 가격 정책

다음 가격은 동결된 제품 정책이다.

- Monthly PRO: ₩7,900
- Annual PRO: ₩55,000
- Lifetime PRO: ₩99,000

현재 상태:

- Billing: NOT STARTED
- Ads: NOT STARTED
- PRO entitlement commercial implementation: NOT STARTED

향후 광고를 도입하더라도 다음을 금지한다.

- interstitial
- app-open
- full-screen
- forced video

FREE surface에 통합된 비방해형 광고만 검토한다.

알림, 위젯, 설정 핵심 흐름을 광고로 방해하지 않는다.

## 플랫폼 및 기술 방향

기준 기술:

- Kotlin / KMP pure core
- Jetpack Compose
- Material 3 Adaptive
- Navigation Compose
- StateFlow
- Room
- Proto DataStore
- WorkManager
- Glance
- minSdk 26
- targetSdk 36 기준 계약

버전은 실제 구현 시 최신 dependency graph와 호환성을 재검증한다.

## 품질 우선순위

1. 데이터와 도메인 정확성
2. 사용자 의미 일관성
3. 저장/복구 안정성
4. 접근성
5. 성능
6. 상용 UI/UX 완성도
7. 개발 효율

테스트를 통과시키기 위해 제품 의미를 약화하지 않는다.

## 제품 경험 원칙

- Content first
- Calm precision
- Context preserved
- Reachable action
- Progressive disclosure
- Explainable truth
- Same meaning everywhere

Home, Today, Calendar, Detail, Widget, Notification은 동일 occurrence 의미를 사용한다.
