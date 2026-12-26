# 운영 방법

새 센서값으로 예측할 때, 학습 데이터가 바뀌었을 때, 서버에 올릴 때 해야 할 일을 정리했습니다.

---

## 1. 오늘의 센서값으로 예측만 할 때 → 재학습 불필요

`tginfokor.com/index_lgbm.html`에서 **측정 일시와 최신 센서값을 입력하고 "수량 예측 실행"**을 누르면 됩니다. 모르는 값은 비워 두어도 됩니다.

센서값이 매시간 바뀌는 것만으로는 재학습할 필요가 없습니다. 그건 **입력값**입니다.

## 2. 학습용 CSV가 갱신됐을 때 → 재학습

**① CSV 교체**
- `Scripts` 폴더에 **`2021_환경_통합_AI_연습용_cleaned.csv`라는 같은 이름**으로 저장
- 컬럼 이름 유지: `담당자`, `농가명`, `측정시간`, `온도_외부`, `풍속_외부`, `일사량_외부`, `누적일사량_외부`, `잔존CO2`, `수량`
- 파일 이름을 바꾸려면 스크립트 위쪽 `CSV_PATH = '…'` 한 줄만 수정

**② 실행**

| 목적 | 실행 파일 | 만들어지는 파일 | 서버에 올릴 위치 |
|---|---|---|---|
| LightGBM 웹 (주력) | `python train_lgbm.py` | `web_lgbm\models_lgbm\*.json` | `tginfokor.com/models_lgbm/` |
| 지난 모델 웹·데스크톱 앱 (선택) | `python train_kfold_ensemble.py` | `models\*.json`, `web\models\*.json` | 지난 페이지가 읽는 `models` 폴더 |

**③ 업로드**: JSON 3개만 덮어써서 올리고 Ctrl+F5로 새로고침. HTML은 다시 올릴 필요 없음

**④ 확인**: 웹 화면의 "학습 ○○○건 · … · 날짜 시각" 문구가 방금 실행한 시각과 늘어난 건수로 바뀌었는지 확인

**언제 재학습하나**
- 새 계절(월)이나 새 농가의 데이터가 생겼을 때 (학습 범위 밖은 예측이 부정확)
- 데이터가 크게 늘었을 때 (예: 월 1회)

## 3. 서버 경로 (tginfokor.com)

| PC 파일 | 서버 위치 |
|---|---|
| `web_lgbm\index_lgbm.html` | `/index_lgbm.html` (사이트 최상위) |
| `web_lgbm\models_lgbm\paprika.json` | `/models_lgbm/paprika.json` |
| `web_lgbm\models_lgbm\cucumber.json` | `/models_lgbm/cucumber.json` |
| `web_lgbm\models_lgbm\melon.json` | `/models_lgbm/melon.json` |

- LightGBM 페이지의 모델 폴더를 `models`가 아니라 `models_lgbm`으로 한 것은, 지난 페이지(`index_paprika.html`)가 최상위의 `models` 폴더를 쓰기 때문입니다.
- `index.html`을 PC에서 **더블클릭해서 열면 모델을 읽지 못합니다** (브라우저 보안 정책). 올리기 전 확인은 `python -m http.server 8000` 후 `http://localhost:8000`

## 4. 자주 난 오류

| 증상 | 원인 | 해결 |
|---|---|---|
| `CSV에 없는 컬럼: ['잔존CO2']` | 한셀에서 헤더를 고치고 저장하지 않음, 또는 `C02`(숫자 0) 오타 | Ctrl+S로 CSV 형식 저장. 스크립트가 출력하는 컬럼 목록 확인 |
| `[참외] 데이터가 너무 적습니다 (0건)` | 참외의 누적일사량이 전부 빈칸 → `dropna`로 전부 제외 | v2 스크립트가 일사량으로 계산해 채움 |
| 웹에서 `Expected ',' or ']' after array element … position 21675` | JSON이 **중간까지만 업로드**됨 (FTP 전송 잘림) | 서버 파일 크기를 PC와 비교, 다시 업로드, 전송 유형을 바이너리로, 학습이 끝난 뒤 업로드 |
| 웹에서 "모델 파일이 아직 업로드되지 않았습니다" | 경로 불일치 (`models` ↔ `models_lgbm`) | 위 서버 경로 표대로 배치 |
| 앱 실행 시 예전 결과 | 예전 6개 변수 스크립트(`paprika_train_kfold_ensemble.py`) 실행 | v2 `train_kfold_ensemble.py`로 덮어쓰기 |
