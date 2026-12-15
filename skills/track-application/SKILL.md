---
name: track-application
description: "지원 기록을 남기거나 갱신한다. 새 지원, 단계 변경, 연락처, 면접, 오퍼, 최종 결과를 대화에서 뽑아 트래커에 기록한다. 예: \"I applied to\", \"got a callback from\", \"지원했어\", \"면접 잡혔어\", \"불합격 연락 받았어\". /careerloop:track-application으로도 호출한다."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 필드 정의와 쓰기 규칙은 그 문서를 따르며, 읽거나 쓰기 전에 먼저 읽는다. `notes`, `stage_history`, `contacts`는 `tracker.json` 행에 넣지 않는다.

묻기 전에 사용자가 말한 내용에서 최대한 뽑는다. 새 기록의 필수 항목은 `company`, `role`, `status`이며 빠지면 회사와 직무만 묻는다.

## 1. 이벤트 분류

`tracker.json`에서 `id`(없으면 `previous_ids`)로 행을 찾는다. 한 메시지가 여러 이벤트를 담을 수 있으니 해당하는 것을 모두 처리한다.

| 사용자가 말한 것 | 처리 |
|---|---|
| 아직 지원 안 한 관심 직무 | 2a. 검토 중 |
| 새 지원 | 2. 새 지원 |
| 콜백, 스크리닝, 면접, 불합격 | 3. 단계 갱신 |
| 회사 사람 언급, 연락 주고받음 | 4. 연락처 |
| 면접 예정·후기 | 5. 면접 |
| 오퍼 | 6. 오퍼 |
| 최종 결과 | 7. 결과 |
| 사용한 이력서·자소서 언급 | 요약 행 `artifacts[]`에 `artifacts-index.json` 파일명 연결 |

같은 회사의 기존 기록이 있으면 새 직무인지 기존 건 갱신인지 먼저 확인한다.

## 2. 새 지원

모두 하거나 아무것도 하지 않는다.

1. **id:** `app-<company-slug>-<role-keywords>`(예: `app-hex-senior-pm`). 슬러그는 소문자, 영숫자 외 문자는 하이픈 하나로. UUID, 일련번호, 날짜 접미사는 쓰지 않는다.
2. **라벨:** `application` = `"<company> — <role>"`
3. **상세 파일:** `applications/<id>.json`에 현재 단계 하나가 든 `stage_history`와 `notes`를 쓴다.
4. **요약 행:** 스칼라 값, `detail_file`, `notes_count`, `stage_count`, `latest_stage`, `latest_stage_date`, `outcome: "pending"`을 추가한다.
5. **follow_up_date:** 사용자가 날짜를 말하지 않았으면 `company-windows.json`의 `follow_up_after_days`를 더한다. 회사가 없으면 지원자 후기를 검색해 저장하고, 근거가 없으면 스타트업 +10일, 중견 +14일, 대기업 +21일을 쓴다.

### 2a. 검토 중인 직무

`recommendations.json`의 `recommendations[]`에 `status: "considering"`으로 넣는다(`tracker.json`과 `pipeline_summary`에는 넣지 않는다). 나중에 지원하면 2번 절차로 옮기고, 포기하면 `passed.json`의 `passed[]`로 옮긴다(`date_passed`, `decision_notes`).

## 3. 단계 갱신

상세 파일 `stage_history[]`에 항목을 추가하고(기존 항목은 바꾸지 않는다), 새 정보가 있으면 `notes[]`에도 추가한다. 요약 행의 `status`, `stage_count`, `latest_stage`, `latest_stage_date`, `notes_count`, 필요하면 `follow_up_date`, `next_step`을 맞춘다.

## 4. 연락처

`contacts/<company-slug>.json` 파일 하나를 회사의 모든 지원이 공유한다. 요약 행의 `contacts_file`을 쓰고, 없으면 `contacts/`에서 이 회사 파일을 찾아 재사용한다. 그래도 없으면 새로 만들고 요약 행에 `contacts_file`을 넣는다.

- 같은 `name`과 같은 `application` 라벨의 항목이 없으면 추가한다(`title`, `relationship`, `notes`, `interactions: []`).
- 대화·통화·이메일·미팅은 `interactions[]`에 `{ "date", "type", "notes" }`로 추가한다.
- 쓴 뒤 파일 전체 `contact_count`와 요약 행 `contact_count`(이 지원 건 항목 수)를 다시 센다.
- 추천을 받았다면 요약 행 `referral`에 이름과 관계를 넣는다. 이메일이나 LinkedIn은 묻지 않는다.

## 5. 면접

- **예정:** `stage_history[]`에 `stage: "interview"`, `interview_type`, `interviewers`, `post_notes: null`로 추가하고 요약 행을 맞춘다. `follow_up_date`는 면접 날짜로 둔다.
- **후기:** 해당 항목의 `post_notes`를 채우고 `notes[]`에 `Post-interview: …`를 추가한다. 새 면접관은 4번으로 연락처에 넣는다. 감사 메시지를 아직 안 보냈으면 `follow_up_date`를 2일 뒤, `next_step`을 "Send thank-you note"로 둔다.

## 6. 오퍼

오퍼 단계를 추가하고 `status`를 `offer`로 둔다. 사용자가 말한 내용만 요약 행 `offer`(`base`, `bonus`, `equity`, `benefits_notes`, `deadline`, `decision`)에 넣고, 마감일이 있으면 `follow_up_date`로 둔다. 기록 후 `/careerloop:evaluate-offer`로 평가할지 묻는다.

## 7. 결과

| 사용자가 한 말 | status | outcome |
|---|---|---|
| 수락 | accepted | hired |
| 불합격 | rejected | rejected |
| 철회 | withdrew | withdrew |
| 무응답 | ghosted | rejected |

상세 파일에 마지막 단계를 추가하고, 요약 행의 `status`, `outcome`, `outcome_notes`와 개수·최신 단계 필드를 맞춘다. 확정 결과가 5, 10, 15건이거나 그 뒤 10의 배수가 되면 `/careerloop:pattern-analysis`를 권한다.

## 8. 마무리

- 쓸 때마다 `tracker.json`의 `pipeline_summary`를 다시 계산한다(제출된 지원만).
- 턴을 끝내기 전에 모든 `detail_file`이 있는지, 개수와 `latest_stage`가 상세 파일과 맞는지 확인한다.
- 이어서 `/careerloop:application-update` 절차로 다음 행동 안내를 갱신한다.

```
기록 완료: {Company} — {Role}
상태: {status} · 후속 조치: {date}
{연락처 변경이 있으면 한 줄}
```
