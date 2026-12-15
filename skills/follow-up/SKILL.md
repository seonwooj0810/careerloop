---
name: follow-up
description: "회사별 응답 기간을 기준으로 진행 중인 지원 건의 후속 조치 우선순위를 정하고, 필요한 건에는 바로 보낼 수 있는 후속 메시지를 사용자 말투로 쓴다. 예: \"follow up on my applications\", \"what needs a follow-up\", \"후속 연락할 곳 알려줘\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽거나 쓰기 전에 먼저 읽는다. 경력 연수를 말할 때는 ExperienceLibrary 날짜로 계산한 값을 쓴다.

## 1. 진행 중인 지원 건

`tracker.json` 요약 행에서 `status`가 `accepted`, `rejected`, `withdrew`, `ghosted`가 아닌 건을 모은다. 분류에는 요약 행(`date_applied`, `latest_stage`, `latest_stage_date`, `follow_up_date`, `notes_count`, `contacts_file`)만 쓰고, 상세 파일은 메시지가 필요한 건만 연다.

## 2. 회사별 응답 기간

`{user_dir}/CareerLoop/company-windows.json`을 읽는다. 없으면 아래 기본값으로 만든다.

```json
{
  "companies": {},
  "size_tier_fallbacks": {
    "startup":     { "typical_first_response_days": { "min": 3,  "max": 14 }, "follow_up_after_days": 10 },
    "mid_market":  { "typical_first_response_days": { "min": 7,  "max": 21 }, "follow_up_after_days": 14 },
    "enterprise":  { "typical_first_response_days": { "min": 14, "max": 42 }, "follow_up_after_days": 21 }
  }
}
```

목록에 없는 회사는 지원자 후기(Glassdoor, Blind, Reddit 등)를 웹 검색해 첫 연락까지 걸리는 일수와 적절한 후속 시점을 찾아 `companies`에 저장한다(`researched_at`, `typical_first_response_days`, `follow_up_after_days`, `size_tier`, `process_notes`, `sources`). 근거가 부족하면 규모별 기본값을 쓰고 그렇게 기록한다. 90일이 지나지 않은 항목은 다시 조사하지 않는다.

## 3. 분류

- `days_elapsed` = 오늘 − `date_applied`, `window_max` = 회사의 `typical_first_response_days.max`
- 전화 스크리닝·면접 단계는 `latest_stage_date` 기준 경과일로 판단한다(접점 사이 보통 3–7일).

| 상태 | 조건 |
|---|---|
| within_window | 경과일 ≤ `window_max`의 75% |
| approaching | 75% 초과, `window_max` 이하 |
| overdue | `window_max` 초과, 1.5배 이하 |
| critical | 1.5배 초과 |

추가로 표시한다.

- **감사 메시지:** 최근 7일 안에 면접이 있었고 상세 파일 `notes[]`에 감사 메시지 기록이 없으면 0–2일은 due, 3–7일은 overdue
- **오퍼 마감:** `offer.deadline`까지 3일 이하

## 4. 리포트

critical → 오퍼 마감 → 감사 메시지 → overdue → approaching → within_window 순으로 보여 준다.

```
후속 조치 대기열 — {today}
심각 {n}건 · 초과 {n}건 · 임박 {n}건

🔴 {Company} — {Role} ({days}일 경과 · 응답 기간 {max}일)
   마지막 활동: {요약}. {지금 할 행동 한 문장}
📬 {Company} — {Role} 감사 메시지 필요 (면접 {n}일 전)
🟢 {Company} — {Role} 후속 시점: {follow_up_date}
```

모두 기간 안이면 "아직 후속 조치할 항목이 없습니다"라고 알린다. 기간 안의 건에는 메시지를 쓰지 않는다.

## 5. 후속 메시지 작성

overdue, critical, 감사 메시지 대상마다 쓴다.

1. **수신자:** 요약 행의 `contacts_file`에서 이 지원 건(`application` 레이블 일치) 연락처 중 단계에 맞는 사람을 고른다(지원 후는 리크루터, 감사는 면접관). 없으면 이름을 지어내지 않고 중립적인 인사를 쓴다.
2. **사실 근거:** 상세 파일의 `notes[]`, `stage_history[]`에서 1–3개만 쓴다. 지어내지 않는다.
3. **말투 사전 점검(세션당 한 번):** `voice-profile.md`의 `## User writing samples`에 발췌가 없으면 LinkedIn 게시물이나 짧은 글 2–5개를 요청하고, 건너뛰면 중립 말투(일치도 low)로 쓴다.
4. **작성:** 직접적이되 아첨하지 않는 어조로 이메일 본문 3–5문장과 제목을 쓴다. LinkedIn이 맞으면 짧은 버전도 낸다. 이메일·캘린더 커넥터가 있고 사용자가 조회를 승인하면 이전 대화 맥락을 반영한다.

## 6. 발송 기록

"보낸 메시지마다 'sent {회사명}'이라고 답해 주시면 기록하겠습니다"라고 안내한다. 확인되면 tracker-schema의 다중 파일 규칙대로 함께 갱신한다.

- 연락처 파일: 해당 연락처 `interactions[]`에 `{ "date", "type": "email | linkedin", "notes": "Follow-up sent" }` 추가(연락처가 없으면 건너뜀)
- 상세 파일: `notes[]`에 발송 기록 추가 후 요약 행 `notes_count` 갱신
- 요약 행: `follow_up_date` = 오늘 + `follow_up_after_days`, `next_step` = "Await response to follow-up"
