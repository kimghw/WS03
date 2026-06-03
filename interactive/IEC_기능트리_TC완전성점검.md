# 주제: IEC 기능트리(F1) TC 완전성 점검 — "빠진 표준 없냐"

- 질문: "기능트리는 빠진게 없냐? 표준에서 빠진부분 채워줘"
- 일자: 2026-05-31
- 작성자: kimghw (한국선급, KR)
- 연관: `context/iec_category_taxonomy.json`(D2, F1 트리), `interactive/IEC_분류축_종합검토.md`(⑪ TC=완전성 점검 키), `context/iec_catalog_index.md`(D4)
- 스타일: 개조식·평어체

---

## 0. 결론 먼저

- 점검 방법 = F1이 참조하는 TC 집합 ↔ IEC 활성 TC 전체의 차집합. (분류 사전이 TC/SC를 "완전성 점검 키"로 설계 → 정공법)
- **활성 TC 1~124는 전부 L2에 매핑됨(누락 0).** 기능트리는 TC 기준으로 거의 완전.
- 폐지 TC도 흡수처로 커버: TC 12→TC 100, **TC 16(man-machine)→TC 3(SAF-09)**, TC 39→TC 36, TC 93→TC 91.
- **유일한 실제 누락 = TC 125 Personal e-Transporters(PeTs).** → `MOB-07`로 보강 완료.
- 미확정 보류 = TC 126·127(1차 출처 없음, 환각 의심) / SyC(구조적 미수용).

---

## 1. 점검 절차

1. D2 `F1_function_tree`의 모든 L2가 가진 `tc[]` 값을 수집 → 커버 TC 집합 산출.
2. IEC 공식 TC 목록(403로 직접 접근 불가) 대신 Wikipedia "List of IEC technical committees" + 개별 TC 1차 출처(대시보드·iteh.ai 카탈로그)로 활성 목록 확보.
3. 차집합 = (활성 TC) − (커버 TC). 폐지 TC는 흡수처 매핑으로 별도 처리.

## 2. 검증 결과 (오탐 주의)

| 후보 | 검색 1차 인상 | 검증 결론 |
|---|---|---|
| TC 16 man-machine | 누락처럼 보임 | **폐지(→TC 3)**. SAF-09가 커버. 누락 아님 |
| TC 118 Smart grid user interface | TC인 줄 | 실제 **PC 118**, **2018-12-31 해산**. 산출물 IEC TR 62939만 잔존 |
| TC 126 / TC 127 | AI요약 "마린에너지/선박전력" | **1차 출처 0건**. TC 114 scope 재활용 환각 의심 → 미추가 |
| **TC 125 PeTs** | 다중 1차 링크(IEC 대시보드·iteh.ai·플레너리) | **존재 확정**. 트리에 없음 → **진짜 누락** |

- 교훈: WebSearch의 AI요약 본문은 신뢰 금지(TC 125를 'Natural gas vehicles', TC 126/127을 마린에너지로 환각). **결과 링크(1차 도메인)만 채택.**

## 3. 반영 (채움)

- D2 `MOB.L2`에 추가:
  - `MOB-07` 개인용 전동이동장치(PeTs), tc=`TC 125`. MOB-05(TC 69 도로차량)와 분리.
- D2 `M_index_meta.tc_coverage_check` 신설: 점검일·방법·결과·added·unconfirmed·SyC구조적gap 기록.
- 결과 L2 정의 수: **56 → 57개**. (단, D1 마스터 실제 채워진 L2는 여전히 34개 — 정의≠채움)

## 4. 남은 결정(미결)

- **SyC 편입 정책**: SyC AAL·LVDC·Smart Cities·Smart Energy는 TC 아님 → F1에 자리 없음. 대부분 SRD. spec §3 '전수'에 포함할지 사용자 결정 필요.
- **TC 126·127 확정**: IEC 공식 카탈로그 재확인 후 존재 시 추가.
- (참고) 정의된 빈 L2 22여 개는 별개 이슈(데이터 미채움, 트리 누락 아님).

## 5. 출처

- List of IEC technical committees — Wikipedia: https://en.wikipedia.org/wiki/List_of_IEC_technical_committees
- IEC TC 125 (Personal e-Transporters) 대시보드: https://www.iec.ch/dyn/www/f?p=103:7:::::FSP_ORG_ID,FSP_LANG_ID:23165,25
- IEC/TC 125 카탈로그(iTeH): https://standards.iteh.ai/catalog/tc/clc/37310891-796d-4258-85c0-38bba6850ce6/iec-tc-125
- IEC PC 118 해산 — SCC 위원회 페이지: https://www.scc.ca/en/standards/committees/iec-pc-118-smart-grid-user-interface
