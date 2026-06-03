# spec_iec_category — IEC 문서 카테고리 분류 및 적용범위 데이터 구축

- 문서유형: 요구사항 정의(spec)
- 작성일: 2026-05-30
- 작성자: kimghw (한국선급, KR)
- 상태: 초안(draft) — 본 spec 승인 후 데이터 구축 착수
- 네이밍: CLAUDE.md 규칙(접두사 `spec_`)에 따라 `iec_category_spec.md` → `spec_iec_category.md`로 명명

---

## 1. 목적

- 모든 IEC 발행 표준을 리스트업하고, 문서마다 1~5단계 분류 카테고리(기기 기능 중심)와 적용범위(정격 파라미터 + 표준 선택 결정축)를 구조화 데이터로 구축한다.
- 최종적으로 "기기/조건이 주어지면 어떤 IEC 표준이 적용되는지, 그 표준이 어떤 정격 범위를 규정하는지"를 조회 가능한 데이터셋을 만든다.
- KR 형식승인·선급검사 실무(예: `GC-01-K_2025` 지침)에서 전기기기별 적용표준·정격범위 판단의 기준 데이터로 활용한다.

---

## 2. 배경 및 선행 자료

- 선행 작업(`interactive/질문관리체계.md` Q3~Q5)에서 IEC/ISO 선박·해양 전기 적용범위와 "표준 선택 결정축 9개" taxonomy, 적용범위 lookup JSON을 이미 정의했다.
- **주의**: 위 선행 산출물(`knowledge/IEC_ISO_표준선택_결정축_taxonomy.md`, `knowledge/IEC_ISO_전기설비_적용범위_lookup.json` 등)은 **사용자가 의도적으로 삭제**하여 현재 워크스페이스에 없다(유실 아님). 따라서 본 작업은 **복원 없이 처음부터 재생성**한다. 단, 위 선행 작업에서 확정된 핵심 사실(결정축 9개, 전류=비선택축 등)은 본 spec에 계승한다. (→ §11 오픈이슈 O-1 해소)
- 선행 작업의 핵심 확정 사실(본 spec에 계승):
  - 표준 선택의 정량 축 = 전압(V/kV), 크기(m/GT), 전력정격(W/kVA)
  - **전류(A)는 표준 선택축이 아니다**(`current_is_not_a_selector`). 단, 전류는 "기기 정격 파라미터"로는 핵심 항목이다. 본 spec은 이 둘을 분리해 다룬다(§6 참조).

---

## 3. 범위(Scope)

- 대상: **모든 IEC 발행 표준 — 전 분야 전수**(약 1만건+, IS·TS·TR·PAS 등 포함). [확정]
- 전수가 최종 목표이며, 규모가 크므로 **우선순위 Tier로 완성 순서만 정해 단계 진행**한다(범위 축소 아님). Tier 정의는 §8.
- 포함: IEC 단독 표준, IEC/ISO 공동표준(예: ISO/IEC) 중 IEC 측 발행분.
- 본 spec 1차 제외(별도 관리): ISO 단독표준, IECEE/IECEx 등 적합성평가 스킴 문서, 국가표준(KS·IEC 채택본). 단, 식별 필드에 "대응 KS/ISO" 교차참조는 선택적으로 기록.

---

## 4. 산출물(Deliverables)

- D1. **마스터 데이터셋** `context/iec_catalog_master.json`
  - 문서 1건 = 레코드 1개. 식별 정보 + 5단계 분류 + 적용범위(정격/결정축) + 출처/검증 메타.
- D2. **분류 체계 사전** `context/iec_category_taxonomy.json`
  - 5단계 카테고리의 코드/명칭 마스터(분류값 표준화·중복방지용 controlled vocabulary).
- D3. **정격 파라미터 사전** `context/iec_rating_parameters.json`
  - 기기군별 정격 파라미터 정의(어떤 기기는 어떤 정격 항목을 갖는지의 템플릿).
- D4. **인덱스/요약** `context/iec_catalog_index.md`
  - 사람이 읽는 목차(Tier·TC·기기군별 진행현황, 건수, 미검증 목록).
- 포맷: 1차 데이터는 JSON(기계 조회용), 요약은 MD. JSON 스키마는 §9.

---

## 5. 분류 모델 — 패싯(다축) 분류

- **분류 모델 = 패싯(다축).** 단일 트리로는 IEC 전수(특히 수평표준 EMC·IP·용어)를 담을 수 없으므로, 기능 트리(F1)를 1차로 두고 직교 facet(F2~F5)과 메타(ICS·TC)를 병용한다. (사용자 확정 / 근거: `interactive/IEC_분류축_종합검토.md`)
- controlled vocabulary는 **D2 사전(`context/iec_category_taxonomy.json`)**. 모든 facet 값은 사전에서만 선택(자유기입 금지).

### 5-1. F1 기능 트리 (1차, 5단계)

| 단계 | 이름 | 의미 | 예시 |
|---|---|---|---|
| L1 | 대분류(Domain) | 기능 대영역(8개) | PWR / EQP / CTL / ICT / SAF / MED / APP / MOB |
| L2 | 기기군(Group) | 기능 묶음 | EQP-04 저압개폐 / EQP-02 변압기 / MOB-01 선박전기설비 … |
| L3 | 기기종류(Type) | 구체 기기 부류 | 저압개폐기기 / 전력변압기 / 선박용 케이블 |
| L4 | 세부기능·형식(Subtype) | 형식/기능 변형 | 회로차단기(MCCB) / 건식변압기 / 1kV·3kV 케이블 |
| L5 | 표준 파트·세부(Part) | 파트/세부 구분 | Part 2: 회로차단기 / Part 350 |

- **L1 대분류 8개(사용자 확정):**
  - `PWR` 전력·에너지 / `EQP` 전기기기·부품 / `CTL` 제어·자동화·계측 / `ICT` 전자·정보·통신 / `SAF` 안전·환경·공통(수평표준 주거주지) / `MED` 의료·계측응용 / `APP` 가전·생활기기 / `MOB` 교통·이동체(선박·해양·철도·전기차·항공)
- 운영 규칙: L1~L2는 D2 값 선택, L3~L5는 표준별 기입(가능하면 D2 examples 준수). 다기능 표준은 대표 기능으로 1차 배정, 부가 기능은 `secondary_categories[]`로 보조 표기. L5는 파트표준만, 단일권은 `null`.

### 5-2. 보조 facet (직교축)

| Facet | 묻는 질문 | 값(D2) | 구조 |
|---|---|---|---|
| **F2 적용환경** | 어디에 적용 | 선박·해양 / 폭발위험 / 의료 / 철도 / 가정 / 산업 / 일반 … | 다중 태그 |
| **F3 표준성격**(필수) | 문서 성격(Guide 104) | 수평-기반 / 수평-그룹 / 수직-제품 / 시스템·설치 | 1값 |
| **F4 문서형식** | 규범력 | IS / TS / TR / PAS / Guide | enum |
| **F5 표준목적** | 문서가 하는 일 | 용어 / 시험 / 제품요구 / 안전 / 설치 … | 다중 태그 |

- **F3(수평/수직)이 핵심**: 기능 트리에 못 들어가는 수평표준(EMC·IP·용어)을 제자리에 둔다.
- **F2는 결정축 installation_type의 승격**(§6-B와 연계). 선박·해양은 MOB(L1)와 F2 양쪽에 중복 표기 허용(KR 선박 교차조회).
- **TC/SC·ICS는 분류축 아님 → 메타 필드**(완전성 점검·외부호환). ICS 코드는 §7 식별 메타에 기록.

---

## 6. 적용범위(Scope) — 두 축 분리 정의

문서마다 "적용범위"를 아래 **두 종류로 분리**해 기록한다. (사용자 결정: 정격+결정축 둘 다)

### 6-A. 정격 파라미터(Rating Parameters) — "그 표준이 무엇을 규정/정격하는가"

- 기기 사양 관점. 사용자 예시("차단기→전압/전류")가 여기 해당.
- 기기군별로 정격 항목 집합이 다르므로 **D3 정격 파라미터 사전**을 템플릿으로 사용.
- 각 항목은 `{ 파라미터, 값/범위, 단위, 근거(조항) }` 형태로 기록. 표준이 규정하는 범위가 있으면 범위를, 정격 항목만 정의하면 항목명을 기록.
- 기기군별 정격 파라미터 예시(시드, D3에서 확정·확장):

| 기기군 | 정격 파라미터(예) |
|---|---|
| 개폐·보호기기(차단기/접촉기) | 정격절연전압 Ui, 정격사용전압 Ue, 정격전류 In, 정격차단용량 Icu/Ics/Icn, 정격단시간내전류 Icw, 극수, 정격주파수, 사용범주(AC-3 등), 보호등급 IP |
| 전력변압기 | 정격용량(kVA/MVA), 1차/2차 정격전압, 정격주파수, 결선·벡터군, 단락임피던스(%), 절연등급, 냉각방식, 탭범위 |
| 회전전기기계(전동기/발전기) | 정격출력(kW), 정격전압, 정격전류, 정격주파수, 극수/회전수, 역률, 효율등급(IE), 절연등급, 보호등급 IP, 사용종별(S1~) |
| 전력케이블 | 정격전압 U0/U, 도체단면적(mm²), 도체재질, 허용전류, 절연재질, 난연·내화등급 |
| 스위치기어·배전반 | 정격전압, 정격전류(메인/분기), 정격단시간내전류 Icw, 정격피크내전류 Ipk, 보호등급 IP, form 구분 |
| 계측·변성기·계전기 | 정격1차/2차 전압·전류, 변성비, 정확도등급, 정격부담(VA), 정격주파수 |

### 6-B. 표준 선택 결정축(Decision Axes) — "어떤 조건에서 이 표준이 적용되는가"

- 표준 적용 여부 판단 관점. 선행 작업(Q4)의 **9개 결정축** 계승.
  1. 설치물 유형(installation type) — primary  *(→ 분류축 F2 적용환경으로 승격, §5-2. 결정축에도 값은 유지)*
  2. 선박 크기(m/GT) — primary
  3. 전압대(voltage band, V/kV) — primary
  4. 주파수(Hz) — secondary
  5. 시스템 유형/접지(system type & earthing) — secondary
  6. 선체 재질(hull material) — secondary
  7. 위험구역(hazardous area / zone) — secondary
  8. 기기 기능(equipment function) — secondary
  9. 용도/적용(application/use) — secondary
- 각 축은 `{ 값/경계, 원문근거(VERBATIM), primary|secondary }`로 기록.
- **전류(A) 취급 — 표준별 차등(검증결과 반영).** 기본은 선택축 아님이나 일부 표준은 전류가 Scope 경계다. 레코드마다 `current_is_scope_selector`(boolean)로 명시.
  - `false`(대부분): 예 60947-2(차단기, Scope에 "whatever the rated currents" 명시), 62271-1, 60092-3xx.
  - `true`(예외): 예 60898-1(가정용, 전류 ≤125 A·차단 ≤25 kA가 Scope 경계).
- 정량 경계는 전압·크기·전력정격(+ 위 예외 시 전류)으로 표기.

### 6-C. 원문 Scope

- 표준의 Scope/Field of application 원문을 `scope_text`에 그대로(요약·번역 금지) 보관하고, 확보 수준을 `scope_text_quality`(`verbatim`/`verified-summary`/`unverified`)로 표기, 출처를 명시. 한글 요약이 필요하면 `scope_summary_ko`에 별도 기록(원문과 분리).

---

## 7. 데이터 항목(필드) 정의

- 식별(Identity)
  - `doc_id`(예: "IEC 60947-2"), `series`, `part`, `edition`, `year`, `status`(active/withdrawn/superseded), `doc_type`(IS/TS/TR/PAS), `title_en`, `title_ko`
  - `tc_sc`(예: "TC 121/SC 121A"), **`ics`**(예: "29.130.20"), `replaces`/`replaced_by`, `related`(관련 표준), `corresponding_ks_iso`(선택)
- 분류(Category, 패싯): `category.f1{L1~L5}`, `secondary_categories[]`, **`f2_environment[]`**, **`f3_nature`**(수평/수직, 필수), **`f4_doc_type`**, **`f5_purpose[]`**
- 적용범위(Scope): `rating_parameters[]`(6-A), `decision_axes{}`(6-B), `scope_text`, `scope_text_quality`, `scope_summary_ko`, `current_is_scope_selector`
- 출처/검증(Provenance): `source.url`, `source.accessed`, `source.type`(webstore/preview/secondary), `verification.status`(verified/unverified/conflicted), `verification.note`
- 진행관리(Ops): `tier`(1/2/3), `completeness`(stub/partial/complete), `last_updated`

---

## 8. 작업 방법론 (전수 대응 — 단계적 + 멀티에이전트)

### 8-1. 마스터 리스트 확보

- 1차 출처: IEC 공식 카탈로그(webstore.iec.ch), TC/SC 목록(약 200개 TC). TC→SC→표준 시리즈 순으로 골격을 잡아 **완전성(빠진 문서 없음)**을 보장.
- 각 표준의 Scope 원문은 webstore 표준별 페이지(Scope/Abstract) 또는 공개 미리보기(iTeH/VDE 등)에서 VERBATIM 확보.

### 8-2. 우선순위 Tier (완성 순서)

- **Tier 1 (선착수)**: KR 형식승인·선박전기 직접관련.
  - 예: IEC 60092 시리즈, 60034, 60076, 60947, 60898, 61439, 60533, 61892, 60945, 60079, 60364, 62271, 61558, 60502/60228, 62040, 60896, 60255, 61869.
- **Tier 2**: 일반 전력·전기기기 전반(TC 2·14·17·20·32·64·77·99 등).
- **Tier 3**: 전자·정보·통신·의료·가전 등 잔여 전 분야.
- 각 Tier 내부는 §5 기기군(L2) 단위로 묶어 진행.

### 8-3. 멀티에이전트 패턴 (선행 Q3~Q5 계승)

- 조사 에이전트(병렬): TC/기기군 단위로 분담하여 리스트업 + 분류 + 정격/결정축 + 원문 Scope 수집.
- 독립 검증 에이전트(병렬): 1차 산출의 분류 적정성·정격값·원문 일치 여부를 공식 출처에서 재확보·대조. 불일치는 `conflicted`로 표기하고 정정 근거 기록.
- 산출은 D2(분류 사전)·D3(정격 사전)을 먼저 합의·고정한 뒤 D1(마스터)에 채워 일관성 확보.

### 8-4. 출처·검증 규칙 (필수)

- 원문 우선(VERBATIM), 요약·추론 금지. 번역은 별도 필드.
- 미확인 항목은 비우지 말고 `unverified` 명시. 표준 내부 불일치(제목 vs 본문 등)는 양쪽 기록 후 규범 본문 우선 해석.
- 모든 정량 경계·정격값은 출처 조항(clause)까지 명시.

---

## 9. 데이터 포맷 — JSON 스키마(레코드 예시)

```json
{
  "doc_id": "IEC 60947-2",
  "series": "IEC 60947",
  "part": "2",
  "edition": "5.0",
  "year": 2019,
  "status": "active",
  "doc_type": "IS",
  "title_en": "Low-voltage switchgear and controlgear - Part 2: Circuit-breakers",
  "title_ko": "저압 개폐장치 및 제어장치 - 제2부: 회로차단기",
  "tc_sc": "TC 121/SC 121A",
  "ics": "29.130.20",
  "replaces": "IEC 60947-2:2016",
  "category": {
    "f1": {"L1": "EQP", "L2": "EQP-04", "L3": "저압개폐기기", "L4": "회로차단기(MCCB/ACB)", "L5": "Part 2"},
    "secondary_categories": ["EQP-05"],
    "f2_environment": ["일반", "산업"],
    "f3_nature": "vertical_product",
    "f4_doc_type": "IS",
    "f5_purpose": ["제품요구사항"]
  },
  "scope": {
    "rating_parameters": [
      {"param": "정격사용전압 Ue", "value": "≤1000 V AC / ≤1500 V DC", "unit": "V", "clause": "Scope", "is_scope_selector": true},
      {"param": "정격전류 In", "value": "제조자 정격(무관)", "unit": "A", "clause": "Scope", "is_scope_selector": false},
      {"param": "정격차단용량", "value": "Icu/Ics", "unit": "kA", "clause": "본문"}
    ],
    "decision_axes": {
      "installation_type": {"value": "회로차단기", "source": "Scope", "rank": "primary"},
      "voltage_band": {"value": "≤1000 V AC / ≤1500 V DC", "source": "Scope", "rank": "primary"}
    },
    "current_is_scope_selector": false,
    "scope_text": "<webstore Scope 원문 그대로>",
    "scope_text_quality": "verbatim",
    "scope_summary_ko": "<선택적 한글요약>"
  },
  "source": {"url": "https://webstore.iec.ch/...", "accessed": "2026-05-30", "type": "webstore"},
  "verification": {"status": "verified", "note": ""},
  "tier": 1,
  "completeness": "complete",
  "last_updated": "2026-05-30"
}
```

---

## 10. 완료 기준(Acceptance Criteria)

- 분류: 모든 레코드가 F1 `L1~L2`(+가능 시 L3~L5)와 **F3 표준성격(필수)**을 controlled vocabulary 값으로 보유. F2·F4·F5는 해당 시 기입.
- 적용범위: 각 레코드가 정격 파라미터(6-A)와 결정축(6-B)을 모두 보유하거나, 부재 시 `unverified` 사유 명시.
- 출처: 모든 정량값·원문 Scope에 출처 URL+조항 기록. 검증 에이전트 대조 완료.
- 일관성: D2·D3 사전과 D1 마스터 간 분류값·파라미터명 100% 일치(자유기입 금지).
- 진행 가시성: D4 인덱스에 Tier·TC·기기군별 건수와 `unverified/conflicted` 목록 노출.
- Tier 1 우선 완성 → 검토 후 Tier 2·3 확장.

---

## 11. 오픈 이슈 / 결정 필요(Open Questions)

- ~~O-1. 선행 산출물 부재 — 복원 vs 재생성~~ → **[해소] 사용자가 의도적으로 삭제함. 복원 없이 재생성. 선행 확정 사실(9축 등)만 계승.**
- ~~O-2. 전수 목표 대비 범위~~ → **[해소] 전 분야 전수 확정. Tier는 완성 순서일 뿐 범위 축소 아님.**
- O-3. 폐지(withdrawn)·구판 표준 포함 범위 — 현행만 vs 이력 포함. (미결)
- O-4. 원문 Scope 저작권 — webstore Scope 발췌의 내부보관 범위(요약본만 공개 등) 정책. (미결)
- ~~O-5. 산출물 폴더명~~ → **[해소] `context/`로 확정**(CLAUDE.md 지식저장소 규정과 일치).
- ~~O-6. 분류 모델~~ → **[해소] 패싯(다축) 채택, L1 8개(+MOB) 확정**(§5). F3 수평/수직 필수.

---

## 12. 다음 단계(Next Actions)

- [x] 본 spec 검토·승인 + 패싯 모델 반영(§5~§7).
- [x] D2 분류 사전(`context/iec_category_taxonomy.json`)·D3 정격 사전(`context/iec_rating_parameters.json`) 작성.
- [x] Tier 1 멀티에이전트 조사/검증 → D1 마스터 31건 + D4 인덱스.
- [x] Tier 2 멀티에이전트 대규모 구축(워크플로우 3회, 34개 기기군 8개 L1 전 분야) → D1 마스터 **총 453건**(`context/iec_catalog_master.json`).
- [ ] unverified 17건 + conflicted 2건 재검증, scope_text 원문 대조, decision_axes 구조화 보강(D4 §6·§7 참조).
- [ ] 핵심 시리즈 전 파트 전수화 + 미커버 L2(EQP-08 커넥터, ICT-03 무선 등) 추가.
