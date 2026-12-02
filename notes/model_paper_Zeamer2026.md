# 기준 논문: Zeamer et al. 2026 (Gut Microbes)

- 제목: Microbiome functional gene pathways are indicative of cognitive performance in older adults at risk for Alzheimer's disease
- 학술지: Gut Microbes 18(1):2676162, 2026 (Data Note, CC BY 4.0)
- DOI: https://doi.org/10.1080/19490976.2026.2676162
- 원자료: NCBI BioProject PRJNA1446836 (내용 미확인)
- 정리일: 2026-12-02 (PDF 전문을 읽고 정리)

## 한 줄 요약

고령자 코호트(GAINS)에서 장 shotgun 데이터로 인지 점수를 예측했다. 종 수준 결과는 점수·그룹마다 일관되지 않았고, 기능 경로에서는 요소 회로, 폴리아민, methionine·folate·B12(one-carbon 대사)가 반복해서 나왔다.

## 데이터

| 항목 | 내용 |
|---|---|
| 대상 | 미국 매사추세츠 지역사회 거주 60세 이상. 본문 223명 (초록은 260명으로 표기) |
| 그룹 | 정상 158 / MCI 40 / AD 25 |
| 샘플 | 대변 856개, 90일 간격 반복 채취 (1인당 평균 3.8개), 4년 추적 |
| 인지 점수 | ADAS-Cog-13, NIH Toolbox Cognitive Battery, 이를 조합한 기억·실행기능(EF) z-score |
| 임상 정보 | 나이, 성별, 교육, 약물, 다약제 복용, 항생제, 입원, 허약(CFS), 영양 |
| 처리 | KneadData → MetaPhlAn 4 + HUMAnN 3 (MetaCyc 경로, KEGG KO) |

## 방법

- MERF (mixed-effect random forest). 사람 ID를 random effect로 넣음.
- Boruta 특징 선택 → MERF → permutation importance → 특징별 Spearman 상관.
- 정상·MCI·AD 그룹별로 따로 학습. 입력은 (종 / MetaCyc / KO) 각각 + 기본 임상 공변량.

## 결과

| 입력 | 그룹 | 예측–실제 상관 | 주요 특징 |
|---|---|---|---|
| 종 | 정상 | 0.64 (ADAS) | 이후 분석 제외 |
| 종 | MCI | 0.82–0.87 | Blautia 2종 감소 ↔ 나쁜 점수, 나이 |
| 종 | AD | 0.84–0.94 | 점수마다 상위 종이 다름, 허약 |
| MetaCyc | MCI | 0.80–0.88 | putrescine 합성·glutamate 대사 감소 ↔ 나쁜 점수, lysine 합성 증가 |
| MetaCyc | AD | 0.88–0.94 | 요소 회로(PWY-4984)가 세 점수 모두에서 양의 상관, B12 cofactor salvage |
| KO | MCI | 0.81–0.89 | folate 합성 농축 |
| KO | AD | 0.87–0.95 | cysteine·methionine 대사, 분비계 농축 |

- 종 풍부도를 설명하는 임상 요인의 약 55%가 약물 (정신과 약, 고혈압 약 순).
- 알파 다양성은 인지 그룹 간 차이 없음.
- 종별 기능 기여는 보충 그림에서 두 경로(요소 회로, B12 salvage)에 대해서만 제시.

## 검토 의견

1. **사람 단위 일반화가 아님.** test는 사람마다 샘플 하나를 빼서 만들고 사람 ID를 random effect로 넣었다. 같은 사람의 다른 시점이 학습에 들어간 구조라, 높은 상관은 개인 궤적을 이어 가는 능력에 가깝다 (저자도 Discussion에서 인정).
2. 규모가 작다 (MCI 40, AD 25). 특징 안정성 평가를 하지 않았다.
3. 나이·약물·허약이 미생물과 인지 양쪽에 걸려 교란 가능성이 크다 (AD 그룹 다약제 68%).
4. AD 진단은 임상 기록 기준이며 바이오마커 확인이 없다.
5. 표기 오류: 대상자 수 260 vs 223, KO 상관 기준 "≥ 0.04" (0.4의 오기로 보임).

## 이 연구에서 가져올 점

- 종보다 기능이 더 일관된다는 주장 → 종 대비 기능의 증분 가치를 엄격한 held-out 평가로 검증할 동기.
- 요소 회로 신호는 HCHS/SOL에서도 보고됨 → 사전 가설 기능 후보.
- 종별 기능 기여를 모델 입력으로 쓴 분석은 하지 않음 → 본 연구 M5의 차별점.
