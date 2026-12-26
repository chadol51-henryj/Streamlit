# Git · GitHub 기본 정리

> Claude와의 대화(2026-12-26)에서 실제로 해 보며 정리한 내용입니다.

---

## 1. 커밋(commit)과 푸시(push)

| 구분 | 커밋 (commit) | 푸시 (push) |
|---|---|---|
| 하는 일 | 파일이 바뀐 상태를 **로컬 `.git`에 기록** | 로컬 커밋을 **GitHub(원격 저장소)로 업로드** |
| 인터넷 | 필요 없음 | 필요함 |
| 비유 | 문서를 고쳐 "버전 3"으로 저장해 서랍에 넣기 | 서랍 속 버전들을 회사 공유 서버에 올리기 |

```powershell
git add .                           # 커밋할 파일 고르기 (모든 변경)
git commit -m "Whisper 사용법 추가"   # 로컬에 기록
git push origin main                # GitHub의 main으로 올리기
```

**순서**: 파일 수정 → `git add` → `git commit`(로컬 기록) → `git push`(GitHub 업로드)

### 함께 쓰는 용어

| 용어 | 뜻 |
|---|---|
| **pull** | 푸시의 반대. GitHub의 새 커밋을 내 PC로 받아옴 |
| **clone** | GitHub 저장소 전체를 처음으로 내 PC에 복사 |
| **branch** | 본선(main)과 따로 작업하는 갈래 |
| **merge** | 브랜치의 작업을 main에 합침 |

---

## 2. `.git` 폴더

- 위치: 저장소 폴더 바로 안 (예: `C:\Users\USER\Documents\GitHub\.git`)
- **숨김 폴더**라 기본 화면에서는 보이지 않음
  - PowerShell: `dir -Force`
  - 탐색기: 보기 → 표시 → **숨긴 항목** 체크
- 커밋 기록, 브랜치, GitHub 주소(원격 설정)가 모두 여기에 저장됨
- **이 폴더가 있어야 git 저장소**이며, 저장소마다 하나씩 있음
- ⚠️ 직접 열어 고치거나 지우지 말 것. 지우면 커밋 기록이 모두 사라짐

```powershell
git status          # 지금 상태 (브랜치, 바뀐 파일)
git log --oneline   # 커밋 기록
```

---

## 3. 브랜치(branch)는 폴더가 아니다

- `docs/ai-tools-guide`처럼 `/`가 들어가도 **브랜치 이름 하나**일 뿐, 폴더 경로가 아님
- 브랜치는 `.git` 안에 저장되는 **커밋 기록의 이름표**
- 작업 폴더에는 **지금 선택된 브랜치 하나의 파일**만 보임
- `git switch 브랜치이름`으로 바꾸면 같은 폴더의 파일이 그 브랜치 내용으로 바뀜

```powershell
git branch                 # 브랜치 목록 (* 표시가 현재 브랜치)
git switch main            # main으로 이동
```

### main에 합치기 (merge)

```powershell
git switch main
git merge docs/ai-tools-guide      # 로컬 main에 합치기
git push origin main               # GitHub에 올리기
```

GitHub 화면에서 합칠 때: **Compare & pull request → Create pull request → Merge pull request**

### 다 쓴 브랜치 지우기 (선택)

```powershell
git branch -d docs/ai-tools-guide               # PC의 브랜치 삭제
git push origin --delete docs/ai-tools-guide    # GitHub의 브랜치 삭제
```

---

## 4. 클라우드(Claude)에서 한 커밋을 PC로 받기

Claude 채팅은 클라우드 작업 공간에서 실행되므로, Claude가 한 커밋은 **클라우드의 로컬 `.git` → GitHub** 순서로 올라갑니다.
PC의 `.git`에는 자동으로 들어오지 않으므로 PC에서 받아야 합니다.

```powershell
# 처음 한 번 (PC에 저장소가 없을 때)
cd C:\Users\USER\Documents
git clone https://github.com/chadol51-henryj/저장소이름

# 그 다음부터
cd C:\Users\USER\Documents\저장소이름
git pull
```

PC 폴더에 바로 커밋되게 하려면 **PC의 Claude Code**(PowerShell 또는 데스크톱 앱 Code 탭의 로컬 세션)에서 작업합니다.

---

## 5. GitHub 저장소 만들기 · 공개 설정 · 삭제

### 만들기 — https://github.com/new
- **Repository name** 입력
- **Public / Private** 선택 (비공개 권장)
- **Add a README file**: 기존 내용을 올릴 거라면 체크하지 않기
- **Create repository** 클릭

### 공개 ↔ 비공개 바꾸기
저장소 → **Settings → General** → 맨 아래 **Danger Zone** → **Change repository visibility** → **Change visibility**

### 삭제
저장소 → **Settings → General** → 맨 아래 **Danger Zone** → **Delete this repository** → 안내에 따라 확인 → `계정/저장소이름` 입력 → 삭제

- 파일, 커밋 기록, 이슈, 설정이 모두 삭제됨
- **90일 안에는 복구 가능**: 프로필 사진 → Settings → Repositories → **Deleted repositories** → Restore
