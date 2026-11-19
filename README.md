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

## 2. 데이터
- 출처: UCI Machine Learning Repository, [Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality) (De Vito et al., 2008), 라이선스 CC BY 4.0
- 이탈리아 도시 도로변 장비의 1시간 평균값, 2004-03-10 ~ 2005-04-04, 9,357행 × 15열
- 원본 파일은 세미콜론(`;`) 구분, 소수점 쉼표(`,`) 형식입니다. 이 저장소의 `data/AirQualityUCI.csv`는 **같은 값을 쉼표 구분, 소수점 마침표 형식으로 바꾼 파일**입니다. 결측치는 원본과 같이 `-200`으로 남아 있고, 열별 결측 개수가 UCI 공식 설명과 일치하는 것을 확인했습니다.
- 파일 크기: 약 0.9MB

## 3. 폴더 구조
```
air-quality-virtual-sensor/
├── README.md                    # 이 파일 (실행 방법)
├── air_quality_project.ipynb    # 전체 코드 (데이터 확인 → 실험 → 결론, 실행 결과 포함)
├── data/
│   └── AirQualityUCI.csv        # 데이터 (반드시 data 폴더 안에 있어야 함)
└── figures/                     # 노트북 실행 시 그래프가 저장되는 폴더
```

## 4. 실행 방법 (Google Colab 기준)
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
- 확인한 환경: Python 3.13, pandas 2.2 / 3.0, scikit-learn 1.9, CatBoost 1.2

## 5. 결과 요약
| 항목 | 결과 |
|---|---|
| 평가 방식 | 무작위 분할 R² 0.927 vs **시간순 분할 R² 0.705** → 무작위 분할은 성능을 부풀림, 시간순으로 평가 |
| Q1 센서 결측 | **interpolate**가 가장 좋음 (센서가 꺼진 시간 RMSE 1.074, 평균 채우기 1.457) |
| Q1 정답 결측·이상치 | 정답 보간, IQR clip 모두 효과 없거나 오히려 나빠져서 사용하지 않음 |
| Q2 모델 | 2004년 안에서는 CatBoost가 가장 좋았지만 2005년엔 Ridge가 가장 좋음 → 원인은 **센서 드리프트** (NO2 센서 평균 -26%) |
| 최종 모델 | 검증 기간(2004년 10~12월)으로 선택한 **CatBoost (NO2 센서 제외)**, test RMSE 0.727 / R² 0.716 |
| Q3 고장 한계 | 오차 +10% 이내 기준, 개별 센서 무작위 고장은 interpolate로 **45%** 까지, 장비 전체 정지는 어떤 방법이든 **5~10%** 가 한계 |

![sensor failure robustness](figures/fig6_robustness.png)

## 6. 참고문헌
- S. De Vito, E. Massera, M. Piga, L. Martinotto, G. Di Francia, "On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario", *Sensors and Actuators B: Chemical*, 129(2), 750-757, 2008.
- UCI Machine Learning Repository, Air Quality Data Set, https://archive.ics.uci.edu/dataset/360/air+quality
