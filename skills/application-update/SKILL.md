---
name: application-update
description: "트래커 기록이 바뀐 직후 실행한다. 방금 쓴 지원 기록이 여러 파일에 걸쳐 일관된지 점검하고, 확정 결과가 쌓이면 패턴 분석을 권한다."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

`track-application`이 `tracker.json`을 쓴 직후 같은 턴에 실행한다. 지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다.

## 1. 방금 쓴 기록 점검

`tracker.json` 요약 행을 읽고, 방금 바뀐 지원 건만 확인한다.

- `detail_file`이 실제로 있는지
- `notes_count`, `stage_count`가 상세 파일 배열 길이와 같은지
- `latest_stage`, `latest_stage_date`가 `stage_history`의 마지막 항목과 같은지
- `contacts_file`이 있으면 `contact_count`가 이 지원 건 연락처 수와 같은지

어긋나면 어느 파일의 어느 필드인지 말하고, tracker-schema의 쓰기 규칙대로 관련 파일을 함께 고친다. `tracker.json`만 따로 고치지 않는다.

## 2. 권유

- 확정 결과(`outcome`이 `pending`이 아닌 건)가 5, 10, 15건이거나 그 뒤 10의 배수면 `/careerloop:pattern-analysis`를 권한다.
- `search_performance.as_of`가 14일보다 오래됐고 새 결과가 기록됐으면 같은 권유를 한다.

## 3. 출력

```
지원 업데이트 확인 완료 · 확정 결과 {n}건
{필요하면 권유 한 줄}
```

이 스킬은 점검과 권유만 한다. 패턴 분석을 실제로 실행하지 않았으면 가중치가 바뀌었다고 말하지 않는다.
