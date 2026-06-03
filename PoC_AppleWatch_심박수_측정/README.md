# Apple Watch 심박수 측정 App PoC 문서 패키지

이 폴더는 “현재 사용자의 심박수를 측정할 수 있는 Apple Watch App”의 기술 구현 가능성과 정확도를 검증하기 위한 PoC 문서 패키지입니다.

## 문서 목록

| 문서 | 목적 |
|---|---|
| `PoC_개요서.md` | PoC 목적, 핵심 가정, 의사결정 기준 정리 |
| `문제_정의서.md` | 해결하려는 기술 문제와 불확실성 정의 |
| `PoC_범위_정의서.md` | 구현 범위, 제외 범위, 테스트 환경 정리 |
| `PoC_성공_실패_기준.md` | 정확도 중심의 성공/실패 기준 정의 |
| `기술_검토서.md` | watchOS/SwiftUI/HealthKit/HKWorkoutSession 검토 |
| `PoC_아키텍처_설계서.md` | PoC 구성 요소와 데이터 흐름 |
| `PoC_실험_계획서.md` | 기준 장비 대비 정확도 실험 설계 |
| `PoC_리스크_관리.md` | 기술, 데이터, 보안, 정책 리스크 관리 |
| `PoC_개발_작업_목록.md` | 1~2주 개발 및 검증 작업 목록 |
| `PoC_결과_보고서.md` | PoC 실행 후 결과 기록 템플릿 |
| `제품화_전환_판단서.md` | 제품 개발/MVP/추가 PoC 전환 판단 |

## 핵심 기술 가정

- Apple Watch App에서 HealthKit 권한을 받아 심박수 데이터를 읽을 수 있다.
- `HKWorkoutSession`을 사용하면 PoC에 필요한 심박수 샘플을 수집할 수 있다.
- 기준 장비 대비 평균 절대 오차가 허용 기준 이내면 MVP 단계로 넘어갈 수 있다.

## 참고한 공식 자료

- Apple Developer Documentation: `HKQuantityTypeIdentifierHeartRate`
- Apple Developer Documentation: `HKWorkoutSession`
- Apple Developer Documentation: Running workout sessions
- Apple Developer Video: Build a workout app for Apple Watch
