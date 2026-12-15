# CareerLoop

AI 기반 구직 동반자입니다. 이력서, 지원 관리, 면접 준비, 오퍼 평가를 한곳에서 다루고, 지원 결과를 되먹임해 무엇이 나에게 효과가 있는지 학습합니다.

> **English:** CareerLoop is an AI job-search companion for Claude. It tracks applications, tailors résumés and cover letters from your own verified experience, prepares interviews, evaluates offers, and learns from outcomes which experiences and messages work for you. Output language is Korean.

## 하는 일

CareerLoop는 구직 활동 전체를 한곳에서 관리합니다.
- 구조화된 경험 라이브러리(Library of Experiences)로 목표에 맞춘 이력서를 만듭니다
- 모든 이력서를 ATS 시스템에 맞게 점수화하고 최적화합니다
- 모든 지원 건을 전체 단계 이력과 함께 추적합니다
- 오퍼를 시장 데이터와 내 상황에 비춰 평가합니다
- 헛된 격려가 아니라 솔직하고 정직한 평가를 제공합니다

핵심 차별점은 모든 지원 결과가 시스템에 되먹임된다는 점입니다. 시간이 지나면 어떤 경험 단위, 이력서 변형, 소통 스타일이 나에게 실제로 효과가 있는지 학습합니다.

---

## 예시 출력

가상 인물로 실행한 `/careerloop:follow-up` 결과의 일부입니다.

```
후속 조치 대기열 — 2026-10-17
심각 0건 · 초과 1건 · 임박 1건

🟡 바나나페이먼츠 — 백엔드 엔지니어 (23일 경과 · 응답 기간 21일)
   마지막 활동: 지원 완료. 리크루터에게 짧은 확인 메일을 보낼 시점입니다.
🟢 체리커머스 — 서버 개발자 후속 시점: 10/20
```

## 시작하기

1. Claude의 플러그인 디렉터리에서 CareerLoop를 추가합니다.
2. 이력서, 자기소개서, 지원 서류를 보관하는 폴더를 작업 폴더로 엽니다.
3. 새 채팅에서 `/careerloop:launch`를 실행해 구직 워크스페이스를 만듭니다.

## 주요 명령

| 명령 | 하는 일 |
|---|---|
| `/careerloop:launch` | 구직 폴더, 프로필, 경험 라이브러리, 지원 트래커, 말투 프로필을 만들고 연동을 확인합니다 |
| `/careerloop:tailor-resume` | 경험 라이브러리에서 직무별 이력서를 조립하고 ATS 점수를 매깁니다 |
| `/careerloop:cover-letter` | 내 말투로 자기소개서를 씁니다 |
| `/careerloop:track-application` | 지원, 단계, 연락처, 면접, 오퍼, 결과를 기록합니다 |
| `/careerloop:follow-up` | 회사별 응답 기간으로 후속 조치 대상을 고르고 메시지를 씁니다 |
| `/careerloop:prep-interview` | 단계별 예상 질문과 답변 스토리로 면접을 준비합니다 |
| `/careerloop:evaluate-offer` | 오퍼를 시장 데이터와 내 상황으로 평가합니다 |
| `/careerloop:pipeline-status` | 전체 지원 현황을 표로 정리합니다 |
| `/careerloop:pattern-analysis` | 지원 결과로 효과 있는 경험과 직무를 찾아 가중치를 갱신합니다 |

## 데이터 처리

모든 데이터는 작업 폴더 안의 `CareerLoop/` 폴더에 저장되고, 사용자가 연결한 커넥터를 쓸 때만 해당 서비스에 조회합니다. 플러그인은 별도 서버가 없고 데이터를 작성자에게 보내지 않습니다. 자세한 내용은 [PRIVACY.md](PRIVACY.md)를 참고하세요.

## 설계 원칙

- **격려보다 정직**: 거짓 안심이 아니라 솔직한 평가
- **결과에 따른 적응**: 입력만이 아니라 지원 결과에 따라 출력이 바뀜
- **프라이버시 우선**: 데이터는 기본적으로 로컬에 머물며, 민감한 기능은 명시적 옵트인이 필요

## 라이선스

Apache License 2.0. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
