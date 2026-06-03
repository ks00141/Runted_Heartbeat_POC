# PoC 개요서

## 1. PoC 이름

Apple Watch 실시간 심박수 측정 App PoC

## 2. 배경

사용자의 현재 심박수를 Apple Watch App에서 측정하고 표시할 수 있는지 검증한다. 향후 러닝, 운동, 건강 모니터링, 피로도 추정, 알림 기능 등으로 확장하려면 먼저 watchOS 환경에서 심박수 데이터를 안정적으로 가져올 수 있는지와 정확도가 어느 수준인지 확인해야 한다.

Apple 공식 문서 기준으로 HealthKit은 심박수 데이터 타입인 `HKQuantityTypeIdentifierHeartRate`를 제공하며, Apple Watch 운동 세션에서는 심박수 샘플을 생성할 수 있다. 따라서 본 PoC는 `watchOS + SwiftUI + HealthKit + HKWorkoutSession` 조합을 우선 후보 기술 스택으로 검증한다.

## 3. 해결하려는 기술 문제

Apple Watch App이 사용자의 현재 심박수를 측정하고 화면에 표시할 수 있는지, 그리고 기준 장비 대비 정확도가 제품화 가능한 수준인지 검증한다.

핵심 기술 문제는 다음과 같다.

- watchOS App에서 HealthKit 권한을 받아 심박수 데이터를 읽을 수 있는가?
- `HKWorkoutSession` 기반으로 비교적 빈번한 심박수 샘플을 수집할 수 있는가?
- Apple Watch 측정값이 기준 장비 또는 Apple 기본 운동 앱 측정값과 비교했을 때 허용 오차 안에 들어오는가?
- 심박수 측정 중 배터리, 권한, 백그라운드 동작, 사용성 측면에서 제품화 리스크가 있는가?

## 4. 검증할 핵심 가정

- 가정 1: Apple Watch App은 HealthKit 권한을 받은 뒤 심박수 데이터를 읽고 화면에 표시할 수 있다.
- 가정 2: 운동 세션을 실행하면 PoC에 필요한 빈도로 심박수 샘플을 수집할 수 있다.
- 가정 3: Apple Watch 측정값은 기준 장비 대비 평균 절대 오차가 허용 기준 이내이다.
- 가정 4: 심박수 측정 기능은 사용자가 이해 가능한 권한 요청과 UI 흐름으로 구현할 수 있다.

## 5. 기대 결과

PoC 종료 시 다음 질문에 답할 수 있어야 한다.

- Apple Watch App으로 현재 심박수를 측정하는 기술 구현이 가능한가?
- 권장 기술 스택은 무엇인가?
- 정확도는 제품화 가능한 수준인가?
- 운동 세션 실행이 필수인지, 일반 HealthKit 쿼리만으로 충분한지 판단할 수 있는가?
- 제품화 전 추가로 해결해야 할 보안, 개인정보, 배터리, App Store 심사 리스크는 무엇인가?

## 6. 의사결정 기준

PoC 결과에 따라 다음 중 하나를 결정한다.

- 제품 개발 진행: 정확도, 권한, 샘플 수집, 사용성 기준을 충족한다.
- 추가 PoC 진행: 구현은 가능하지만 정확도나 샘플링 빈도 검증이 부족하다.
- 다른 기술 방식 검토: HealthKit/WorkoutSession 방식이 목표 사용성에 맞지 않는다.
- 기능 보류: 권한, 배터리, 사용자 경험, 심사 리스크가 크다.
- 기능 중단: 현재 기술 조건에서 목표 정확도 달성이 어렵다.

## 7. 참고한 공식 자료

- Apple Developer Documentation: `HKQuantityTypeIdentifierHeartRate`
- Apple Developer Documentation: `HKWorkoutSession`
- Apple Developer Documentation: Running workout sessions
- Apple Developer Video: Build a workout app for Apple Watch
