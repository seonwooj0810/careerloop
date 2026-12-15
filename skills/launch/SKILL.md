---
name: launch
description: "CareerLoop로 구직을 시작하는 단일 설정 진입점이다. 구직 폴더를 정하고, 기존 이력서·자소서로 프로필, ExperienceLibrary, 지원 트래커, 말투 프로필을 만들거나 점검하고, Indeed·Apify·Gmail·Microsoft 365·Google Calendar 연결을 확인한다. 예: \"launch careerloop\", \"set up careerloop\", \"구직 시작하자\"."
---

작업 폴더를 사용자의 구직 폴더 `{user_dir}`로 정한다. 플러그인이 만드는 모든 데이터는 `{user_dir}/CareerLoop/` 아래에, 생성한 이력서·자소서는 `{user_dir}/`에 저장한다.

## 1. 구직 폴더 확인

사용자가 경로를 주면 그 경로를 쓰고 알려 준다. 없으면 묻는다.

> "이력서와 자기소개서가 있는 폴더를 이 채팅의 작업 폴더로 추가해 주세요. 만드는 결과물도 모두 이곳에 저장합니다."

## 2. 핵심 파일 점검·생성

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 먼저 읽고, 단일 구조 트래커는 만들지 않는다.

| 파일 | 내용 |
|---|---|
| `profile.md` | 프로필 |
| `ExperienceLibrary.json` | 경력 단위 |
| `tracker.json` + `applications/` + `contacts/` | 지원 트래커 |
| `recommendations.json`, `passed.json` | 지원 전 검토·패스 직무 |
| `artifacts-index.json` | 이력서·자소서 목록 |

### 파일이 있으면 점검한다

- **profile.md:** 아래 템플릿의 섹션이 있는지 보고, 비어 있으면 이력서에서 채운다.
- **ExperienceLibrary.json:** `units` 각 항목에 `id`, `type`, `company`(또는 `institution`), `title`, `dates`가 있는지. 비어 있으면 새로 만든다.
- **tracker.json:** 행 안에 `notes`, `stage_history`, `contacts` 배열이 남아 있으면 옛 구조이므로 상세·연락처 파일로 옮긴다. UUID·일련번호·날짜 접미사 id는 `app-<company-slug>-<role-keywords>`로 바꾸고 옛 id는 `previous_ids`에 남긴다. 개수 필드와 `latest_stage`가 상세 파일과 맞는지, `pipeline_summary`가 최신인지 확인한다.
- **artifacts-index.json:** 없는 파일 항목은 지우고, 폴더에 있는데 빠진 PDF·DOCX는 추가한다.

끝나면 찾은 것, 자동으로 고친 것, 사용자 입력이 필요한 공백을 알린다.

### 파일이 없으면 만든다

1. `{user_dir}` 최상위의 PDF, DOCX, TXT, MD 문서를 읽는다.
2. 아래 형식으로 파일을 만들고, 빈 `applications/`, `contacts/` 폴더도 만든다.
3. 어떤 문서로 무엇을 만들었는지 알린다.

문서가 하나도 없으면 빈 틀만 만들고 "이력서(PDF 또는 DOCX)를 추가한 뒤 `/careerloop:launch`를 다시 실행해 주세요"라고 안내한다.

**profile.md**

```markdown
# {Name} — Job Search Profile

## Contact
## Target Roles
## Target Companies
## Compensation Floor
## Location
## Key Differentiators
## Employment Context
- Employment status: employed | unemployed | unknown
- 재직 중: 현재 보상, 이직을 고려하는 이유
- 구직 중: 마지막 직장, 수입원, 새 직장이 필요한 시점
## Certifications & Licenses
## Current Search Status
- Actively searching as of {today}
```

**ExperienceLibrary.json**

```json
{
  "meta": { "created": "{today}", "version": "1.0" },
  "units": [
    {
      "id": "exp-001",
      "type": "role",
      "company": "",
      "title": "",
      "dates": "",
      "summary": "",
      "achievements": [ { "id": "exp-001-a1", "theme": "", "text": "" } ],
      "skills": [],
      "performance_weights": 0.5
    }
  ]
}
```

`type`은 role, education, publications_and_recognition 중 하나다.

**tracker.json**

```json
{
  "meta": { "created": "{today}", "version": "2.0", "schema": "tracker_v2_split", "last_updated": "{today}" },
  "applications": [],
  "pipeline_summary": { "as_of": "{today}", "applied": 0, "declined_or_inactive": 0, "overdue_followup": 0 }
}
```

이미 제출한 지원이 있으면 tracker-schema의 요약 행·상세 파일·연락처 파일 형식으로 함께 만든다.

**recommendations.json, passed.json, artifacts-index.json**

```json
{ "meta": { "created": "{today}", "version": "1.0" }, "recommendations": [] }
{ "meta": { "created": "{today}", "version": "1.0" }, "passed": [] }
{ "meta": { "created": "{today}", "version": "1.0" }, "artifacts": [] }
```

`artifacts[]` 항목은 `id`, `type`(resume, cover_letter), `filename`, `target_company`, `target_role`, `date_created`, `source`(existing, generated), `notes`를 쓴다.

## 3. 고용 상황과 자격 정보

`profile.md`의 `## Employment Context`와 `## Certifications & Licenses`가 비어 있으면 이력서에서 학위, 자격증, 면허, 현재 고용주, 공백기 단서를 먼저 찾는다. 그래도 고용 상황을 모르면 재직 중인지 구직 중인지 한 가지만 묻고, 답에 따라 현재 보상과 이직 이유 또는 수입원과 필요 시점을 묻는다. 해당 섹션만 갱신하고, 모르는 값은 `unknown`으로 적는다.

## 4. 말투 프로필

`{user_dir}/CareerLoop/voice-profile.md`를 만들거나 갱신한다. 자기소개서와 후속 메시지를 사용자 말투로 쓰는 데 쓴다.

1. **문서 수집:** 폴더의 이력서, CV, 자기소개서, 소개 글을 우선 읽는다. 플러그인이 만든 문서(`source: generated`)는 원본 문서가 없을 때만 낮은 신뢰도로 쓴다.
2. **샘플 요청:** 한 번 묻는다.

   > "이력서뿐 아니라 평소 글의 말투도 맞추려고 합니다. 최근 LinkedIn 게시물이나 짧은 업무 글 2–5개를 붙여넣거나, 파일로 폴더에 추가한 뒤 '계속'이라고 알려 주세요. '건너뛰기'라고 하면 이력서만 참고합니다."

3. **작성:**
   - `## Launch voice harvest (YYYY-MM-DD)`: 읽은 파일 표(경로, 문서 종류, 말투 메모)
   - `## User writing samples`: 붙여넣은 발췌(있을 때만)
   - `## Voice by context`: 지원 서류와 공개 글의 어조가 다르면 `### Applications`, `### Public`으로 나눠 문체, 문장 길이, 마무리 방식을 적는다
   - `## Voice quality flags`: 비꼼, 과장, 기계적 표현, 반복되는 얼버무림 같은 위험을 low/medium/high와 이유로 적는다. 없으면 "주요 위험 없음"

## 5. 연동 확인 (선택)

연동마다 이 채팅에 도구가 이미 있는지 먼저 본다. 있으면 확인만 하고 넘어간다. 없으면 연결할지 묻고, 사용자가 Claude 앱의 **Settings → Connectors**에서 직접 연결하도록 안내한다. 연결 절차를 대신 진행하지 않는다.

| 연동 | 쓰는 곳 | 확인할 도구 |
|---|---|---|
| Indeed | 공고 검색 | `search_jobs`, `get_job_details` |
| Apify | 오퍼 평가의 연봉 데이터 | 공고·연봉 조회 도구 |
| Gmail / Microsoft 365 / Google Calendar | 후속 메시지의 이전 대화 맥락 | 받은편지함 검색, 일정 조회 도구 |

- 건너뛰면 연동 없이 동작하는 경로(붙여넣은 공고, 수동 입력)를 쓴다고 알리고 계속한다.
- 연결 뒤에도 도구가 보이지 않으면 새 채팅을 시작하도록 안내한다.
- 연결 정보나 비밀 값을 채팅에 붙여넣으라고 요청하지 않는다.

## 6. 마무리

다른 기기에서도 쓰려면 데스크톱 동기화 앱으로 `{user_dir}`를 동기화하거나 폴더를 복사해 두라고 한 줄로 안내한다. 그다음 시작할 일을 제안한다.

> "준비됐습니다. 지원할 공고를 붙여넣으면 `/careerloop:tailor-resume`로 맞춤 이력서를 만들고, 이미 지원한 곳은 '○○에 지원했어'라고 말하면 기록합니다."
