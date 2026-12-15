---
name: prep-interview
description: "특정 지원 건이나 직무의 면접을 준비한다. 회사·뉴스 맥락, 단계별 예상 질문(recruiter, hiring manager, technical, panel, executive, final), 경험 근거에 연결한 답변 스토리, 위험 요소, 상대에게 할 질문을 정리해 저장한다. 예: \"prep me for my interview\", \"면접 준비 도와줘\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽거나 쓰기 전에 먼저 읽는다. 경력 연수는 ExperienceLibrary 날짜로 계산한 값을 쓴다. 텍스트 전용이며, 사용자가 붙여넣은 받아쓰기 텍스트는 일반 답변처럼 다룬다.

## 1. 대상 확인

- `profile.md`, `ExperienceLibrary.json`, `tracker.json`이 없으면 `/careerloop:launch`를 먼저 안내한다.
- `application_id`나 회사·직무로 `tracker.json` 행을 찾는다(`previous_ids`도 확인). 모호하면 한 번 묻는다.
- 행의 `detail_file`에서 이전 단계와 메모를 읽는다. 면접관 정보가 필요하면 `contacts_file`에서 이 지원 건 연락처만 읽는다.
- **면접 단계:** recruiter, hiring_manager, technical, panel, executive, final 중 하나. 표현에서 추론하고(전화 스크리닝은 recruiter) 모르면 묻는다. 면접관, 날짜, JD는 선택이다.

## 2. 단계별 초점

| 단계 | 초점 |
|---|---|
| recruiter | 프로세스, 일정, 보상 기대치, 직무 적합성. 관문이므로 가볍게 보지 않는다 |
| hiring_manager | 업무 범위, 리더십, 이해관계자, 우선순위, 성과 |
| technical | 스택, 설계, 트레이드오프, 디버깅. 직급에 맞춘 깊이 |
| panel | 여러 면접관 앞에서 간결한 답변, 폭과 깊이의 균형 |
| executive | 전략, 판단, 조직 규모, 모호성 |
| final | 남은 우려, 레퍼런스, 결정 프레이밍 |

## 3. 근거 스토리

- `StoryCorpus.json`이 있으면 이 단계와 JD 역량에 맞는 스토리 8–12개를 고른다.
- 없으면 `ExperienceLibrary.json` 성과로 대신하고, 근거 신뢰도가 낮다고 표시한다.
- 스토리를 지어내지 않는다. 수치는 원본에 있는 것만 쓴다.

## 4. 준비 브리프

로컬 근거를 우선하고, 검색 도구가 있으면 최근 회사·업계 뉴스를 확인한다. 확인하지 못한 내용은 불확실하다고 표시한다. 다음을 구조화된 제목으로 채팅에 보여 준다.

- 회사·직무 스냅샷과 최근 뉴스
- 단계별 예상 질문
- 질문별 STAR 답변 맵(스토리·경력 단위 연결)
- 위험 신호와 솔직한 공백
- 토킹 포인트와 상대에게 할 질문
- 시간 순 준비 체크리스트

## 5. 저장

1. `{user_dir}/CareerLoop/interview-prep/{company-slug}_{stage}_{YYYY-MM-DD}.md`로 저장한다(폴더가 없으면 만든다).
2. 매칭된 지원 건의 상세 파일 `notes[]`에 `{ "date": "YYYY-MM-DD", "text": "[prep] Interview prep brief saved: CareerLoop/interview-prep/{filename}.md (stage: {stage})" }`를 추가하고, 요약 행 `notes_count`를 새 길이로 맞춘다. 단계 관련 필드는 건드리지 않는다.
3. 매칭된 지원 건이 없으면 파일만 저장하고 `/careerloop:track-application`으로 등록하라고 안내한다.
