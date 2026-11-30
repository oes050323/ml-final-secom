# 반도체 공정 센서 기반 불량 분류 (SECOM) - 기계학습실습 기말 프로젝트

반도체 공정 센서값(약 590개)으로 최종 검사 결과를 합격(0)/불합격(1)으로 분류하고,
결측·이상치 처리 방식과 클래스 불균형(불량 약 6.6%) 대응 방법을 비교합니다. (Tabular data + 머신러닝)

## 데이터
- **SECOM** (McCann, M. & Johnston, A., 2008), UCI Machine Learning Repository / Kaggle 공개 데이터
- 1,567개 샘플, 센서 약 590개, 불합격 104건. 라이선스 CC BY 4.0 (출처 표기 시 재배포 가능)
- 다음 중 한 가지 형태로 `data/` 폴더에 넣습니다. (총 약 5MB, 제출 한도 25MB 미만)
  - UCI 원본: `secom.data`, `secom_labels.data`
  - Kaggle 등의 CSV 1개 (센서 열 + `Pass/Fail` 열, 시간 열은 자동 제외)

## 폴더 구조
```
.
├── final_project.ipynb   # 전체 코드 (Colab 기준, Run all 한 번으로 실행)
├── README.md
├── data/                 # secom.data + secom_labels.data (또는 SECOM CSV)
├── figures/              # (실행 후 생성) 발표 자료용 그림
└── results/              # (실행 후 생성) CV/테스트 성능표, 센서 중요도, summary.json
```

## 실행 방법 (Colab)
1. 이 저장소를 GitHub에 올립니다. `data/` 폴더에 위 데이터 파일이 있어야 합니다.
2. [Colab](https://colab.research.google.com)에서 `파일 > GitHub에서 노트북 열기`로 `final_project.ipynb`를 엽니다.
3. 첫 코드 셀의 `REPO_URL`을 본인 저장소 주소로 수정합니다.
   ```python
   REPO_URL = "https://github.com/<GITHUB_ID>/<REPO_NAME>.git"
   ```
4. `런타임 > 모두 실행`을 누릅니다. 셀이 저장소를 clone하고 `data/`를 읽어 끝까지 실행합니다.
5. 실행이 끝나면 `figures/`, `results/`가 생성됩니다.

### 주의
- 별도 패키지 설치는 필요 없습니다. (Colab 기본 환경의 numpy, pandas, scikit-learn, matplotlib 사용, scikit-learn 1.4 이상)
- 저장소가 private이면 clone이 실패하므로 public으로 두거나, 저장소 폴더를 Colab에 직접 업로드한 뒤 실행하세요.
- 실행 시간은 Colab 기준 10~20분 안팎입니다. (모델 비교와 튜닝 포함)

## 방법 요약
| 단계 | 내용 |
|---|---|
| 분할 | 학습 80% / 테스트 20% (층화), 학습 80%에서 5-fold 층화 CV |
| 비교 | 실습7 전처리(행 보간 + IQR + RF) vs 열 중앙값 + {RF(클리핑 유무), 로지스틱, ExtraTrees, HistGB} |
| 불균형 | 클래스 가중치 + 교차검증 예측값 기반 임계값 조정, PR-AUC 중심 평가 |
| 튜닝 | CV PR-AUC가 가장 높은 설정을 RandomizedSearchCV(10회)로 탐색 |
| 최종 | 테스트 20%에서 PR-AUC / ROC-AUC / F1, 혼동행렬, permutation importance |
