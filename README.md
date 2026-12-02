# GBM: Gut-Brain

**Explainable Gradient Boosting for Cognitive Function Prediction Using Taxonomic and Functional Profiles of the Human Gut Microbiome**

장내 미생물의 종 수준 풍부도와 기능 풍부도(군집 수준·종별 기여)를 이용해 인지기능을 예측하고, 그 예측을 설명하는 Gut–Brain 축 연구.

- **GBM** = Gradient Boosting Machine (방법)
- **Gut–Brain** = 장내 미생물 ↔ 인지기능 (연구 주제)
- 상태: **연구 설계 단계** (2026-12-02). 데이터 확인 전이며, 분석 결과는 아직 없음.

## 연구 질문

1. 종 풍부도가 임상·인구통계 정보에 더해 인지기능 예측 정보를 주는가?
2. 기능 풍부도가 종 조성으로 설명되지 않는 추가 정보를 주는가?
3. 종 + 기능 통합이 단일 프로파일보다 나은가?
4. 인지 영역별로 중요한 종·기능이 다른가?
5. (탐색적) 종별 기능 기여(species-stratified function)가 군집 수준 기능 이상의 정보를 주는가?

인과 관계를 전제하지 않는다. 기능 풍부도는 유전적 기능 잠재력이며 실제 대사 활성의 측정값이 아니다.

## 데이터

| 항목 | 내용 |
|---|---|
| 분석 코호트 | **GARD 코호트** (연구팀 보유) |
| 데이터 위치 | 이 저장소에 포함하지 않음 |
| 확인할 것 | 대상자·샘플 수, 반복 측정, 시퀀싱 종류·처리 도구 버전, 종·기능·stratified 프로파일, 인지검사 종류와 점수 방향, 채변일–검사일 간격, 공변량 |
| 외부 검증 후보 (미정) | GAINS (NCBI BioProject PRJNA1446836, 인지 점수 공개 여부 미확인) |

## 예측 대상

- Primary: 인지기능 연속 점수 회귀 (GARD에 있는 검사 중 하나를 미리 지정)
- Secondary: 인지저하 분류 (검증된 기준이 있을 때)
- Longitudinal: 반복 측정이 있을 때 미래 점수·변화량

## 비교 모델

| Model | Input |
|---|---|
| M0 | 평균 예측 |
| M1 | Base (인구통계·임상) |
| M2 | Base + Species |
| M3 | Base + Function |
| M4 | Base + Species + Function |
| M5 (탐색적) | M4 + Species-stratified function |

검증은 사람 단위 nested CV (같은 사람의 샘플은 같은 fold). 전처리·특징 선택은 학습 fold 안에서만 한다. 해석은 held-out fold의 SHAP.

## 저장소 구성

```text
README.md                                         이 문서
CLAUDE_Microbiome_Cognition_Research_Pipeline.md  연구 설계 초안 (분석 파이프라인 전체)
notes/model_paper_Zeamer2026.md                   기준 논문 요약과 검토
notes/prior_studies.md                            선행연구 비교와 research gap
```

기준 논문 PDF와 데이터는 저장소에 올리지 않는다. 코드는 Jupyter 노트북(`.ipynb`)으로 추가할 예정.

## 결정 대기

1. GARD 데이터 위치와 접근 규정
2. Primary outcome (GARD 인지검사 확인 후)
3. 기능 특징 범위: 전체 MetaCyc·KO vs Gut–Brain 관련 기능으로 사전 제한 (둘 다 비교하는 안 포함)
4. 종별 기능을 입력 특징(M5)으로만 쓸지, 별도 예측 과제로도 둘지
