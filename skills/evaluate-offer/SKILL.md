---
name: evaluate-offer
description: "받은 오퍼를 솔직하게 평가한다. 직무 적합성, 경험 활용도, 보상 공정성, 재직 여부에 따른 위험을 따져 수락·거절·협상·구직 계속 중 하나를 근거와 함께 권하고 OfferContext 파일로 저장한다. 예: \"evaluate my offer\", \"이 오퍼 받아도 될까\"."
---

> **구직 폴더(`{user_dir}`) 확인:** 현재 작업 디렉터리에서 `CareerLoop/` 폴더(또는 한 단계 위·아래)를 찾아 그 폴더가 들어 있는 디렉터리를 `{user_dir}`로 쓴다. 찾지 못하면 경로를 묻고, 그래도 없으면 `/careerloop:launch`를 안내한다.

지원 데이터는 [references/tracker-schema.md](../../references/tracker-schema.md)의 분리 구조를 쓴다. 읽거나 쓰기 전에 먼저 읽는다. 경력 연수는 ExperienceLibrary 날짜로 계산한 값을 쓴다.

**원칙:** 격려보다 솔직하게 말한다. 주장은 사용자 파일이나 명시한 벤치마크에 근거한다. 최근에 불합격했거나 결정이 임박했으면 정확성은 지키되 표현을 부드럽게 한다. 결정은 사용자가 한다.

## 1. 오퍼 지원 건 찾기

`profile.md`, `ExperienceLibrary.json`, `tracker.json`을 읽는다. 없으면 `/careerloop:launch`를 안내한다.

`tracker.json`에서 `status`가 `offer`인 행을 찾는다. 여러 개면 어느 건인지 묻고, 없으면 `/careerloop:track-application`으로 오퍼를 먼저 기록하라고 안내한다. 그 지원 건의 상세 파일(`stage_history[]`, `notes[]`)만 읽는다.

## 2. 상황 판정

| 시나리오 | 판단 근거 |
|---|---|
| A: 재직 중 | `profile.md`의 `## Employment Context`, 상세 메모, 사용자 메시지 |
| B: 구직 중 | 무직, 생활 자금 여유 기간(runway) 언급 |
| C: 불분명 | 위로도 모르면 A/B를 가르는 질문 하나만 한다 |

## 3. 오퍼 조건

요약 행(`salary_range`, `offer`, `next_step`)과 상세 메모에서 기본급, 보너스, 지분, 복리후생, 마감일을 모은다. 빠진 핵심 항목만 묻는다.

## 4. 시장 벤치마크

직무·레벨·지역·회사 유형으로 보상 범위를 찾는다. 검색 도구나 Apify 커넥터가 있으면 쓰고, 없으면 보수적인 추정과 함께 신뢰도(Preliminary, Directional, Moderate, High)를 밝힌다.

## 5. 평가 보고서

```
## Offer Evaluation
{Company} · {Role} · 시나리오 {A|B|C} · 신뢰도 {level}

### 직무 적합성
{커리어 방향 대비 전진 / 수평 / 후퇴}

### 경험 활용도
- 잘 쓰이는 것: {자격, 경력 단위}
- 덜 쓰이는 것: …
- 오퍼가 활용하지 못하는 것: …

### 보상 공정성
판정: {below_market | at_market | above_market | borderline}
근거: {범위 또는 백분위}

### 상황별 위험
{A: 이직 위험, 미확정 보상, 관계 자본 / B: 자금 압박, 임시방편 위험}

### 레버리지 포인트
1. {중앙값 이상을 요구할 근거와 출처}

### 권고
{accept | decline | negotiate | continue_searching}: {근거와 연결된 이유}

### 더 정확해지려면
{빠진 데이터와 구하는 방법}
```

## 6. 저장

`{user_dir}/CareerLoop/offer-context-{application_id}.json`에 저장한다.

```json
{
  "schema": "offer_context_v1",
  "as_of": "YYYY-MM-DD",
  "application_id": "",
  "company": "",
  "role": "",
  "scenario": "A|B|C",
  "offer_details": { "base": "", "bonus": "", "equity": "", "benefits_notes": "", "deadline": null },
  "compensation_benchmark": { "currency": "", "market_range": { "low": "", "median": "", "high": "" }, "confidence": "", "notes": "" },
  "leverage_points": [ { "rank": 1, "claim": "", "evidence": "" } ],
  "fairness_verdict": "",
  "recommendation": ""
}
```

저장에 실패하면 저장된 척하지 않고 보고서와 JSON을 코드 블록으로 보여 준다.

사용자가 원할 때만 트래커에 기록한다. 상세 파일 `notes[]`에 `[offer] evaluation: {verdict} — {recommendation}`를 추가하고 요약 행 `notes_count`를 맞춘다. 협상을 권했다면 레버리지 포인트로 협상 메시지 초안을 함께 쓸지 묻는다.
