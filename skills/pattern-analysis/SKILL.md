---
name: pattern-analysis
description: "지원 결과를 분석해 어떤 이력서·경험·직무가 다음 단계로 이어졌는지 찾고, ExperienceLibrary 가중치와 검색 성과 요약을 갱신한다. 예: \"what's working in my search\", \"지원 결과 패턴 분석해줘\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽거나 쓰기 전에 먼저 읽는다.

## 1. 데이터 기준

`tracker.json` 요약 행의 `outcome`을 센다. 결과가 확정된 건(phone_screen, interview, offer, rejected, inactive)이 3건 미만이면 "아직 분석할 결과가 충분하지 않습니다. `/careerloop:track-application`으로 결과를 계속 기록해 주세요"라고 안내하고 멈춘다.

| 결과가 있는 건 | 신뢰도 |
|---|---|
| 5 미만 | Preliminary: 관찰만 |
| 5–15 | Directional: 모든 발견을 낮은 신뢰도로 표시 |
| 15–30 | Moderate: 가중치 조정 가능 |
| 30 이상 | High |

## 2. 전체 이력 로드

단계·타임라인·메모 분석은 상세 파일에만 있다. 요약 행만으로 분석하면 패턴이 있어도 0건으로 나온다. 모든 행의 `detail_file`을 읽어 `stage_history[]`와 `notes[]`를 가져온다(`stage_count`와 `notes_count`가 모두 0인 행만 건너뛴다). `artifacts-index.json`과 `ExperienceLibrary.json`도 읽는다.

## 3. 분석

- **이력서별:** 어떤 아티팩트(`source_units`, `ats_score`)가 전화 스크리닝 이상으로 갔고 어떤 것이 응답이 없었나. 진행과 관련된 ATS 점수 기준이 보이나.
- **경험 단위별:** 진행된 아티팩트에 자주 나온 단위, 정체된 아티팩트에만 나온 단위.
- **직무·시장:** 전환율이 좋은 직무 유형, 회사 규모, 산업, 지역·근무 형태. 반복해서 막히는 단계.
- **타임라인:** 직무·회사 규모별 첫 응답까지 평균 일수, 단계별 이탈.

## 4. 갱신

- `ExperienceLibrary.json`의 `performance_weights`: 진행된 아티팩트에 자주 나온 단위는 올리고(최대 1.0), 정체된 쪽에만 나온 단위는 내리고(최소 0.1), 데이터가 없으면 0.5를 유지한다. 데이터가 3개 미만인 단위는 크게 바꾸지 않는다. 바꿀 때마다 `weight_update_log`에 `unit_id`, `old_weight`, `new_weight`, `rationale`, `updated_at`을 남긴다.
- `tracker.json` 최상위 `search_performance`: `as_of`, `top_performing_role_types`, `top_performing_industries`, `top_performing_company_sizes`, `avoid_signals`.

## 5. 보고

```
패턴 분석 완료 · 신뢰도 {level} (결과가 있는 지원 {n}건)

가중치 갱신
  상향 {n}개: {직책 @ 회사, 근거}
  하향 {n}개: …
  유지 {n}개 (데이터 부족)

잘 되는 것: {직무 유형, 산업}
피할 신호: {목록}
```

아티팩트와 경력 단위는 ID가 아니라 파일명과 "직책 @ 회사"로 부른다. 트래커에 없는 상관관계를 지어내지 않고, 낮은 신뢰도의 발견을 확정처럼 말하지 않는다. 다음 단계로 `/careerloop:tailor-resume`에서 갱신된 가중치를 쓸 수 있다고 안내한다.
