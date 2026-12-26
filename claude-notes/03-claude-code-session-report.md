# Windows에서 Claude Code 설치 및 세션 리포트 만들기

## 1단계: PowerShell 열기
시작 메뉴에서 **PowerShell** 실행. 프롬프트가 `PS C:\Users\...>`처럼 **PS**로 시작하면 정상입니다.
(`PS` 없이 `C:\...>`만 보이면 CMD이므로 다시 여세요.)

## 2단계: Claude Code 설치
```powershell
irm https://claude.ai/install.ps1 | iex
```
- 다운로드 중 진행 표시가 없으니 끝날 때까지 기다립니다.
- 설치 후 **PowerShell 창을 새로 열고** 확인:
```powershell
claude --version
```
- `claude`를 찾을 수 없다는 오류 → PATH 설정 문제
- 다른 설치 방법: `winget install Anthropic.ClaudeCode` (자동 업데이트 안 됨 → `winget upgrade Anthropic.ClaudeCode`)

**함께 설치 권장**
- **Git for Windows** (https://git-scm.com/downloads/win): 없으면 PowerShell을 셸로 사용
- **Node.js**: 세션 리포트 도구 실행에 필요 → `winget install OpenJS.NodeJS.LTS`

## 3단계: 실행 및 로그인
```powershell
cd C:\Users\USER
claude
```
처음 실행 시 Claude 계정으로 로그인합니다.

## 4단계: session-report 플러그인 설치
Claude Code 화면 안에서:
```
/plugin install session-report@claude-plugins-official
```
또는 `/plugin` → **Discover**에서 찾아 설치

## 5단계: 리포트 만들기
```
/session-report          # 최근 7일
/session-report 30d      # 최근 30일
/session-report all      # 전체 기간
```
현재 폴더에 `session-report-날짜.html`이 생성됩니다. 더블클릭하면 브라우저에서 열립니다.

---

## ⚠️ 리포트가 비어 있을 때

리포트 도구는 **명령을 실행한 컴퓨터**의 `.claude\projects` 폴더를 읽습니다.

| 실행 위치 | 읽는 폴더 | 결과 |
|---|---|---|
| claude.ai / Claude 앱 **채팅창** | 클라우드 서버의 `.claude\projects` | 비어 있음 |
| PC의 **PowerShell Claude Code** | `C:\Users\USER\.claude\projects` | 기록 있음 |
| 데스크톱 앱 **Code 탭 + 로컬 폴더** | PC의 `.claude\projects` | 기록 있음 |

- 채팅창에서 `/session-report:session-report`를 실행하면 클라우드에서 돌기 때문에 PC 기록을 볼 수 없습니다.
- 반드시 PC에서 실행하는 Claude Code(PowerShell 또는 데스크톱 앱 Code 탭의 로컬 세션)에서 실행하세요.
- 오류가 나면 `node -v`로 Node.js 설치 여부를 확인하세요.

## 참고
- Claude Code 공식 문서: https://code.claude.com/docs/en/overview
- session-report 플러그인: https://claude.com/marketplace/plugins/session-report
