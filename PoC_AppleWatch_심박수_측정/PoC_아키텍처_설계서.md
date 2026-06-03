# PoC 아키텍처 설계서

## 1. 전체 구조

```text
Apple Watch 사용자
  -> watchOS App
  -> HealthKit 권한 확인
  -> HKWorkoutSession 시작
  -> Heart Rate Sample 수집
  -> 최신 bpm 화면 표시
  -> 로컬 로그 저장
  -> 기준 장비 데이터와 비교 분석
```

## 2. 주요 컴포넌트

| 컴포넌트 | 역할 |
|---|---|
| Watch UI | 측정 시작/중지 버튼, 현재 심박수 표시, 오류 상태 표시 |
| Health Permission Manager | HealthKit 사용 가능 여부 확인, 심박수 읽기 권한 요청 |
| Workout Session Manager | `HKWorkoutSession` 생성, 시작, 중지, 오류 처리 |
| Heart Rate Collector | HealthKit에서 심박수 샘플 수집 및 최신값 갱신 |
| Measurement Logger | timestamp, bpm, session state, error state 로컬 저장 |
| Accuracy Analyzer | PoC 종료 후 기준 장비 데이터와 비교 |

## 3. 데이터 흐름

1. 사용자가 Watch App을 실행한다.
2. 앱이 HealthKit 사용 가능 여부와 권한 상태를 확인한다.
3. 권한이 없으면 심박수 읽기 권한을 요청한다.
4. 사용자가 측정 시작을 누른다.
5. 앱이 workout session을 시작한다.
6. 앱이 심박수 샘플을 수집한다.
7. 최신 심박수를 bpm 단위로 화면에 표시한다.
8. 각 샘플을 로컬 로그에 저장한다.
9. 사용자가 측정을 종료한다.
10. 수집 로그를 기준 장비 로그와 비교한다.

## 4. 데이터 모델

| 필드 | 타입 | 설명 |
|---|---|---|
| testUserId | String | 익명 테스트 사용자 ID |
| sessionId | String | 측정 세션 ID |
| timestamp | DateTime | 샘플 발생 또는 수집 시각 |
| heartRateBpm | Double | 심박수 bpm |
| source | String | Apple Watch/HealthKit |
| scenario | String | rest/walk/run |
| workoutState | String | running/stopped/error |
| errorCode | String? | 오류 발생 시 코드 |

## 5. 외부 의존성

- Apple Watch 실기기
- iPhone 실기기
- Xcode
- watchOS SDK
- HealthKit
- 기준 심박 측정 장비

## 6. 보안 고려사항

- HealthKit 권한 요청 문구를 명확히 작성한다.
- 심박수 데이터는 건강 정보이므로 PoC 단계에서는 외부 서버로 전송하지 않는다.
- 로그에는 이름, 전화번호, 이메일 등 직접 식별자를 저장하지 않는다.
- 테스트 사용자 ID는 익명 값으로 관리한다.
- 결과 공유 시 개인별 원본 데이터 대신 집계 지표를 우선 사용한다.

## 7. 오류 처리

| 오류 상황 | 처리 방식 |
|---|---|
| HealthKit 사용 불가 | 측정 불가 메시지 표시 |
| 권한 거부 | 설정 안내 및 재시도 방법 표시 |
| workout session 시작 실패 | 오류 로그 저장 및 사용자 안내 |
| 심박수 샘플 없음 | 측정 대기 상태 표시 |
| Watch 착용 상태 불량 | 착용 상태 확인 안내 |
| 세션 중단 | 중단 사유 로그 저장 |
