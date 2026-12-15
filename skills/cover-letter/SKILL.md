---
name: cover-letter
description: "사용자의 실제 경험과 말투에 맞춘 솔직하고 구체적인 자기소개서를 쓰고 아티팩트 목록에 저장한다. 이력서 맞춤화 이후나 요청 시 쓴다. /careerloop:cover-letter로도 호출한다. 예: \"write a cover letter\", \"자기소개서 써줘\", \"이 공고에 맞는 자기소개서 작성해줘\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽거나 쓰기 전에 먼저 읽는다.

## 1. 입력 수집

- **JD(필수):** 없으면 붙여넣어 달라고 요청한다.
- **맞춤 이력서:** `artifacts-index.json`에서 이 회사·직무의 resume를 찾는다. 없으면 먼저 `/careerloop:tailor-resume`를 할지, ExperienceLibrary에서 바로 쓸지 묻는다.
- **프로필:** `profile.md`에서 차별점과 어조 선호를 읽는다.
- **연락처:** `tracker.json`의 요약 행에 `contacts_file`이 있으면 그 파일에서 이 지원 건 연락처만 읽는다. 사용자가 확인한 경우에만 이름·직책을 언급한다.

## 2. 회사 신호

적합성과 관련된 **구체적이고 검증 가능한** 사실 1–2개를 찾는다(최근 제품·이니셔티브, JD의 팀 신호, 지원 건 메모). 없으면 막연한 칭찬 대신 그 문단을 생략한다.

## 3. 말투 사전 점검 (초안 전 필수)

`{user_dir}/CareerLoop/voice-profile.md`를 읽는다. `## User writing samples` 섹션에 실제 발췌가 없으면 초안 전에 한 번 묻는다.

> "초안을 쓰기 전에, 말투를 맞출 수 있도록 최근 LinkedIn 게시물이나 짧은 업무 글 2–5개를 붙여넣어 주세요. 중립적인 말투로 진행하려면 '건너뛰기'라고 답해 주세요."

- 붙여넣으면 날짜를 붙인 `## User writing samples` 섹션으로 `voice-profile.md`에 추가한다.
- 건너뛰면 `profile.md`와 기존 메모로 진행하고 말투 일치도를 **low**로 표시한다.
- `## Voice by context`가 있으면 자기소개서에는 **Applications** 맥락을 쓴다. `## Voice quality flags`에 표시된 패턴(비꼼, 과한 노력, 기계적 표현)은 강화하지 않는다.

## 4. 초안 작성

먼저 구조를 잡는다.

- **opening:** 이 회사·직무를 고른 이유(사실만)
- **core case:** ExperienceLibrary 성과를 JD 역량에 대응시킨 4–8개 근거(사실 + 원본에 있는 수치)
- **close:** 대화를 이어 가려는 한 줄
- **분량:** 짧은 문단 3–4개, 400단어 미만
- **금지:** 분량 채우기, 검증되지 않은 주장, 상투적 수식어

그다음 사용자 말투로 본문을 쓴다. 성과, 고용주, 이력을 지어내지 않는다. 길이와 온도 사이에 선택지가 있으면 Variant A/B를 낸다.

## 5. 검토

보여 주기 전에 날짜, 경력 연수, 도메인 표현을 ExperienceLibrary와 이력서에 대조하고 어긋난 문장을 고친다. 고친 내용은 한 줄로 알린다. 그다음 전문을 보여 주고 어조, 사례, 분량을 조정할지 묻는다.

## 6. 저장

- **파일명:** `{Company}-{Role}-Cover-Letter-{YYYY-MM-DD}.md`. 영문·숫자·하이픈만 쓴다.
- **경로:** `{user_dir}/`
- 파일 저장과 `artifacts-index.json` 갱신은 따로 한다. 파일 저장이 실패하면 전문을 코드 블록으로 보여 주고 직접 저장하도록 안내하며, 목록은 갱신하지 않는다.

```json
{
  "id": "{uuid}",
  "type": "cover_letter",
  "filename": "{filename}",
  "target_company": "{company}",
  "target_role": "{role}",
  "date_created": "{today}",
  "source": "generated",
  "linked_resume": "{맞춤 이력서 파일명 또는 null}"
}
```

저장 후 이 지원이 트래커에 없으면 `/careerloop:track-application`으로 추가할지 묻는다.
