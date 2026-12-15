# CareerLoop

AI 기반 구직 동반자입니다. 리크루터, 커리어 코치, 리버스 리크루터, 시장 분석가의 기능을 하나로 담았고, 지원 결과를 되먹임해 무엇이 나에게 효과가 있는지 학습합니다.

> **English:** CareerLoop is an AI job-search companion for Claude. It tracks applications, tailors résumés and cover letters from your own verified experience, prepares interviews, evaluates offers, and learns from outcomes which experiences and messages work for you. Output language is Korean.

## 하는 일

CareerLoop는 구직 활동 전체를 한곳에서 관리합니다.
- 구조화된 경험 라이브러리(Library of Experiences)로 목표에 맞춘 이력서를 만듭니다
- 모든 이력서를 ATS 시스템에 맞게 점수화하고 최적화합니다
- 모든 지원 건을 전체 단계 이력과 함께 추적합니다
- 내 역량과 결과 이력을 기준으로 채용 기회의 순위를 매깁니다
- 헛된 격려가 아니라 솔직하고 정직한 평가를 제공합니다

핵심 차별점은 모든 지원 결과가 시스템에 되먹임된다는 점입니다. 시간이 지나면 어떤 경험 단위, 이력서 변형, 소통 스타일이 나에게 실제로 효과가 있는지 학습합니다.

---

## 예시 출력

가상 인물(김테스트)로 실행한 `/careerloop:daily-schedule` 결과의 일부입니다.

```
CareerLoop — Daily Brief [2026-10-17]

파이프라인
  지원 완료        1
  전화 스크리닝    0
  면접             0
  오퍼             0

후속 조치 기한     0건 기한 초과 (바나나페이먼츠 후속 확인 예정일: 10/20)
오늘의 미팅        예정 없음
```

---

## 시작하기

1. Claude의 플러그인 디렉터리에서 CareerLoop를 추가합니다.
2. 이력서, 자기소개서, 지원 서류를 보관하는 폴더를 작업 폴더로 엽니다.
3. 새 채팅에서 `/careerloop:launch`를 실행해 구직 워크스페이스를 만듭니다.

## 주요 명령

| 명령 | 하는 일 |
|---|---|
| `/careerloop:launch` | 구직 폴더, 프로필, 경험 라이브러리, 지원 트래커를 만들고 연동을 확인합니다 |
| `/careerloop:search-jobs` | 목표 직무에 맞는 공고를 찾아 순위를 매깁니다 |
| `/careerloop:tailor-resume` | 경험 라이브러리에서 직무별 이력서를 조립합니다 |
| `/careerloop:cover-letter` | 내 말투로 자기소개서 초안을 씁니다 |
| `/careerloop:track-application` | 지원 건과 단계 이력을 기록합니다 |
| `/careerloop:prep-interview` | 회사 맥락과 단계별 예상 질문으로 면접을 준비합니다 |
| `/careerloop:evaluate-offer` | 오퍼를 시장 데이터와 내 기준으로 평가합니다 |
| `/careerloop:pipeline-status` | 전체 지원 현황을 표로 보여 주는 페이지를 만듭니다 |
| `/careerloop:daily-schedule` | 후속 조치와 오늘 할 일을 정리한 일일 브리프를 만듭니다 |

## 데이터 처리

모든 데이터는 작업 폴더 안의 `CareerLoop/` 폴더에 저장되고, 사용자가 연결한 커넥터를 쓸 때만 해당 서비스에 조회합니다. 플러그인은 별도 서버가 없고 데이터를 작성자에게 보내지 않습니다. 자세한 내용은 [PRIVACY.md](PRIVACY.md)를 참고하세요.

## 설계 원칙

- **격려보다 정직**: 거짓 안심이 아니라 솔직한 평가
- **결과에 따른 적응**: 입력만이 아니라 지원 결과에 따라 출력이 바뀜
- **프라이버시 우선**: 데이터는 기본적으로 로컬에 머물며, 민감한 기능은 명시적 옵트인이 필요

## 라이선스

Apache License 2.0. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
