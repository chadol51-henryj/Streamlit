# OpenAI Whisper 명령줄 사용법

> 설치된 버전에 따라 옵션이 조금 다를 수 있습니다. 정확한 목록은 `whisper --help`로 확인하세요.

## 설치

```bash
# ffmpeg (필수)
winget install ffmpeg        # Windows
brew install ffmpeg          # macOS

# Whisper
pip install -U openai-whisper
```

## 기본 형식

```
whisper 오디오파일 [오디오파일 ...] [옵션]
```

## 주요 옵션

| 옵션 | 설명 | 기본값 |
|---|---|---|
| `--model` | `tiny`, `base`, `small`, `medium`, `large`, `turbo` 등 | `turbo` (구버전 `small`) |
| `--language` | 음성 언어 (`Korean`, `ko`). 미지정 시 자동 감지 | 자동 |
| `--task` | `transcribe`(받아쓰기) / `translate`(영어로 번역) | `transcribe` |
| `--output_dir`, `-o` | 결과 저장 폴더 | 현재 폴더 |
| `--output_format`, `-f` | `txt`, `vtt`, `srt`, `tsv`, `json`, `all` | `all` |
| `--device` | `cpu` 또는 `cuda` | GPU 있으면 `cuda` |
| `--fp16` | 16비트 연산. CPU에서는 `False` | `True` |
| `--temperature` | 샘플링 온도 | `0` |
| `--beam_size`, `--best_of` | 디코딩 탐색 폭 / 후보 수 | `5` |
| `--initial_prompt` | 전문용어 힌트 | 없음 |
| `--word_timestamps` | 단어 단위 타임스탬프 | `False` |
| `--max_line_width`, `--max_line_count` | 자막 한 줄 길이·줄 수 (`--word_timestamps True` 필요) | 없음 |
| `--condition_on_previous_text` | 앞 문장을 참고해 문맥 유지. 반복 현상 시 `False` | `True` |
| `--threads` | CPU 스레드 수 | 자동 |
| `--verbose` | 진행 상황 출력 | `True` |

---

## `--temperature` 상세

Whisper가 글자를 고를 때 얼마나 무작위로 고를지 정하는 값입니다.

| 값 | 동작 |
|---|---|
| **0** (기본) | 확률이 가장 높은 결과만 선택. 항상 같은 결과. `--beam_size` 적용 |
| **0보다 큼** (0.2~1.0) | 확률에 따라 무작위 선택. 클수록 다양하지만 오류 위험 증가. `--best_of` 적용 |

### 자동 재시도(폴백) 관련 옵션

30초 구간마다 결과를 검사해, 이상하면 온도를 올려 그 구간을 다시 받아씁니다.

| 옵션 | 역할 | 기본값 |
|---|---|---|
| `--temperature_increment_on_fallback` | 재시도 시 온도 증가폭 | `0.2` (0 → 0.2 → … → 1.0) |
| `--compression_ratio_threshold` | 반복이 심한 결과(압축률 과다)를 실패로 판단 | `2.4` |
| `--logprob_threshold` | 평균 신뢰도가 이보다 낮으면 실패로 판단 | `-1.0` |
| `--no_speech_threshold` | 무음 구간 판단 기준 | `0.6` |

```bash
# 기본: 문제가 생긴 구간만 자동 재시도
whisper meeting.m4a --language ko --temperature 0

# 재시도 끄기
whisper meeting.m4a --language ko --temperature 0 --temperature_increment_on_fallback None

# 같은 말 반복이 심할 때
whisper meeting.m4a --language ko --temperature 0.2 --condition_on_previous_text False
```

**정리**: 대부분 기본값 0이 가장 정확합니다. 반복 문제가 생기면 온도를 올리기보다 `--condition_on_previous_text False`를 먼저 시도하세요.

---

## 예제 4가지

### ① 한국어 회의 녹음 → 텍스트와 자막 파일
```bash
whisper meeting.m4a --model medium --language Korean -f all -o ./out
```
- `--model medium`: 한국어 정확도와 속도의 균형
- `--language Korean`: 자동 감지 생략 (`ko`도 동일)
- `-f all -o ./out`: `out` 폴더에 `.txt`, `.srt`, `.vtt`, `.tsv`, `.json` 모두 저장

### ② CPU에서 빠르게 텍스트만
```bash
whisper lecture.mp3 --model small --language ko -f txt --fp16 False
```
- `--model small`: GPU 없는 PC에서도 비교적 빠름 (정확도는 낮아짐)
- `--fp16 False`: CPU는 16비트 연산 미지원 → 경고 방지

### ③ 전문용어 인식률 높이기 (컨설팅 녹취)
```bash
whisper interview.wav --language ko --initial_prompt "HACCP, CCP, 온실가스, Scope 3, 탄소중립"
```
- "해썹" → `HACCP`, "스코프 쓰리" → `Scope 3`로 받아쓸 가능성이 높아짐
- 고객사·제품·공정명 등 핵심 단어 10~20개 정도가 적당 (너무 길면 역효과)

### ④ 외국어 강의 → 영어 자막
```bash
whisper talk.mp4 --task translate -f srt
```
- 동영상도 가능 (ffmpeg가 소리만 추출)
- `--task translate`는 **영어로만** 번역. 영어 강의라면 `--language en`만 써도 됨
- 기본 `turbo` 모델은 번역에 약함 → `--model medium` 또는 `large` 지정
- 한국어 자막은 Whisper로 직접 번역 불가 (받아쓰기 후 별도 번역 필요)

---

## 팁
- 경로에 공백이 있으면 따옴표로: `whisper "C:\녹음 파일\회의 1.m4a" ...`
- 한국어는 `medium` 이상 또는 `turbo` 권장
