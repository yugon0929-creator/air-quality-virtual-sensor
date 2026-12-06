# 저가 센서로 CO 농도 추정하기
### 센서 결측·이상치와 고장에 강한 가상 센서 (기계학습실습 기말 프로젝트)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yugon0929-creator/air-quality-virtual-sensor/blob/main/air_quality_project.ipynb)

## 1. 프로젝트 소개
대기 중 일산화탄소(CO)를 정확히 재는 기준 분석기는 비싸고 점검이 잦습니다. 이 프로젝트는 **값싼 금속산화물 센서 값만으로 기준 분석기의 CO 농도를 예측하는 회귀 모델(가상 센서)** 을 만들고, 실제 현장 데이터의 결측·이상치·센서 고장 문제를 다룹니다.

| 질문 | 내용 |
|---|---|
| Q1 | 실제 결측치(센서 고장 -200)와 이상치는 어떻게 처리하는 게 가장 좋은가? |
| Q2 | 어떤 모델을 골라야 하고, 시간이 지나도 성능이 유지되는가? |
| Q3 | 센서 고장이 늘어나면 어느 정도까지 쓸 만한 예측이 가능한가? |

## 2. 문제 설명 (실습과제 형식)
이 프로젝트는 실습과제에서 다룬 문제와 같은 형태로, 저가 센서 값과 시간 정보를 이용해 그 시간의 일산화탄소(CO) 농도를 예측하는 회귀 문제를 직접 정의한 것이다. 실습과제 7(파나마 전력 수요 예측)처럼 센서 데이터에 결측과 오류값이 섞여 있는데, 이 데이터는 센서 고장이 -200으로 기록되어 있고 train과 test 모두에 결측이 있다. 그렇기에 결측과 이상치를 어떻게 처리하느냐가 성능에 큰 영향을 끼치는 문제라고 생각했다.

- 예측할 값: `CO(GT)`, 기준 분석기로 잰 1시간 평균 CO 농도 (mg/m³, 실수)
- 피처 11개
  - `PT08.S1(CO)`, `PT08.S2(NMHC)`, `PT08.S3(NOx)`, `PT08.S4(NO2)`, `PT08.S5(O3)`: 저가 금속산화물 센서 5개의 1시간 평균 반응값 (숫자형, 실수)
  - `T`, `RH`, `AH`: 기온(°C), 상대습도(%), 절대습도 (숫자형, 실수)
  - `hour`, `dayofweek`, `weekend`: 날짜에서 뽑은 시각(0~23), 요일(0=월요일 ~ 6=일요일), 주말 여부(0 또는 1)
- 쓰지 않은 열: `NOx(GT)`, `NO2(GT)`, `C6H6(GT)`, `NMHC(GT)`는 다른 기준 분석기 값이라 가상 센서를 실제로 쓸 때는 없는 값이기 때문에 피처에서 뺐다.
- 데이터 구성: train은 2004-03-10 ~ 2004-12-31의 7,110행(정답 있는 행 5,526개), test는 2005-01-01 ~ 2005-04-04의 2,247행(정답 있는 행 2,148개)이다. 과거로 학습해서 미래를 예측하는 상황에 맞추기 위해 무작위가 아니라 시간순으로 나눴다.
- 결측: 센서가 꺼진 시간이 train에 228행(3.2%), test에 138행(6.1%) 있고, 이때는 센서 8개가 한꺼번에 비어 있다. 정답 CO는 train의 22.3%, test의 4.4%가 비어 있다.
- 처리 규칙: test에서 센서가 꺼진 행도 지우지 않고 모두 예측한다. 정답이 비어 있는 test 행은 채점할 때만 뺀다.
- 평가: test 기간의 RMSE로 평가하고 값이 작을수록 좋은 점수이다. R²는 참고용으로 함께 본다. test 점수를 보고 모델을 고르면 안 되기 때문에, 모델은 train 안에서 떼어 둔 검증 기간(2004년 10~12월)의 점수로 고른다.

## 3. 데이터
- 출처: UCI Machine Learning Repository, [Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality) (De Vito et al., 2008), 라이선스 CC BY 4.0
- 이탈리아 도시 도로변 장비의 1시간 평균값, 2004-03-10 ~ 2005-04-04, 9,357행 × 15열
- 원본 파일은 세미콜론(`;`) 구분, 소수점 쉼표(`,`) 형식입니다. 이 저장소의 `data/AirQualityUCI.csv`는 **같은 값을 쉼표 구분, 소수점 마침표 형식으로 바꾼 파일**입니다. 결측치는 원본과 같이 `-200`으로 남아 있고, 열별 결측 개수가 UCI 공식 설명과 일치하는 것을 확인했습니다.
- 파일 크기: 약 0.9MB

## 4. 폴더 구조
```
air-quality-virtual-sensor/
├── README.md                    # 이 파일 (실행 방법)
├── air_quality_project.ipynb    # 전체 코드 (데이터 확인 → 실험 → 결론, 실행 결과 포함)
├── data/
│   └── AirQualityUCI.csv        # 데이터 (반드시 data 폴더 안에 있어야 함)
└── figures/                     # 노트북 실행 시 그래프가 저장되는 폴더
```

## 5. 실행 방법 (Google Colab 기준)
별도 설치는 필요 없습니다. 노트북의 첫 코드 셀이 `catboost` 설치와 데이터 준비를 자동으로 합니다. 전체 실행에는 약 3~5분이 걸립니다.

### 방법 A. GitHub에서 바로 열기 (권장)
1. 위의 **Open In Colab** 배지를 누릅니다.
   - 또는 [colab.research.google.com](https://colab.research.google.com) → `파일` → `노트북 열기` → `GitHub` 탭 → 주소창에 `https://github.com/yugon0929-creator/air-quality-virtual-sensor` 입력 → `air_quality_project.ipynb` 선택
2. 메뉴에서 `런타임` → `모두 실행`을 누릅니다 (단축키 `Ctrl + F9`).
3. 첫 셀이 저장소를 `/content/air-quality-virtual-sensor`로 내려받고 그 폴더로 이동합니다. 출력에 `데이터 파일 있음: True`가 보이면 정상입니다.
4. "이 노트북은 Google에서 작성하지 않았습니다" 경고가 뜨면 `무시하고 계속하기`를 누르세요.

### 방법 B. 파일을 직접 올려서 실행
1. 이 저장소 첫 화면에서 `Code` → `Download ZIP`으로 내려받아 압축을 풉니다.
2. Colab에서 `파일` → `노트북 업로드`로 `air_quality_project.ipynb`를 엽니다.
3. 왼쪽의 폴더 아이콘(파일 탭)을 누르고, `/content` 아래에 `data` 폴더를 만든 뒤 `AirQualityUCI.csv`를 그 안에 업로드합니다.
   - 최종 경로가 반드시 **`/content/data/AirQualityUCI.csv`** 여야 합니다.
4. `런타임` → `모두 실행`을 누릅니다. 첫 셀이 데이터를 찾으면 내려받기를 건너뜁니다.

### 실행 결과 확인
- 모든 표와 그래프는 노트북 안에 출력되고, 그래프는 `figures/` 폴더에 PNG로도 저장됩니다.
- 난수 시드를 고정했으므로(`random_state=0`) 다시 실행해도 같은 숫자가 나옵니다.
- 다만 KNNImputer 결과는 실행 환경에 따라 소수점 셋째 자리가 조금 달라질 수 있습니다.
- 확인한 환경: Python 3.13, pandas 2.2 / 3.0, scikit-learn 1.9, CatBoost 1.2

## 6. 결과 요약
| 항목 | 결과 |
|---|---|
| 평가 방식 | 무작위 분할 R² 0.927 vs **시간순 분할 R² 0.705** → 무작위 분할은 성능을 부풀림, 시간순으로 평가 |
| Q1 센서 결측 | **interpolate**가 가장 좋음 (센서가 꺼진 시간 RMSE 1.074, 평균 채우기 1.457) |
| Q1 정답 결측·이상치 | 정답 보간, IQR clip 모두 효과 없거나 오히려 나빠져서 사용하지 않음 |
| Q2 모델 | 2004년 안에서는 CatBoost가 가장 좋았지만 2005년엔 Ridge가 가장 좋음 → 원인은 **센서 드리프트** (NO2 센서 평균 -26%) |
| 최종 모델 | 검증 기간(2004년 10~12월)으로 선택한 **CatBoost (NO2 센서 제외)**, test RMSE 0.727 / R² 0.716 |
| Q3 고장 한계 | 오차 +10% 이내 기준, 개별 센서 무작위 고장은 interpolate로 **45%** 까지, 장비 전체 정지는 어떤 방법이든 **5~10%** 가 한계 |

![sensor failure robustness](figures/fig6_robustness.png)

## 7. 참고문헌
- S. De Vito, E. Massera, M. Piga, L. Martinotto, G. Di Francia, "On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario", *Sensors and Actuators B: Chemical*, 129(2), 750-757, 2008.
- UCI Machine Learning Repository, Air Quality Data Set, https://archive.ics.uci.edu/dataset/360/air+quality
