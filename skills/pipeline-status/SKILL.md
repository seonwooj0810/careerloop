---
name: pipeline-status
description: "구직 파이프라인 전체 현황을 표로 정리한다. 진행 중인 지원, 추천·검토 중인 직무, 종료된 결과, 패스한 직무를 섹션별로 보여 주고 pipeline-status.md로 저장한다. 예: \"show my pipeline status\", \"파이프라인 현황 보여줘\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽기 전에 먼저 읽는다.

## 1. 데이터 읽기

`tracker.json`, `recommendations.json`, `passed.json`을 읽는다. 하나라도 없으면 `/careerloop:launch`를 안내하고 멈춘다.

- **지원:** `tracker.json` 요약 행. 종료 건의 기간 계산이 필요할 때만 `detail_file`의 `stage_history[]` 날짜를 읽는다.
- **추천·검토 중:** `recommendations.json`. `priority`가 `high`면 "추천", 아니면 "검토 중"으로 표시한다.
- **패스:** `passed.json`.

메모, 연락처, 전체 단계 이력은 넣지 않는다.

## 2. 섹션 구분

| 섹션 | 포함 |
|---|---|
| 진행 중 | `status`가 applied, phone_screen, interview, offer |
| 집중·추천 | `recommendations.json` 항목 |
| 종료 | accepted, rejected, withdrew, ghosted |
| 패스 | `passed.json` 항목 |

## 3. 작성

`{user_dir}/CareerLoop/pipeline-status.md`에 덮어쓴다.

```
# 구직 파이프라인 — {이름}
생성일 {YYYY-MM-DD} · 진행 중 {n} · 집중 {n} · 종료 {n} · 패스 {n}

## 진행 중 ({n})
| 회사 | 직무 | 우선순위 | 상태 | 지원일 | 후속 조치 | 위치 | 다음 단계 |
|---|---|---|---|---|---|---|---|

## 집중·추천 ({n})
| 회사 | 직무 | 우선순위 | 상태 | 추가일 | 위치 | 다음 단계 |

## 종료 ({n})
| 회사 | 직무 | 결과 | 지원일 | 종료일 | 기간(일) |

## 패스 ({n})
| 회사 | 직무 | 패스일 | 이유 |
```

- 각 섹션은 날짜 최신순으로 정렬한다. 진행 중은 후속 조치일이 지난 건을 맨 위에 두고 ⚠️를 붙인다.
- 공고 링크(`job_link`)가 있으면 직무 이름에 마크다운 링크로 건다.
- 우선순위는 high ★★★, medium ★★, low ★로 표시한다.

## 4. 확인

```
파이프라인 현황 저장 완료 → {user_dir}/CareerLoop/pipeline-status.md
진행 중 {n}건 · 후속 조치 필요 {n}건
```

채팅에는 진행 중 섹션만 보여 준다. 데이터를 지어내지 않는다.
