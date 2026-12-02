# Gut Microbiome–Cognition 연구 Ideation 및 분석 파이프라인

> Claude 전달용 연구 컨텍스트 및 작업 지침
> 작성일: 2026-12-02 | 상태: 연구 설계 초안 (실제 데이터 및 선행문헌 검증 필요)

## 1. Claude에게 요청하는 작업

당신은 microbiome bioinformatics, clinical machine learning 및 biostatistics 연구 보조자이다. 아래 연구 배경과 설계를 바탕으로 연구 질문, 선행연구 대비 차별성, 분석 타당성 및 구현 가능성을 검토하고 개선하라. 먼저 연구 설계를 구체화하고, 실제 데이터 구조가 확인되기 전에는 임의의 분석 결과를 만들거나 학습이 완료되었다고 주장하지 말라.

- 선행논문의 원문 Methods 및 Supplementary Materials를 확인하고 DOI, 코호트, 데이터 유형, Outcome, 모델, 검증 방식, 결과, 한계를 정리할 것.
- 확인된 사실, 연구 가설, 설계 제안, 미확인 사항을 구분할 것.
- 실제 데이터에 접근할 수 있는 경우에도 우선 read-only로 파일 구조와 데이터 사전을 확인할 것. 개인정보 및 환자 원문 기록을 외부 서비스로 전송하지 말 것.
- 구현을 요청받으면 Python 기반으로 재현 가능한 모듈형 코드를 작성하고, 전처리 및 변수 선정이 검증 데이터에 누출되지 않게 설계할 것.
- 연구의 핵심은 GBM 기반 예측과 해석이며, 새로운 foundation model의 사전학습은 현재 범위에 포함하지 않는다.

## 2. 연구 배경 및 목적

### Working title

**Explainable Gradient Boosting for Cognitive Function Prediction Using Taxonomic and Functional Profiles of the Human Gut Microbiome**

인간 장내 미생물의 종 수준 풍부도 및 기능적 풍부도를 통합한 설명 가능한 Gradient Boosting 기반 인지기능 예측 연구.

### 핵심 연구 질문

1. Species-level abundance가 기존 임상·인구통계 정보 이상의 인지기능 예측 정보를 제공하는가?
2. Functional abundance가 종 조성으로 설명되지 않는 추가 예측 정보를 제공하는가?
3. 종과 기능 프로파일을 통합하면 단일 프로파일보다 예측 성능이 개선되는가?
4. 인지기능의 세부 영역별로 중요한 미생물 종, 기능 경로 및 예측상 상호작용이 다른가?
5. Species-stratified functional profile을 확보할 수 있다면, 종에 귀속된 기능적 잠재력이 추가적인 예측 정보를 제공하는가?

### 연구 가설

- H1: Base + Species 모델이 Base보다 held-out 예측 성능이 높다.
- H2: Base + Species + Function 모델이 Base + Species보다 높은 성능을 보인다.
- H3: 인지 영역별로 중요한 taxonomic/functional feature의 구성이 다르다.
- H4 (탐색적): Species-stratified functional profile이 community-level profile 이상의 정보를 제공한다.

가설은 검증 대상이며, 미생물이 인지기능을 직접 변화시킨다는 인과적 주장을 전제하지 않는다.

## 3. 데이터 구성 및 가용성 확인

### 분석 코호트 (2026-12-02 지정)

- **GARD 코호트** (연구팀 보유 코호트)를 분석 코호트로 사용한다.
- 미확인 사항: 대상자·샘플 수, 반복 측정 여부, 시퀀싱 종류(shotgun/16S)와 처리 도구·버전, 종·기능·species-stratified 프로파일 보유 여부, 인지검사 종류와 점수 방향, 채변일–검사일 간격, 임상 공변량 범위, 데이터 저장 위치와 접근·반출 규정.
- 위 항목은 Step 1 (Data audit)에서 read-only로 확인한다. 확인 전에는 GARD의 규모나 변수를 가정하지 않는다.
- GAINS (PRJNA1446836) 등 공개 코호트는 필요하면 외부 검증 후보로만 검토한다 (미정).

| Feature set | 내용 | 예시 | 상태 |
|---|---|---|---|
| Base | 인구통계 및 임상 정보 | age, sex, education, BMI, 약물, 기저질환 | 가용성 확인 필요 |
| Species | 종 수준 상대풍부도 | MetaPhlAn species profile | 확보 여부 및 버전 확인 필요 |
| Function | 군집 수준 기능 풍부도 | MetaCyc pathway, KEGG Orthology (KO) | 확보 여부 및 ID 체계 확인 필요 |
| Stratified function | 종별 기능 기여량 | HUMAnN species-stratified profile | 선택적, 가용성 확인 필요 |
| Diversity | 미생물 다양성 | Shannon, observed richness | 선택적 파생 변수 |
| Lifelog | 객관적 생활습관 | 수면, 신체활동, 웨어러블 | 향후 확장, 필수 아님 |
| Outcome | 인지기능 검사 | MMSE, MoCA, WAIS indices 등 | 실제 검사 종류 확인 필요 |

### 예상 데이터 구조

```text
species.tsv      : sample_id × species abundance
function.tsv     : sample_id × pathway/KO abundance
stratified.tsv   : sample_id × species-specific function abundance (optional)
metadata.tsv     : sample_id, subject_id, collection_date, covariates, cohort
cognition.tsv    : subject_id, assessment_date, cognitive outcomes
```

실제 파일 포맷, 행·열 방향, 샘플 매칭키는 확인 후 결정한다. 이전 정신과 재입원 연구의 WAIS 변수나 건강 코호트의 웨어러블 데이터가 이번 코호트에 존재한다고 가정하지 않는다.

### Shotgun metagenomics 처리

- 원본 FASTQ가 필요한 경우: QC, host-read removal, taxonomic profiling, functional profiling 순으로 진행한다.
- Species abundance: MetaPhlAn 등 검증된 도구 활용.
- Functional abundance: HUMAnN 등 검증된 도구 활용. KO와 MetaCyc는 서로 다른 주석 체계이므로 임의로 동일시하지 않는다. KO 산출 시 별도 annotation/regrouping 절차 및 매핑 버전 확인.
- 이미 처리된 프로파일이 있다면 재처리 전에 도구·데이터베이스 버전, abundance 단위, normalization, coverage 여부를 확인한다.
- 기능 풍부도는 유전적 기능 잠재력(functional potential)이며 실제 발현, 대사체 농도 또는 기능 수행의 직접 측정치가 아니다.

## 4. Outcome 및 코호트 설계

| Outcome domain | 평가 도구 예시 |
|---|---|
| Global cognition | MMSE, MoCA |
| Memory | Verbal learning / delayed recall |
| Executive function | Trail Making Test-B |
| Verbal comprehension | WAIS VCI |
| Perceptual reasoning | WAIS PRI |
| Working memory | WAIS WMI |
| Processing speed | WAIS PSI, SDMT |

- Primary task: 인지기능 연속 점수 회귀(GBM regression). 실제 코호트에 존재하는 검사 중 사전에 primary outcome을 정의한다.
- Secondary task: 임상적으로 검증된 인지저하 기준이 존재할 때 classification.
- Longitudinal task: 반복 측정이 있을 때 미래 점수 또는 변화량 예측. 기저 인지점수 포함 여부와 예측 시점을 명확히 한다.
- 단면 자료에서는 동시점 인지기능 추정 및 연관성 분석으로 표현한다. 미래 인지저하 예측이라고 주장하지 않는다.
- 검사 점수 방향(높을수록 좋은지/나쁜지), 연령·교육 보정 여부, 채변일과 검사일 사이의 시간 차이를 확인한다.
- 동일 대상자의 반복 샘플은 서로 다른 CV fold에 배치하지 않는다.

## 5. 전체 분석 파이프라인

```mermaid
flowchart TD
    A[Shotgun metagenomic profiles] --> B[Species abundance]
    A --> C[Functional abundance]
    A --> D[Species-stratified function optional]
    E[Demographic and clinical metadata] --> F[Sample alignment and QC]
    B --> F
    C --> F
    D --> F
    G[Cognitive assessment] --> F
    F --> H[Subject-level outer CV split]
    H --> I[Training-fold preprocessing and feature filtering]
    I --> J[Inner CV and hyperparameter tuning]
    J --> K[GBM regression and comparator models]
    K --> L[Outer held-out evaluation]
    L --> M[Incremental predictive value]
    L --> N[Held-out SHAP and interaction analysis]
    M --> O[Biological interpretation and sensitivity analyses]
    N --> O
```

### Step 1. Data audit

- 대상자 수, 샘플 수, 반복 측정 수, 코호트 수, 각 feature set의 차원 확인.
- 중복 ID, 샘플–대상자 매핑, 채변 및 인지검사 시점 확인.
- 결측률, zero proportion, prevalence, abundance 단위와 분포 확인.
- 항생제, PPI, 정신과 약물, 식습관, BMI, 연령, 교육, 질환 및 기술적 batch 등 잠재적 교란 요인 확인.
- 모달리티별 가용 대상자 수 및 분석 포함/제외 기준 정의.

### Step 2. Preprocessing

- 전체 연구 대상자와 outcome 정의를 먼저 확정한다. Outcome 결측은 일반적으로 임의 대체하지 않는다.
- Outer split 이후 학습 fold에서 prevalence filtering, near-zero variance filtering, imputation, encoding 및 필요시 feature selection 기준을 학습한다.
- 후보 prevalence threshold: 5%, 10%, 20% (잠정값; inner CV 또는 사전 기준으로 결정).
- Species 상대풍부도의 compositionality와 sparsity를 고려한다. Raw relative abundance, log transform 및 zero replacement 후 CLR을 민감도 분석 후보로 비교한다.
- 기능 풍부도의 단위(RPK, CPM, relative abundance 등)를 확인한 후 적절한 변환을 적용한다. 서로 다른 feature block을 무조건 동일 방식으로 정규화하지 않는다.
- Tree 모델에 z-score scaling은 필수적이지 않다. Elastic Net 등 비교 모델에서는 필요할 수 있다.
- 생물학적 zero와 실제 결측을 구분한다. Test fold를 포함하여 feature filtering, imputation, batch correction, scaling 또는 outcome 기반 feature selection을 수행하지 않는다.
- GBM에 투입할 feature 수는 표본 수와 희소성을 고려하여 결정한다. 단순 중요도만으로 Base 변수를 임의 제거하지 않는다.

### Step 3. Feature sets 및 모델 비교

| Model | Input | 목적 |
|---|---|---|
| M0 | Intercept/mean predictor | 최소 성능 기준 |
| M1 | Base | 기존 인구통계·임상 정보 |
| M2 | Base + Species | 종 풍부도의 추가 가치 |
| M3 | Base + Function | 기능 풍부도의 추가 가치 |
| M4 | Base + Species + Function | 통합 프로파일의 예측 가치 |
| M5 (optional) | M4 + Stratified Function | 종 특이적 기능 정보의 추가 가치 |
| M6 (optional) | M4 + Lifelog | 객관적 생활습관의 추가 가치 |

Microbiome-only 모델(Species only, Function only, Species + Function)은 보조 비교로 사용 가능하다. Primary 비교는 동일 대상자, 동일 outer fold, 동일 outcome 및 비교 가능한 튜닝 예산을 사용한다. M5/M6 가용 대상자가 적으면 별도 matched subset에서 모든 비교 모델을 다시 평가한다.

주요 contrast: M2−M1, M3−M1, M4−M2, M4−M3, M4−M1. M5−M4는 탐색적 비교.

### Step 4. GBM 학습

GBM은 기존 모델의 손실함수에 대한 negative gradient를 새로운 tree로 순차 학습하는 ensemble이다. 회귀의 squared error에서는 negative gradient가 residual에 해당한다.

```text
F_m(x) = F_(m-1)(x) + learning_rate × gamma_m × h_m(x)
```

- Primary candidate: GradientBoostingRegressor 또는 사전에 결정한 GBM 구현.
- 비교 모델: Elastic Net, Random Forest, XGBoost, LightGBM, CatBoost (표본 수 및 연구 범위에 따라 선택).
- GBM hyperparameters: n_estimators, learning_rate, max_depth, min_samples_leaf, subsample, max_features.
- 후보 탐색 범위(예시, 최종 설정 아님): n_estimators 50–500, learning_rate 0.01–0.1, max_depth 1–4, subsample 0.6–1.0, min_samples_leaf 5–30 (표본 수에 맞춰 조정).
- 높은 차원과 작은 표본 수에서는 얕은 tree, regularization 및 적절한 feature filtering을 우선 검토한다.
- 각 모델은 동일한 split에서 평가하고, hyperparameter는 inner CV에서만 선정한다.

### Step 5. Validation

- 초기 제안: nested CV (outer 5-fold, inner 3-fold). 표본 수와 코호트 구조에 따라 조정.
- 반복 샘플은 GroupKFold 등 subject-level 분할 사용.
- 다기관/다코호트 자료가 충분하면 leave-one-cohort-out 또는 외부 검증 수행.
- 미래 예측에서는 시간 순서 및 prediction time을 반영한 split 검토.
- 성능 지표: regression R², MAE, RMSE (primary metric은 사전 정의); classification AUROC, AUPRC, calibration 및 Brier score.
- 동일 outer split의 out-of-fold predictions로 모델 간 성능 차이를 비교한다. 불확실성은 대상자 단위 paired bootstrap 등 적절한 방법으로 평가하되, 고정된 OOF 예측에 대한 CI가 전체 재학습 불확실성을 모두 반영하지 않음을 명시한다.
- 여러 인지 영역 및 경로를 동시에 분석하는 경우 primary outcome을 사전 정의하고, 탐색적 통계 검정에는 FDR 등 다중비교 보정을 검토한다.
- 독립 검증 세트가 없으면 내부 검증 결과임을 명시한다.

## 6. Explainable AI 및 Species–Function 관계

### SHAP

- TreeSHAP으로 변수별 예측 기여도 분석 (모델 및 라이브러리 호환성 확인).
- Held-out fold에서 SHAP을 계산하고 fold별 중요도 및 방향 안정성을 집계한다. Background 데이터가 필요한 경우 training fold에서 구성한다.
- SHAP summary plot, beeswarm plot, dependence plot, grouped importance를 활용한다.
- 상관성이 높은 종·기능 변수 사이에서 기여도가 분산될 수 있으므로 SHAP 순위를 곧바로 독립적인 생물학적 중요도로 해석하지 않는다.
- SHAP Interaction Values 또는 대안적인 interaction 분석으로 species–function 조합을 탐색한다. 지원 모델, 계산량, 결과의 안정성을 확인한다.

### 세 가지 정보 수준의 차이

| 수준 | 예시 | 해석 |
|---|---|---|
| Taxonomic | Species A abundance | 해당 종의 상대적 풍부도 |
| Community function | Butyrate pathway abundance | 전체 군집의 기능 잠재력 |
| Species-stratified function | Species A에 귀속된 butyrate pathway abundance | 도구의 주석 및 매핑에 기반한 종별 기능 기여량 |

GBM이 Species A와 Pathway B의 비선형 상호작용을 학습하더라도 Species A가 Pathway B를 실제 수행한다는 증거는 아니다. Stratified profile 역시 추정된 기능 잠재력이며 인과·실제 대사활성 증거는 아니다. Gene family 수준과 pathway 수준의 stratification 방식 및 unclassified contribution을 확인한다. Community total과 stratified feature의 구조적 중복 및 dimensionality도 검토한다.

## 7. 생물학적 해석 후보

| Functional domain | 검토할 가설 |
|---|---|
| Butyrate / SCFA metabolism | 장 장벽, 면역 및 신경염증과의 관련성 |
| Tryptophan metabolism | 신경활성 대사체 및 면역 신호와의 관련성 |
| GABA metabolism | Gut–Brain Axis 관련 신호 가능성 |
| Arginine metabolism | 혈관 및 신경 관련 대사 |
| Lipopolysaccharide biosynthesis | 염증 관련 기능 잠재력 |
| Bile acid metabolism | 대사 및 면역 신호 |

위 목록은 탐색적 해석 후보이지 확인된 결과가 아니다. 정확한 pathway ID와 방향성은 해당 데이터베이스 및 선행연구에서 확인한다. 기전 규명과 예측 모델 해석은 별개이며, 인과적 결론에는 별도 연구가 필요하다.

## 8. 선행연구 조사 후보 (검증 전)

아래 링크는 앞선 ChatGPT Ideation에서 제시된 후보이다. 논문 제목·출판 상태·코호트·모델·결과·DOI 매칭을 현재 문서에서는 독립적으로 재검증하지 않았다. Claude는 원문과 Supplementary Materials를 확인하여 잘못된 항목을 수정하거나 제외하고, 근거 없이 인용하지 말 것.

| 후보 | 링크 | 검토 포인트 |
|---|---|---|
| Microbiome functional gene pathways and cognitive performance in older adults at risk for AD | https://doi.org/10.1080/19490976.2026.2676162 | Main Model Paper 후보; 종·기능 통합 및 인지 영역별 예측 여부 |
| Gut microbiome, cognitive function and brain structure / multi-omics | https://pubmed.ncbi.nlm.nih.gov/36376937/ | 다중오믹스 통합 및 교란변수 |
| HCHS/SOL gut microbiome and cognition | https://doi.org/10.1177/13872877251376911 | 종·기능 연관성, 대규모 코호트 |
| Korean older adults microbiota profiles | https://pmc.ncbi.nlm.nih.gov/articles/PMC12335041/ | 한국인 코호트, ML 및 해석 방법 |
| Multivariate gut microbiome model / MCI | https://pmc.ncbi.nlm.nih.gov/articles/PMC12112180/ | 종단 예측 및 기능 프로파일 |

선행연구 정리 양식: Title | Journal | Year | DOI | Cohort (N) | Sequencing | Species/Function | Cognitive outcome | Covariates | Model | Validation | Results | Limitations | Research gap.

우선적으로 SCIE/SSCI 등재 및 JCR Q1 여부를 확인하고, IF는 기준연도와 함께 기록한다. 지표 확인이 불가능하면 미확인으로 표기한다.

## 9. Novelty 후보 및 우선순위

1. Primary: 기존 임상 정보 및 종 조성 대비 기능 풍부도의 incremental predictive value를 엄격한 held-out evaluation으로 검증.
2. Secondary: 인지 영역별 taxonomic/functional predictive signature와 fold 간 안정성 비교.
3. Exploratory: species-stratified functional profile의 추가 가치 및 예측상 species–function interaction 분석.
4. Optional extension: 건강 코호트, 웨어러블 데이터 또는 종단 인지 변화가 실제 확보되는 경우 이를 활용한 연구 확장.

GBM + SHAP 또는 species + function의 단순 결합만으로는 Novelty를 주장하기 어렵다. 위 방향도 선행연구와 비교해 실제 연구 공백이 확인된 경우에만 차별성으로 주장한다.

## 10. 구현 구조 제안

```text
Microbiome_Cognition/
├── CLAUDE.md                 # 지속적으로 적용할 짧은 프로젝트 규칙
├── RESEARCH_CONTEXT.md       # 본 연구 설계 문서
├── configs/
│   └── analysis.yaml
├── references/
├── data/                     # 승인된 저장 위치, 원본은 read-only
├── src/
│   ├── audit_data.py
│   ├── build_dataset.py
│   ├── preprocessing.py
│   ├── feature_selection.py
│   ├── splits.py
│   ├── train_gbm.py
│   ├── evaluate.py
│   └── shap_analysis.py
├── tests/
└── results/
    ├── data_audit/
    ├── splits/
    ├── metrics/
    ├── oof_predictions/
    ├── figures/
    └── logs/
```

- random seed, 데이터 버전, 환경 및 라이브러리 버전, fold assignments, hyperparameters 기록.
- Git에는 코드·설정·비식별 요약만 저장하고, 환자 데이터와 원본 프로파일은 승인된 환경에 유지한다.
- 실제 코드 실행 전 데이터 구조, 사용 가능한 계산 자원 및 보안 정책을 확인한다.

## 11. Claude의 첫 응답에 포함할 산출물
0. Model Paper: "/home/yccho/ARPA/GBM/Microbiome functional gene pathways are indicative of cognitive performance in older adults at risk for Alzheimer's disease.pdf"
1. 위 연구 설계의 타당성 및 주요 위험 요소 검토.
2. 가장 유사한 선행연구 3–5편의 원문 기반 비교표 제시
3. 선행연구 대비 검증 가능한 research gap 및 구체적인 연구 가설.
4. 인지 outcome, 데이터 가용성, 대상자 수에 따라 확정할 분석 계획과 비교 모델.
5. 데이터 확인을 위한 필수 체크리스트 및 이후 구현 순서.

**지금 단계의 범위:** Research ideation 및 analysis plan 수립. 실제 데이터에서 확인되지 않은 샘플 수, feature 수, 모델 성능, 주요 미생물 및 pathway, 인과관계를 임의로 확정하지 않는다.
