# 모델 파일 정리

학습 스크립트를 실행하면 생기는 파일들의 역할과, 무엇을 남기고 무엇을 지워도 되는지 정리했습니다.

---

## 1. 파일별 역할 (지난 모델: 신경망 + 랜덤포레스트)

| 파일 | 형식 | 누가 쓰나 | 예측에 사용 |
|---|---|---|---|
| `paprika.json`, `cucumber.json`, `melon.json` | JSON | 데스크톱 앱(`paprika_yield_app.py`)과 웹 페이지 | ✅ |
| `*_rf_final.pkl` | pkl | `feature_importance.py` (중요도 분석) | ❌ 분석용 보관 |
| `*_scaler_fold*.pkl` | pkl | 사용 안 함 | ❌ 같은 내용이 JSON 안에 있음 |
| `*_nn_fold*.keras` | Keras | 사용 안 함 | ❌ 같은 내용이 JSON 안에 있음 |

JSON 한 파일 안에 신경망 4개의 가중치, 표준화 값, 랜덤포레스트의 나무 구조가 모두 들어 있습니다.

## 2. pkl 대신 JSON을 쓰는 이유

| 이유 | 설명 |
|---|---|
| 웹 브라우저 호환 | pkl은 파이썬 전용 형식이라, FTP로 올린 웹 페이지(JavaScript)에서 열 수 없음 |
| 앱·웹 결과 일치 | 둘 다 같은 JSON을 읽어, 같은 값을 넣으면 같은 예측이 나옴 |
| 가볍고 빠름 | 앱이 TensorFlow를 불러오지 않아 바로 실행됨. scikit-learn 버전이 바뀌어도 열리지 않는 문제가 없음 |

LightGBM도 같은 방식입니다. 예측용은 JSON(앱·웹 공용), 보관·분석용은 LightGBM 자체 형식(`.txt`)을 선택적으로 둡니다.

## 3. models 폴더가 1.4GB가 된 이유

- **예전 6개 변수 버전이 남긴 한글 이름 파일들** 때문입니다 (`파프리카_*`, `오이_*`, `참외_*`, 작물당 13개).
- 그중 대부분은 예전 RF 파일(`*_rf_fold*.pkl`)입니다. 나무 300개에 깊이 제한이 없어서 파일 하나가 수백 MB까지 커졌습니다.
- v2는 나무 40개, 깊이 10으로 제한해 `paprika_rf_final.pkl`도 4MB 정도입니다.

| 파일 | 지워도 되나 |
|---|---|
| 한글 이름 파일 전부 (`파프리카_*`, `오이_*` 등) | ✅ 삭제. 지금 앱과 웹은 쓰지 않음 |
| `*_nn_fold*.keras`, `*_scaler_fold*.pkl` | ✅ 삭제 가능 |
| `*_rf_final.pkl` | `feature_importance.py`를 다시 돌릴 거라면 남겨 둠 |
| `paprika.json`, `cucumber.json`, `melon.json` | ❌ 남겨 둠. 데스크톱 앱이 이 파일로 예측함 |

## 4. 스크립트별 용도

| 파일 | 용도 | 꼭 필요한가 |
|---|---|---|
| `paprika_yield_app.py` | 데스크톱 앱. 값을 넣고 예측 | ✅ |
| `train_kfold_ensemble.py` | 지난 모델 학습 엔진. 앱의 "이 작물 모델 다시 학습" 버튼도 이 파일을 사용 | ✅ (앱과 같은 폴더) |
| `train_lgbm.py` | LightGBM 학습 엔진. 웹용 JSON 생성 | ✅ (LightGBM 웹을 쓸 때) |
| `feature_importance.py` | 변수별 중요도(%) 확인 | 선택 |
| `compare_models.py` | 두 모델을 같은 시험 데이터로 채점 | 선택 |

학습 스크립트와 분석 스크립트는 **PC에서만 실행**하고 서버에는 올리지 않습니다. 웹 페이지가 쓰는 것은 JSON뿐입니다.

## 5. PC 폴더 구조

```
C:\Users\USER\anaconda3\Scripts\
 ├─ paprika_yield_app.py
 ├─ train_kfold_ensemble.py
 ├─ train_lgbm.py
 ├─ feature_importance.py          (선택)
 ├─ compare_models.py              (선택)
 ├─ 2021_환경_통합_AI_연습용_cleaned.csv
 ├─ models\                        ← 지난 모델 JSON (데스크톱 앱이 사용)
 ├─ models_lgbm\                   ← LightGBM 보관용 .txt
 ├─ web\
 │   ├─ index.html                 ← 서버에는 index_paprika.html 로 올림
 │   └─ models\                    ← 지난 모델 웹용 JSON
 └─ web_lgbm\
     ├─ index_lgbm.html
     └─ models_lgbm\               ← LightGBM 웹용 JSON
```
