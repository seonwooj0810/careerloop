---
name: tailor-resume
description: "특정 직무에 맞춰 ExperienceLibrary에서 resume를 조립하고 ATS 점수를 매긴 뒤 아티팩트 목록에 저장한다. 사용자가 job description을 붙여넣거나 특정 직무에 지원하려 할 때 쓴다. /careerloop:tailor-resume로도 호출한다."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

이미 있는 경험을 고르고, 배열하고, 다듬어 직무에 가장 강한 resume를 만든다. 격려가 아니라 근거로 일한다. 일치가 약하면 그렇다고 말하고 무엇이 빠졌는지 설명한다.

프로젝트 지침 문서의 콘텐츠 규칙이 이 스킬보다 우선한다. 키워드 커버리지와 ATS 점수는 원본에 없는 주장을 추가할 근거가 되지 않는다.

## 1. 입력 수집

- **Job description(필수):** 없으면 붙여넣어 달라고 요청한다.
- **정본 대조:** 가능하면 회사 채용 페이지나 ATS(Greenhouse, Lever, Ashby, Workday)의 원문 공고와 대조한다. 어그리게이터 공고는 잘리거나 오래된 경우가 많다. 인력 관리 범위, 직급, 근무지·형태, 보상, 필수 요건, 추가 제출물이 다르면 만들기 전에 알리고 어느 쪽 기준으로 할지 묻는다. 원문을 확인하지 못하면 그 사실과 위험을 밝힌다.
- **ExperienceLibrary:** `{user_dir}/CareerLoop/ExperienceLibrary.json`을 읽는다. 비어 있으면 `/careerloop:launch`로 경력 자료를 먼저 등록하라고 안내한다.
- **프로필:** `{user_dir}/CareerLoop/profile.md`에서 차별점, 스킬, 선호를 읽는다. 이미 있는 정보는 묻지 않는다.

## 2. 조립

1. **JD 분석:** 상위 키워드 10–15개, 핵심 역량 3–5개, 필수/우대 구분, 시니어리티 신호(책임 범위, 팀 규모, 전략 대 실행)를 뽑는다.
2. **경력 단위 선택:** 각 단위를 핵심 역량에 비춰 점수화하고 `performance_weights`가 높은 단위를 우선한다. 필수 요건을 가장 많이 덮는 최소 집합을 고른다.
3. **성과 선택:** 직무와 관련 있는 성과만 넣고 가장 잘 맞는 것부터 배열한다. 모호하거나 수치가 없거나 동사가 약한 성과는 표시하고 `[강한 동사] + [한 일] + [결과]` 구조의 개선안을 낸다. 결과 수치는 원본에 있을 때만 쓴다.
4. **구성:**

```
{Name}
{연락처}

## Summary
2–3문장. 이 직무에 가장 관련 있는 포지셔닝으로 시작하고, 범위·전문 분야·구체적 차별점 하나를 밝힌다.

## Experience
{Title} | {Company} | {Dates}
- {가장 강한 성과부터}

## Skills
ExperienceLibrary에 실제로 있는 것만. 8개가 넘으면 범주로 묶는다.

## Education
```

`profile.md`의 차별점은 항상 드러나게 한다. 경력, 스킬, 수치를 지어내지 않는다.

## 3. ATS 점수와 검토

100점 만점으로 매긴다.

| 차원 | 배점 | 기준 |
|---|---|---|
| ATS 호환성 | 40 | 뒷받침되는 키워드 일치(+2씩, 최대 20), 표준 섹션 헤더(+10), 파서 친화 형식(+10) |
| 서사 강도 | 35 | 구체적·측정 가능한 성과(+3씩, 최대 15), 직무에 맞춘 Summary(+10), 직급에 맞는 책임 표현(+10) |
| 전략적 적합성 | 25 | 핵심 역량 대응(+15), 차별점 가시성(+10) |

저장 전에 보여 준다.

```
{Company} {Role} resume 조립 완료
ATS 점수: {n}/100 · 필수 키워드 {total}개 중 {matched}개 일치

강점
- {ExperienceLibrary가 잘 덮는 것}

공백
- {근거가 없거나 약한 요건}
- {수치나 보강이 필요한 성과}
```

70점 미만이면 공백을 보완할지 묻는다. 보완은 근거를 드러내거나 사용자에게 사실을 묻는 것이지, 키워드를 끼워 넣는 것이 아니다.

## 4. 저장

- **파일명:** `{Company}-{Role}-Resume-{YYYY-MM-DD}.md`. 영문·숫자·하이픈만 쓰고 `\ / : * ? " < > |`는 지운다.
- **경로:** `{user_dir}/`
- **기록:** `{user_dir}/CareerLoop/artifacts-index.json`에 항목을 추가한다.

```json
{
  "id": "{uuid}",
  "type": "resume",
  "filename": "{filename}",
  "target_company": "{company}",
  "target_role": "{role}",
  "date_created": "{today}",
  "source": "generated",
  "ats_score": 0,
  "source_units": ["{unit_id}"],
  "jd_keywords": ["{matched keyword}"],
  "notes": "{JD 대조에서 찾은 차이}"
}
```

저장 후 "`/careerloop:cover-letter`로 이에 맞는 커버레터를 만들 수 있습니다"라고 알린다. 이 지원이 트래커에 없으면 `/careerloop:track-application`으로 추가할지 묻는다.
