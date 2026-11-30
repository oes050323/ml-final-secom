# 반도체 공정 센서 기반 불량 분류 (SECOM) - 기계학습실습 기말 프로젝트

반도체 공정 센서값(590개)으로 최종 검사 결과를 합격/불합격으로 분류하고,
결측·이상치 처리 방식과 클래스 불균형(불량 약 6.6%) 대응 방법을 비교합니다. (Tabular data + 머신러닝)

## 데이터
- **SECOM** (McCann, M. & Johnston, A., 2008), UCI Machine Learning Repository 공개 데이터, CC BY 4.0
- 출처: https://archive.ics.uci.edu/dataset/179/secom
- 파일: `data/uci-secom.csv` (1,567행, 센서 590개 + `Time` + `Pass/Fail`, 약 6MB)
- `Pass/Fail`: -1 = 합격(1,463건), 1 = 불합격(104건). 코드에서 불합격=1, 합격=0으로 변환하고 `Time` 열은 사용하지 않습니다.

## 폴더 구조
```
.
├── final_project.ipynb   # 전체 코드 (Colab 기준, 모두 실행 한 번으로 끝까지 실행)
├── README.md
├── data/
│   └── uci-secom.csv     # 학습/평가에 사용하는 데이터
├── figures/              # (실행 후 생성) 그림
└── results/              # (실행 후 생성) CV/테스트 성능표, 센서 중요도, summary.json
```

## 실행 방법 (Colab 기준)
1. Colab(https://colab.research.google.com)을 열고 `파일 > 노트북 열기 > GitHub` 탭에서
   `oes050323/ml-final-secom`을 검색해 `final_project.ipynb`를 엽니다.
2. `런타임 > 모두 실행`을 누릅니다.
3. 첫 번째 코드 셀이 이 저장소를 자동으로 clone하고(`data/uci-secom.csv` 포함) 작업 폴더로 이동합니다.
   별도로 파일을 업로드하거나 경로를 수정할 필요가 없습니다.
4. 끝까지 실행되면 `figures/`, `results/` 폴더에 그림과 성능표가 생성됩니다.

### 주의
- 저장소가 **public**이어야 clone이 됩니다.
- 별도 패키지 설치는 필요 없습니다. (Colab 기본 환경의 numpy, pandas, scikit-learn, matplotlib 사용, scikit-learn 1.4 이상)
- 모델 비교와 하이퍼파라미터 탐색 때문에 실행에 시간이 걸립니다. (런타임 사양에 따라 다름)
- 로컬에서 실행하려면 `final_project.ipynb`와 `data/uci-secom.csv`를 같은 폴더 구조로 두고 노트북을 그 폴더에서 열면 됩니다.

## 방법 요약
| 단계 | 내용 |
|---|---|
| 분할 | 학습 80% / 테스트 20% (층화), 학습 80%에서 5-fold 층화 CV |
| 비교 | 실습7 전처리(행 보간 + IQR + RF) vs 열 중앙값 + {RF(클리핑 유무), 로지스틱, ExtraTrees, HistGB} |
| 불균형 | 클래스 가중치 + 교차검증 예측값 기반 임계값 조정, PR-AUC 중심 평가 |
| 튜닝 | CV PR-AUC가 가장 높은 설정을 RandomizedSearchCV(10회)로 탐색 |
| 최종 | 테스트 20%에서 PR-AUC / ROC-AUC / F1, 혼동행렬, permutation importance |
