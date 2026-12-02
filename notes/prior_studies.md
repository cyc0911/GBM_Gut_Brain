# 선행연구 비교 (2026-12-02)

Europe PMC API로 초록과 공개 본문을 확인했다. HCHS/SOL은 본문을 열지 못해 초록 기준이다. 표의 "보임"은 본문 서술로 추정한 것이며 재확인이 필요하다.

| 연구 | 코호트 (N) | 서열·기능 | 결과 변수 | 모델 | 검증 | 핵심 결과 |
|---|---|---|---|---|---|---|
| Zeamer et al. 2026, Gut Microbes, [10.1080/19490976.2026.2676162](https://doi.org/10.1080/19490976.2026.2676162) | GAINS, 미국, 223명·856 샘플 | shotgun, MetaPhlAn 4 + HUMAnN 3 (MetaCyc·KO) | ADAS-Cog-13, 기억·EF z-score | MERF + Boruta | 사람마다 샘플 하나를 test로 → 사람 단위 아님 | MCI·AD 상관 0.8–0.95. 요소 회로, B12, methionine |
| Liang et al. 2022, Transl Neurodegener, [10.1186/s40035-022-00323-z](https://doi.org/10.1186/s40035-022-00323-z) | GNHS, 중국, 발견 1,430명 + 반복 90명·1,300명 | 16S + shotgun, 혈청 대사체, 사이토카인 | 인지 손상, 해마 부피 (MRI 208명) | 연관 분석 | 독립 코호트 반복 | Odoribacter·Butyricimonas·Bacteroides 보호적 연관 |
| Palacios et al. 2025, J Alzheimers Dis, [10.1177/13872877251376911](https://doi.org/10.1177/13872877251376911) | HCHS/SOL-INCA, 히스패닉, 2,471명 | shotgun, 종 + KEGG 모듈 | 전반 인지 | PERMANOVA, MaAsLin2 | 단면 연관 | E. siraeum·E. eligens ↔ 좋은 인지. ornithine·serine 합성·요소 회로 모듈 ↔ 나쁜 인지 (초록 기준) |
| 한국 노인 SCD/MCI/AD 2025, Alzheimers Res Ther, [10.1186/s13195-025-01820-9](https://doi.org/10.1186/s13195-025-01820-9) | 한국, 346명 (SCD 24 / MCI 246 / AD 76) | 16S, 기능은 PICRUSt2 예측값 | 그룹 분류, MMSE·CDR-SB | XGBoost·RF·선형 + SHAP | 70/30 무작위 분할 1,000회. 통계 검정으로 고른 상위 20개 분류군을 분할 전에 선택한 것으로 보임 | 그룹별 특이 분류군, SCD에서 네트워크 복잡도 높음 |
| 정상 → MCI 전환 2025, Int J Mol Sci, [10.3390/ijms26104735](https://doi.org/10.3390/ijms26104735) | 86명 (전환 29 / 안정 57), 4년 추적 | shotgun, MetaPhlAn + HUMAnN 2 GO | MCI 전환 | 로지스틱 회귀 (ANOVA형 특징 선택) | 분리된 검증 없음 ("descriptive performance")으로 보임 | GO 14개 모델 AUROC 0.84 > genus 38개 모델 0.72 |

## Research gap

1. **증분 가치의 엄격한 검증 없음.** 사람 단위 nested CV로 "임상 + 종" 대비 기능의 증분 가치(M4 − M2)를 회귀에서 검증한 연구가 없다.
2. **종별 기능 기여(species-stratified function)를 모델에 쓴 연구 없음.** 5편 모두 해당 없음.
3. **반복된 기능 신호의 예측 검증 없음.** 요소 회로 ↔ 나쁜 인지가 GAINS와 HCHS/SOL에서 독립적으로 보고됐지만 예측 틀에서 외부 검증되지 않았다.
4. GBM + SHAP 자체는 새롭지 않다 (한국 연구가 XGBoost + SHAP 사용). 차별성은 검증 설계와 stratified 기능에서 찾아야 한다.

## 가설 (제안)

- H1: Base + Species > Base (held-out)
- H2: Base + Species + Function > Base + Species
- H3: 인지 영역별 중요 종·기능 구성이 다르다
- H4′ (탐색적): 사전 지정 기능(예: 요소 회로)의 종별 기여 값이 군집 수준 값과 다른 예측 정보를 준다

## 남은 확인

- HCHS/SOL 본문 (medRxiv 10.1101/2024.05.17.24307533): 공변량, 처리 도구, 효과 크기
- 한국 연구의 특징 선택 시점 (분할 전/후)
- 각 학술지 SCIE·JCR 분위 (미확인)
