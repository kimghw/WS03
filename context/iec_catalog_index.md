# IEC 카탈로그 인덱스 (D4) — 진행 현황

- 역할: D1 마스터의 진행·검증 현황 대시보드 (spec_iec_category.md §4 D4)
- 갱신일: 2026-05-30
- 분류 모델: 패싯(F1 기능트리 + F2 환경 + F3 표준성격 + F4 형식 + F5 목적 + ICS/TC 메타)
- 산출물 세트: D1 `iec_catalog_master.json` / D2 `iec_category_taxonomy.json` / D3 `iec_rating_parameters.json` / D4(본 문서)

---

## 1. 전체 진행

- **총 453건** (Tier 1: 31건 정밀검증 / Tier 2: 422건 멀티에이전트 구축)
- 8개 L1 전 분야 + 34개 기기군(L2) 커버. 멀티에이전트 워크플로우 3회로 구축(초기 + 실패 재실행 2회).
- 전 분야 전수 목표 대비: **광범위 골격 확보 단계**(주요 현행 표준 위주, 시리즈 전 파트 전수는 미완).

## 2. L1 대분류별 분포

| L1 | 건수 | 기기군(L2) 내역 |
|---|---|---|
| PWR 전력·에너지 | 88 | PWR-01 발전(11), PWR-02 신재생(16), PWR-03 송배전(13), PWR-04 가공선(16), PWR-06 전지(16), PWR-07 전력변환(16) |
| EQP 전기기기·부품 | 125 | EQP-01 회전기(16), EQP-02 변압기(15), EQP-03 고압개폐(11), EQP-04 저압개폐(11), EQP-05 보호기기(18), EQP-06 케이블(11), EQP-07 배선기구(14), EQP-09 절연재(13), EQP-10 자성·부품(16) |
| CTL 제어·자동화·계측 | 64 | CTL-01 산업자동화(20), CTL-02 계량(16), CTL-03 보호계전(14), CTL-04 계측(14) |
| ICT 전자·정보·통신 | 41 | ICT-01 반도체(16), ICT-02 광섬유(14), ICT-04 AV·디스플레이(11) |
| SAF 안전·환경·공통 | 52 | SAF-01 방폭(12), SAF-02 저압설비(12), SAF-03 피뢰(9), SAF-04 EMC(19) |
| MED 의료·계측응용 | 12 | MED-01 의료기기(12) |
| APP 가전·생활기기 | 25 | APP-01 가전안전(10), APP-03 조명(15) |
| MOB 교통·이동체 | 46 | MOB-01 선박(25), MOB-02 해양유닛(1), MOB-03 항법통신(1), MOB-04 철도(10), MOB-05 전기차(9) |

## 3. 표준성격(F3) 분포

- vertical_product(수직-제품) 282 · system_installation 61 · horizontal_group 61 · horizontal_basic 49
- 패싯 도입 효과: 수평표준(EMC·IP·환경시험·용어 110건)이 기능트리 밖이지만 F3로 정상 분류됨.

## 4. 검증 현황

- verification.status: **verified 429 · verified-summary 2 · partial 3 · unverified 17 · conflicted 2**
- completeness: complete 409 · partial 44
- conflicted 2건: IEC 60092-302-2(판본표기), IEC 60092-503(하한 제목vs본문, 상한 36kV).

## 5. 구축 방식 / 멀티에이전트 이력

- 1차(33그룹 동시): 조사+검증 2단계, 9그룹 성공 / 24그룹 StructuredOutput 미호출로 실패. → 143건.
- 2·3차(재실행): 실패 모드 차단 위해 **조사(자유텍스트)→포맷(구조화) 2단계 분리**. 38그룹 추가 성공. → +310건.
- 누적 멀티에이전트: 약 118 에이전트, 1,400+ 도구호출.

## 6. 품질 주의 / 후속 검토 필요 (Tier 2 자동구축분)

- **scope_text**: 다수가 `verified-summary`(webstore 공개 1문장 또는 요약). 완전 VERBATIM 전문 아님 → 규범 적용 전 원문 대조 권장.
- **current_is_scope_selector**: 자동구축분은 확립 원칙(전류는 통상 선택축 아님)에 맞춰 false로 정규화. true 유지=가정용 보호기기 4건(60898-1/-2, 61008-1, 61009-1)만.
- **decision_axes**: Tier 2 자동분은 `installation_type` + `quant_scope`(문자열) 위주. Tier 1처럼 축별 구조화는 미완 → 보강 대상.
- **unverified 17건**: 출처·판본 미확정. 우선 재검증 대상.
- 일부 L3/secondary 값은 정규화로 일괄 정리(연도제거·L2접두사 제거·코드화).

## 7. 다음 작업(Next)

1. unverified 17건 + conflicted 2건 우선 재검증.
2. 핵심 시리즈 전 파트 전수화(60079·60364·60601·60335·62271·60092 잔여 파트).
3. Tier 2 decision_axes 구조화 보강(전압대·주파수 등 축 분리).
4. ICS 코드 정밀화, 미커버 L2(예: EQP-08 커넥터, ICT-03 무선, CTL 일부) 추가.
