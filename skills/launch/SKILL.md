---
name: launch
description: "CareerLoop로 구직 활동을 시작합니다. 설정을 위한 단일 진입점입니다. 구직 폴더를 설정하고, 기존 문서에서 사용자 프로필, ExperienceLibrary, 지원 트래커를 구성하며, 실시간 공고 검색용 Indeed, 연봉 데이터용 Apify, 아웃리치와 미팅 맥락용 Gmail / Microsoft 365 / Google Calendar 커넥터 연결을 확인합니다. (Launch your job search with CareerLoop — trigger phrases: \"launch career\", \"launch careerloop\", \"set up careerloop\", \"get started with careerloop\".)"
---

플러그인을 설치한 뒤 이 스킬을 사용합니다. CareerLoop를 **시작(launch)**하는 방법이며, 구직 폴더 등록, 기존 문서 읽기, 프로필과 ExperienceLibrary 구성, 연동 설정을 진행합니다(이전과 동일한 설정 흐름이며, 구직 시작이라는 관점으로 구성했습니다).

작업 디렉터리(또는 해당 하위 디렉터리)를 사용자의 구직 디렉터리로 설정하며, 이를 `{user_dir}`라고 부릅니다. 이 플러그인이 생성하는 모든 데이터(프로필, ExperienceLibrary, 트래커, 생성된 아티팩트)는 사용자의 원본 문서와 함께 `{user_dir}` 폴더의 하위 디렉터리에 저장됩니다.

**연동(Indeed, Apify, Gmail, Microsoft 365, Google Calendar):** 3단계를 따릅니다. **현재 세션에 아직 연결되지 않은 서비스에 대해서만 안내합니다**(호스트 도구가 없거나 사용자가 문제를 알려 온 경우). 도구가 이미 있으면 **간단히 확인만** 하면 충분하며, 해당 서비스에 대해 설정, OAuth, 브라우저 접근 관련 질문을 **하지 않습니다**.

## 워크플로

### 커넥터 패턴 (3단계에 적용)

| 단계 | 할 일 |
| --- | --- |
| **1 — 탐색** | **이 채팅**에서 해당 연동의 도구를 확인합니다. **연결되어 있으면**(도구가 있으면) 간단히 확인하고 해당 연동의 이후 단계는 **건너뜁니다**. |
| **2 — 설정** | **연결되지 않은 경우에만:** 설정할지 **묻고**, 사용자가 **Connectors**에서 직접 연결하도록 안내합니다. 연결 절차를 브라우저 자동화로 대신하지 **않습니다**. |
| **3 — 브라우저 접근** | **MCP로 연결되지 않은 경우**이거나 흐름이 **브라우저 전용**인 경우(예: **LinkedIn** 분석)에만 진행합니다. MCP 도구가 이미 작동하는 **Indeed** / **Apify** / 받은편지함 / **캘린더**에 대해서는 묻지 **않습니다**. |

연동마다 **1 → 2 → (필요할 때만 3)** 순서로 적용합니다. 1단계가 이미 성공했다면 2~3단계는 **생략**합니다.

### 1. 구직 디렉터리 확인

**사용자가 디렉터리 경로를 제공한 경우**: 그 경로를 사용합니다. 사용자에게 `{user_dir}` 경로를 알려 줍니다.

**경로가 제공되지 않은 경우**: 다음과 같이 묻습니다.
> "CareerLoop가 구직 활동에 사용할 폴더는 어디인가요? 이력서와 자기소개서가 있는 폴더이며, 제가 생성하는 모든 결과물도 이곳에 저장합니다. 새 채팅을 시작하고 입력창의 "+" 아이콘을 눌러 해당 폴더를 이 채팅에 추가해 주세요."

### 2. 기존 데이터 파일 확인

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)에 정의된 분할 레이아웃을 사용합니다. 읽기나 쓰기 전에 반드시 이 문서를 먼저 읽습니다. 이 스킬은 최초 실행 시 트래커를 처음부터 구성하므로 반드시 분할 레이아웃, 즉 요약 행으로 구성된 `tracker.json`과 `applications/`, `contacts/` 디렉터리를 만들어야 하며, 단일 구조(monolithic)의 트래커는 절대 만들지 않습니다.

`{user_dir}`를 확인한 뒤 핵심 데이터 파일이 각각 존재하는지 확인합니다. 각 파일은 독립적으로 처리합니다.

#### 확인할 파일

| 파일 | 경로 |
|---|---|
| 프로필 | `{user_dir}/CareerLoop/profile.md` |
| ExperienceLibrary | `{user_dir}/CareerLoop/ExperienceLibrary.json` |
| 트래커(요약 행) | `{user_dir}/CareerLoop/tracker.json` |
| 지원 상세 | `{user_dir}/CareerLoop/applications/{application_id}.json` |
| 회사별 연락처 | `{user_dir}/CareerLoop/contacts/{company-slug}.json` |
| 아티팩트 인덱스 | `{user_dir}/CareerLoop/artifacts-index.json` |
| 스토리 코퍼스 | `{user_dir}/CareerLoop/StoryCorpus.json` |
| 네트워킹 | `{user_dir}/CareerLoop/networking.json` |

#### 파일별 두 가지 경로

**파일이 존재하는 경우** — 형식과 내용을 검증합니다.

- **`CareerLoop/profile.md`**: 목표 직무, 최저 보상 기준, 지역, 핵심 차별화 요소 섹션이 있어야 합니다. 누락되었거나 비어 있는 섹션이 있으면 다른 가용한 출처(ExperienceLibrary, `{user_dir}`의 이력서 문서)에서 채웁니다. 발견된 공백과 해결 방법을 사용자에게 알립니다.
- **`CareerLoop/profile.md`**: 목표 직무, 최저 보상 기준, 지역, 핵심 차별화 요소 섹션이 있어야 합니다. 누락되었거나 비어 있는 섹션이 있으면 다른 가용한 출처(ExperienceLibrary, `{user_dir}`의 이력서 문서)에서 채웁니다. 또한 다음 보조 섹션이 존재하거나, 비어 있더라도 채울 준비가 된 상태여야 합니다.
  - `## Employment Context`
  - `## Certifications & Licenses`
  누락되었거나 비어 있으면 문서에서 확인해 채운 뒤, 사용자에게 누락된 세부 정보를 확인하거나 추가해 달라고 요청합니다.

- **`CareerLoop/ExperienceLibrary.json`**: `meta` 객체와 비어 있지 않은 `units` 배열을 가진 유효한 JSON이어야 합니다. 각 unit에는 `id`, `type`, `company`(또는 `institution`), `title`, `dates`가 있어야 합니다. 필수 필드가 없는 unit은 표시하고 사용자에게 입력을 요청합니다. 배열이 비어 있으면 파일이 없는 것으로 간주하고 다시 구성합니다.

- **`CareerLoop/tracker.json`**: `meta`, `applications` 배열, `pipeline_summary`를 가진 유효한 JSON이어야 합니다. `applications[]`의 모든 항목은 **요약 행**이며 최소한 `id`, `company`, `role`, `status`, `application`(`"{company} — {role}"` 라벨), `detail_file`을 가져야 합니다. `applications[]`에는 제출한 지원만 들어가며, 지원 전 단계의 공고는 `recommendations.json`에 있습니다. `applications` 배열의 실제 내용으로 `pipeline_summary` 집계를 다시 계산하고, 오래된 값이면 갱신합니다.

  그런 다음 분할 레이아웃 자체를 검증합니다.
  - 어떤 행에 인라인 `notes`, `stage_history`, `contacts` 배열이 남아 있으면 분할 이전(v1) 파일입니다. 각 배열을 옮깁니다. `notes[]`와 `stage_history[]`는 `applications/{application_id}.json`으로, `contacts[]`는 `contacts/{company-slug}.json`으로 옮기며 각 연락처에 해당 행의 `application` 라벨을 태그합니다. 그런 다음 행에서 인라인 배열을 삭제합니다. 트래커가 마이그레이션되었음을 사용자에게 알립니다.
  - `id`가 UUID이거나, 단순 순번(`app-001`)이거나, 날짜 접미사가 붙은 형태이면 설명형 slug(`app-{company-slug}-{role-keywords}`, 예: `app-hex-senior-pm`)로 이름을 바꾸고, 상세 파일 이름도 이에 맞게 바꾸며, 이전 id를 해당 행의 `previous_ids`에 추가합니다.
  - 모든 행의 `detail_file`은 디스크에서 실제로 확인되어야 합니다. `notes_count`와 `stage_count`는 상세 배열의 길이와 같아야 하며, `latest_stage`와 `latest_stage_date`는 `stage_history`의 마지막 항목과 일치해야 합니다. 오래된 값은 다시 계산합니다.
  - 연락처가 있는 모든 행은 실제로 확인되는 `contacts_file`을 가져야 하며, `contact_count`는 해당 파일에서 `application`이 행의 `application` 라벨과 같은 항목의 개수와 같아야 합니다. `CareerLoop/contacts/`를 나열해 기존 파일을 재사용하며, 이미 slug가 있는 회사에 두 번째 slug를 만들지 않습니다.

- **`artifacts-index.json`**: `meta` 객체와 `artifacts` 배열을 가진 유효한 JSON이어야 합니다. 나열된 아티팩트 파일명을 `{user_dir}`에 실제로 있는 파일과 대조합니다. 더 이상 존재하지 않는 파일의 항목은 제거합니다. `{user_dir}`에서 발견된 PDF/DOCX 파일 중 아직 인덱싱되지 않은 것은 항목을 추가합니다.

- **`CareerLoop/StoryCorpus.json`**: `meta`, `stories` 배열, `source_index` 배열을 가진 유효한 JSON이어야 합니다. 비어 있거나 오래된 경우 `{user_dir}`에서 찾은 저널/PKM/디브리프/이력서 소스에 대해 `mine-stories` 추출을 실행합니다.

검증 후 사용자에게 다음을 보고합니다.
> - 무엇을 찾았고 검증을 통과했는지
> - 자동으로 수정한 내용
> - 사용자의 입력이 필요한 공백

**파일이 존재하지 않는 경우** — `{user_dir}`의 문서로 생성합니다.

1. `{user_dir}`를 (재귀 없이) 스캔하여 읽을 수 있는 문서(PDF, DOCX, TXT, MD 파일)를 찾습니다.
2. 각 문서를 읽고 관련 내용을 추출합니다.
3. 아래 스키마에 따라 누락된 파일을 구성합니다.
4. 쓰기 전에 누락된 하위 디렉터리를 만듭니다. `CareerLoop/applications/`와 `CareerLoop/contacts/`는 비어 있는 상태로 시작하더라도 반드시 존재해야 합니다.
5. 어떤 문서를 사용했고 무엇을 생성했는지 사용자에게 알립니다.

`{user_dir}`에 원본 문서가 전혀 없으면 최소한의 플레이스홀더 파일을 만들고 사용자에게 이력서를 추가해 달라고 안내합니다.
> "구직 폴더에서 이력서나 문서를 찾지 못했습니다. 이력서(PDF 또는 DOCX)를 추가한 뒤 `/careerloop:launch`를 다시 실행하면 프로필과 ExperienceLibrary를 구성합니다."

#### 새로 생성하는 파일의 스키마

**`CareerLoop/profile.md`**
```markdown
# {Name} — Job Search Profile

## Contact
- Email, Phone, Website (이력서에서 추출)

## Target Roles
(이력서의 목표/요약에서 추출하거나 플레이스홀더로 남김)

## Target Companies
(알 수 없으면 비워 둠)

## Compensation Floor
(비워 둠 — 사용자에게 물어봄)

## Location
(이력서에서 추출하거나 플레이스홀더로 남김)

## Key Differentiators
(이력서 요약/하이라이트에서 추출)

## Employment Context
- Employment status: employed | unemployed | unknown
- 재직 중인 경우: 현재 보상 패키지(알 수 있다면 기본급/보너스/주식/복리후생)와 새로운 직무에 열려 있게 만들 수 있는 이슈(불릿).
- 무직인 경우: 마지막 직장(알고 있다면 직함/회사/종료일), 수입원(실업급여/퇴직금/기타), 새 직장이 필요해지기까지의 여유 기간(주/개월).
- 메모 / 가정 (지어내지 않음).

## Certifications & Licenses
- Degrees:
- Certifications / professional licenses:
- Clearance / security clearance:
- Other licenses:
- Notes (알고 있다면 만료/갱신 등).

## LinkedIn
- LinkedIn slug: (vanity username, 예: `linkedin.com/in/hong-gildong`의 `hong-gildong`)

## Current Search Status
- Actively searching as of {today's date}
```

**`CareerLoop/ExperienceLibrary.json`**
```json
{
  "meta": { "created": "{today}", "version": "1.0", "description": "..." },
  "units": [
    {
      "id": "exp-001",
      "type": "role",          // "role" | "education" | "publications_and_recognition"
      "company": "...",
      "title": "...",
      "dates": "...",
      "summary": "...",
      "achievements": [
        { "id": "exp-001-a1", "theme": "...", "text": "..." }
      ],
      "skills": ["..."]
    }
  ]
}
```

**`CareerLoop/tracker.json`** — 요약 행만 포함합니다. `CareerLoop/applications/`와 `CareerLoop/contacts/`는 비어 있는 상태로 시작하더라도 함께 생성합니다.
```json
{
  "meta": {
    "created": "{today}",
    "version": "2.0",
    "schema": "tracker_v2_split",
    "last_updated": "{today}",
    "layout": {
      "applications": "applications/<application_id>.json — notes[] and stage_history[] for one application",
      "contacts": "contacts/<company-slug>.json — every contact at one company"
    },
    "description": "..."
  },
  "applications": [],
  "pipeline_summary": {
    "as_of": "{today}",
    "applied": 0,
    "declined_or_inactive": 0,
    "overdue_followup": 0
  }
}
```

요약 행 — 사용자가 가져올 제출 완료 지원이 이미 있는 경우에만 작성합니다. `notes`, `stage_history`, `contacts` 배열은 포함하지 않습니다.
```json
{
  "id": "app-hex-senior-pm",
  "application": "Hex — Senior Product Manager",
  "company": "Hex",
  "role": "Senior Product Manager",
  "location": "...",
  "status": "applied",
  "date_applied": "YYYY-MM-DD",
  "follow_up_date": null,
  "next_step": null,
  "priority": "high",
  "outcome": "pending",
  "resume_version": null,
  "artifacts": [],
  "detail_file": "applications/app-hex-senior-pm.json",
  "contacts_file": "contacts/hex.json",
  "notes_count": 1,
  "stage_count": 1,
  "contact_count": 1,
  "latest_stage": "applied",
  "latest_stage_date": "YYYY-MM-DD"
}
```

`id`는 `app-{company-slug}-{role-keywords}` 형식(예: `app-hex-senior-pm`, `app-anthropic-research-pm-labs`)으로 만들며, UUID, 단순 순번(`app-001`), 날짜 접미사가 붙은 id는 절대 사용하지 않습니다. 지원에 연락처가 없으면 `contacts_file`과 `contact_count`는 생략합니다.

**`CareerLoop/applications/{application_id}.json`** — 지원 한 건당 파일 하나이며, 해당 요약 행과 같은 트랜잭션에서 작성합니다.
```json
{
  "schema": "application_detail_v1",
  "application_id": "app-hex-senior-pm",
  "application": "Hex — Senior Product Manager",
  "company": "Hex",
  "role": "Senior Product Manager",
  "stage_history": [
    {
      "stage": "applied",
      "date": "YYYY-MM-DD",
      "notes": "...",
      "interview_type": null,
      "interviewers": [],
      "post_notes": null
    }
  ],
  "notes": [
    { "date": "YYYY-MM-DD", "text": "..." }
  ]
}
```

**`CareerLoop/contacts/{company-slug}.json`** — 회사 한 곳당 파일 하나이며, 해당 회사의 모든 지원을 담당합니다. 각 연락처의 `application` 필드는 요약 행의 `"{company} — {role}"` 라벨입니다.
```json
{
  "company": "Hex",
  "contacts": [
    {
      "name": "Carlos Aguilar",
      "application": "Hex — Senior Product Manager",
      "title": "Head of Product",
      "relationship": "hiring_manager",
      "notes": "...",
      "interactions": [
        { "date": "YYYY-MM-DD", "type": "email", "notes": "..." }
      ]
    }
  ],
  "contact_count": 1
}
```

회사 slug: 회사 이름을 소문자로 바꾸고, 악센트를 제거하고, 영숫자가 아닌 문자가 연속된 구간을 모두 하이픈 하나로 바꾸고, 앞뒤 하이픈을 제거합니다(`84.51°` → `84-51`). 먼저 `CareerLoop/contacts/`를 나열하고, 같은 회사에 두 번째 slug를 만들지 말고 이미 있는 파일을 재사용합니다.

작성 후 다음을 검증합니다. 모든 요약 행의 `detail_file`이 실제로 확인되는지, `notes_count` / `stage_count`가 상세 배열과 일치하는지, `latest_stage`가 `stage_history`의 마지막 항목과 일치하는지, 각 `contact_count`가 필터링된 연락처 파일과 일치하는지 확인합니다.

**`CareerLoop/networking.json`**
```json
{
  "meta": { "created": "{today}", "version": "1.0", "description": "Networking data — recruiter relationships and LinkedIn post analytics" },
  "recruiter_relationships": [],
  "networking": []
}
```

**`CareerLoop/recommendations.json`**
```json
{
  "meta": { "created": "{today}", "version": "1.0", "description": "Pre-application role pipeline — roles under consideration before applying" },
  "recommendations": []
}
```

**`CareerLoop/passed.json`**
```json
{
  "meta": { "created": "{today}", "version": "1.0", "description": "Roles considered and explicitly passed on before applying" },
  "passed": []
}
```

**`artifacts-index.json`**
```json
{
  "meta": { "created": "{today}", "version": "1.0", "description": "..." },
  "artifacts": [
    {
      "id": "artifact-001",
      "type": "resume",          // "resume" | "cover_letter" | "linkedin_post"
      "filename": "...",
      "path": "...",
      "target_company": "...",   // 일반/기본 이력서이면 null
      "target_role": "...",      // 일반/기본 이력서이면 null
      "date_created": "...",
      "source": "existing",      // "existing" | "generated"
      "notes": "..."
    }
  ]
}
```

### 2.4 고용 상황 및 자격 정보 수집 (profile.md에 저장)

핵심 파일이 존재하게 된 후(또는 생성/복구된 후), `{user_dir}/CareerLoop/profile.md`에 활용 가능한 컨텍스트가 있는지 확인합니다.

1. `{user_dir}/CareerLoop/profile.md`를 읽고 다음을 확인합니다.
   - `## Employment Context`가 있고 플레이스홀더만 있는 상태가 아닌지,
   - `## Certifications & Licenses`가 있고 플레이스홀더만 있는 상태가 아닌지.

2. `{user_dir}`에서 이미 찾은 문서로 채워 봅니다.
   - CV/이력서/자기소개서 텍스트에서 학위, 자격증, 전문 면허, 보안 인가(clearance) 관련 언급을 추출합니다.
   - 고용 관련 단서(현재 고용주, 이직 공백기 여부, 실업급여/퇴직금 언급 등)를 추출합니다.

3. `Employment Context`가 없거나 불분명하면 목적에 맞는 질문을 한 뒤, 답변을 `profile.md`의 다음 항목 아래에 다시 기록합니다.
   - `## Employment Context`
   - 시나리오 A(재직 중): 현재 보상 패키지와 이직이 매력적으로 느껴질 수 있는 이슈/제약을 묻습니다.
   - 시나리오 B(무직): 실업급여/퇴직금/수입원, 마지막 직장(알고 있다면 직함/회사/종료일),
     새 직장이 필요해지기까지의 여유 기간을 묻습니다.
   - 시나리오 C(알 수 없음): 재직 중인지 무직인지 구분하기 위한 최소한의 질문을 하나만 합니다.

4. `Certifications & Licenses`가 없거나 불분명하면 찾은 내용을
   (짧은 목록으로) 보여 주고 사용자에게 확인과 누락 항목 추가를 요청합니다.

5. `## LinkedIn`에 예약된 분석에 필요한 모든 필드가 있는지 확인합니다.
   - `LinkedIn slug:`
   - `LinkedIn analytics permission: granted | denied`
   - `LinkedIn analytics mode: chrome | computer | either`
   slug가 없거나 비어 있으면 "LinkedIn 사용자 이름(vanity username)이 무엇인가요? (`linkedin.com/in/` 뒤에 오는 부분입니다)"라고 묻고 저장합니다.
   permission/mode가 없으면 한 번만 묻고 저장합니다. 사용자가 분석을 거절하면 `permission: denied`와 `mode: unknown`을 저장합니다.

6. 저장 규칙:
   - 다른 섹션(Target Roles, Key Differentiators 등)은 덮어쓰지 않습니다.
   - 해당 제목 아래의 내용만 갱신합니다.
   - 사용자가 “잘 모르겠다”고 하면 지어내지 말고 `unknown`을 명시적으로 기록합니다.

### 2.5 보이스 프로필 (launch)

핵심 파일이 존재하게 된 후, `{user_dir}/CareerLoop/voice-profile.md`를 구성하거나 갱신하여 **`writer`**가 실제 어조 신호를 갖도록 합니다. 이력서/CV/편지가 다른 곳에 있는데도 자동 생성된 마크다운 아티팩트 하나만 쓰는 방식은 안 됩니다.

**순서:** 먼저 **2.5b**(목록 확인 + Tier A PDF/DOCX 읽기)를 실행하고, 그다음 **2.5a**(LinkedIn 안내)를 진행한 뒤, 붙여넣은 내용이나 **continue**로 다시 스캔한 결과를 **2.5c**에 반영합니다. **2.5a** 이후 사용자가 새 파일을 추가하면 작성 전에 **2.5b**를 다시 실행합니다.

#### 2.5a LinkedIn / 소셜 글쓰기 요청 (같은 세션)

**2.5b**(그리고 사용자가 새 파일을 추가한 경우의 재스캔) 이후, **2.5c**를 작성하기 전에 한 번 안내합니다.

> **보이스 & 톤:** 이력서뿐 아니라 LinkedIn과 메시지에서의 말투도 반영하기 위해 다음 중 하나를 선택해 주세요.
> 1. 최근 LinkedIn 게시물(또는 다른 짧은 업무 관련 글) 2~5개를 여기에 **붙여넣기**하거나,
> 2. 이 폴더에 파일(예: `linkedin-posts.md`, `.txt`, 또는 PDF 내보내기)로 **추가**한 뒤 저장되었다고 알려 주시거나 **continue**(계속)라고 말씀해 주세요. 폴더를 다시 읽겠습니다.
> 3. **skip**(건너뛰기)이라고 답하시면 이력서/자기소개서만 참고합니다(소셜 게시물과 DM에는 **일치도가 낮아집니다**).

사용자가 **붙여넣은** 경우: 날짜가 포함된 **`## User writing samples (launch)`** 섹션을 추가하여 발췌문(다듬은 것)을 넣고 **source: user paste (launch)**라고 표기합니다.

사용자가 **건너뛴** 경우: **`## Launch — LinkedIn prompt`** 아래에 한 줄을 기록합니다: *User skipped LinkedIn samples at launch; writer may ask again before drafting.*

#### 2.5b 디스크에서 글 수집 (우선순위 순)

**목표:** 흩어진 `.md` 파일만이 아니라 **CV, 이력서, 자기소개서**를 주된 보이스 출처로 사용합니다.

1. **범위:** **`{user_dir}`**를 재귀적으로 순회합니다(또는 최상위 폴더 **및** 숨김이 아닌 모든 하위 폴더 — `Documents/`, `resumes/` 등을 찾을 수 있는 최소 깊이). **제외:** `.git`, `node_modules`, `.Trash`, 그리고 사용자 문서가 아님이 분명한 모든 것.

2. **코퍼스 입력에서 항상 무시:**
   - `{user_dir}/CareerLoop/voice-profile.md` (보이스를 추론하려고 이 파일을 읽지 않습니다).
   - 모든 **`CareerLoop/*.json`** (스키마/데이터이며 보이스가 아님).

3. **모든 후보 파일을 분류합니다** (경로 + 이름 + 존재하는 경우 `artifacts-index.json` 기준):
   - **Tier A — 원본 경력 문서(우선):** 이름/경로가 **resume**, **cv**, **curriculum vitae**, **cover**, **letter**, **bio**, **about** 또는 명백한 사용자 업로드 기본 파일명을 암시하는 `*.pdf`, `*.docx`, `*.txt`, `*.md`. **PDF와 DOCX는 반드시 읽어야 합니다.** `profile.md` / ExperienceLibrary를 구성할 때와 같은 방식으로 읽고, **전문 요약 / 프로필**, **자기소개서 본문**(파일에 있는 경우), **대표 불릿 문장**(전체 경력 이력은 아님)을 추출합니다. 서술 없이 불릿 목록만 있는 파일이면 문체 특성(밀도, 수치, 불릿에서의 어조)을 기록합니다.
   - **Tier B — 기타 산문:** 사용자가 쓴 글로 보이는 나머지 `.md` / `.txt`(변경 로그나 무관한 저장소 readme는 제외).
   - **Tier C — 플러그인이 생성한 아티팩트(주의해서 사용):** `artifacts-index.json`에서 `"source": "generated"`인 항목(및 디스크의 해당 파일). **Tier A** 파일이 하나라도 있으면 Tier C를 서술의 **유일한** 근거로 삼지 **않습니다**. 문단 형태의 글을 Tier C만 제공하는 경우에는 사용하되 **Source: generated artifact**로 표기하고 “자연스러운” 보이스에 대한 **낮은 신뢰도**를 표시합니다.

4. **최소 기준:** **어조가 뚜렷이 다른 여러 출처**(예: 격식 있는 자기소개서 vs 캐주얼한 LinkedIn 붙여넣기)를 찾았다면 하나의 보이스로 뭉뚱그리지 **않고** **2.5c**의 다중 컨텍스트 섹션 및/또는 **Open questions**를 사용합니다.

5. **서술이 전혀 없는 경우:** 불릿과 구조만 있더라도 보이스 메모(간결성, 수치, 키워드 밀도)를 작성하고, 문단 수준의 일치를 위해 **`writer`**에 붙여넣은 글이 필요하다고 표시합니다.

#### 2.5c `voice-profile.md` 작성 (구조)

날짜가 포함된 섹션으로 생성하거나 갱신합니다(이력 보존을 위해 이전 날짜 블록을 아래에 남겨 둘 수 있습니다).

1. **`## Launch voice harvest (YYYY-MM-DD)`** (또는 해당 제목을 선호하면 **`## Setup scan (YYYY-MM-DD)`**를 유지하되, 실행마다 날짜가 있는 harvest를 하나씩 사용):
   - 표 **Source files scanned**: **Path**(`{user_dir}` 기준 상대 경로), **Tier**(A/B/C), **Doc type**(résumé / CV / cover / LinkedIn file / other), **Voice notes**(짧게).
   - 첫 번째 마크다운 파일만이 아니라 찾은 **조건에 맞는 모든 파일을 포함**합니다.

2. **`## Voice by context`**(어조가 갈리거나 사용자가 격식체와 캐주얼한 샘플을 모두 제공한 경우):
   - 하위 섹션 예: **`### Applications (résumé / cover letter)`**, **`### Public (LinkedIn)`**, **`### Other`**. 하위 섹션별로 문체, 문장 길이, 유머, CTA를 기록합니다.
   - 어조가 충돌하고 의도가 불분명하면 **`## Open questions`**(불릿 1~4개)를 추가합니다. 자기소개서 vs DM vs 게시물의 기본 보이스, 청중별로 의도한 **여러 페르소나** 등을 다룹니다.

3. **`## Voice quality flags (launch)`** — 솔직한 리스크(구직 실용주의 관점이며 인신공격이 아님):
   - 예: 보수적인 고용주에게 부정적으로 읽힐 수 있는 **비꼼 / 냉소**, **과한 노력** 또는 과장, **전형적인 “AI 티”**(공허한 거창함, 군더더기 연결어, 근거 없는 유행어 나열), **사과 / 얼버무림** 반복, 공개 샘플에 담긴 **정치적이거나 논쟁적인 색채**, **과도한 공개**. 각 항목에 **low / medium / high** 우려 수준과 **이유**를 적습니다. 문제가 없으면: *No major flags from available samples.*

4. 끝에 **선택 사항인 `voice_profile_v1` JSON**: 다중 컨텍스트 섹션이 있을 때 `"tones": { "applications": "…", "public": "…" }`를 포함합니다.

5. **`## Usage guidance for writer`:** **자기소개서** vs **LinkedIn** vs **DM**에 어떤 컨텍스트를 쓸지 기록합니다. 모호하면 넘어가기 전에 이 launch 세션에서 **사용자에게 한 번 묻습니다**.

같은 폴더에 Tier A 이력서/CV가 있다면 플러그인이 생성한 자기소개서 하나만으로 충분하다고 간주하지 **않습니다**. 이 섹션을 위해 **해당 파일들을 읽어 들입니다**.

### 2.6 스토리 코퍼스 초기화

핵심 파일과 보이스 프로필 이후:

1. `{user_dir}/CareerLoop/StoryCorpus.json`이 존재하는지 확인합니다.
2. 전처리 단계로 `mine-stories`를 실행합니다.
   - 최초 launch에서는 전체 추출
   - 이후 launch에서는 증분 추출(새로 생기거나 변경된 소스 파일만)
3. 이제 면접 준비가 이 코퍼스를 행동 면접 스토리의 단일 기준 자료로 사용하므로, 모델이 매번 전체 저널을 다시 읽을 필요가 없음을 설명합니다.
4. 소스 파일이 없거나 부족하면 비어 있는(채울 준비가 된) 코퍼스를 유지하고, 사용자에게 저널/메모/PKM 내보내기 파일이 생기면 추가해 달라고 요청합니다.

### 3. 연동 확인 (선택)

**커넥터 패턴**을 연동마다 적용합니다. 도구가 이 채팅에 이미 있으면 확인만 하고 넘어갑니다. 없으면 연결할지 묻고, 사용자가 Claude 앱의 **Settings → Connectors**에서 직접 연결하도록 안내합니다. 연결 화면이나 로그인 절차를 대신 진행하지 않습니다.

| 연동 | 쓰는 스킬 | 이 채팅에서 확인할 도구 |
|---|---|---|
| **Indeed** (실시간 공고 검색) | `search-jobs` | `search_jobs`, `get_job_details` |
| **Apify** (연봉 데이터) | `salary-research` | Apify 공고·연봉 조회 도구 |
| **Gmail / Microsoft 365 / Google Calendar** (아웃리치·미팅 맥락) | `contact-context`, `follow-up`, `draft-outreach` | 받은편지함 검색, 캘린더 일정 조회 도구 |

- 연결되면 한 줄로 알리고 다음 연동으로 넘어갑니다. 예: "Indeed가 연결되었습니다. 언제든 `/careerloop:search-jobs`를 실행하세요."
- 사용자가 건너뛰면 해당 기능은 연동 없이 동작하는 경로(붙여넣은 공고, 수동 입력)를 쓴다고 알리고 launch를 계속합니다.
- 연결 뒤에도 도구가 보이지 않으면 **새 채팅**을 시작하도록 안내합니다.
- 연결 정보나 비밀 값을 채팅에 붙여넣으라고 요청하지 않고, 공식 커넥터 없이 사이트를 긁어 오지 않습니다.

### 4. 백업 안내 (선택)

구직 폴더를 다른 기기에서도 쓰고 싶다면 Google Drive, OneDrive, Dropbox 같은 데스크톱 동기화 앱으로 `{user_dir}` 폴더를 동기화하거나, 기기를 바꾸기 전에 폴더를 복사해 두도록 안내합니다. 사용자가 건너뛰면 로컬 저장소를 그대로 쓰고 launch를 계속합니다.
