# MCP 서버 5종 사용법

Context7 · Playwright MCP · GitHub MCP · MarkItDown · Filesystem MCP

---

## 공통: 설치 방법

MCP 서버는 **Claude Desktop** 또는 **Claude Code**에 등록해서 사용합니다.

- **Claude Desktop**: 설정 → Developer → *Edit Config* → `claude_desktop_config.json` 편집
  - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
  - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
  - 저장 후 앱을 **완전히 종료했다가 다시 실행**해야 적용됩니다.
- **Claude Code**: 터미널에서 `claude mcp add 이름 -- 실행명령`
- **필요한 것**: 1·2·3·5번은 Node.js(npx, 18 이상 권장), 4번은 Python

---

## 1. Context7 — 최신 라이브러리 문서 가져오기

**하는 일**: AI가 코드를 짤 때 해당 라이브러리의 최신 공식 문서를 찾아서 참고하게 합니다.
도구: `resolve-library-id`(라이브러리 찾기), `query-docs`(문서 조회)

**이럴 때 사용**
- 버전이 바뀌어 AI가 알려준 코드에서 오류가 날 때
- Google Apps Script, pandas, scikit-learn, Next.js처럼 자주 업데이트되는 도구로 코딩할 때

**설치**
- claude.ai 커넥터에서 연결 (Desktop, Claude Code에서도 함께 사용 가능)
- Claude Code: `claude mcp add context7 -- npx -y @upstash/context7-mcp`
- API 키는 선택 사항 (요청 한도 확대·비공개 저장소용, context7.com/dashboard에서 발급)

**예제 프롬프트**
> pandas 최신 버전 기준으로 양파 경매가 CSV를 주 단위로 리샘플링하는 코드 짜줘. **use context7**

> Google Apps Script에서 UrlFetchApp으로 공공데이터 API 호출하고 시트에 저장하는 최신 방법 알려줘. use context7

프롬프트 끝에 **"use context7"**을 붙이면 문서를 먼저 확인하고 답합니다.

---

## 2. Playwright MCP — 브라우저 자동 조작

**하는 일**: AI가 실제 브라우저를 열어 페이지 이동, 클릭, 입력, 스크린샷, 내용 읽기를 합니다. (Microsoft 제작)

**이럴 때 사용**
- 직접 만든 웹앱 테스트 (HACCP 앱 탭이 잘 열리는지, 폼 입력이 시트에 저장되는지)
- 로그인 없이 볼 수 있는 웹페이지에서 반복적으로 정보 수집
- 블로그 글이 모바일 화면에서 어떻게 보이는지 확인

**설치**
```json
"playwright": {
  "command": "npx",
  "args": ["@playwright/mcp@latest"]
}
```
Claude Code: `claude mcp add playwright -- npx @playwright/mcp@latest`

**예제 프롬프트**
> tginfokor.com의 HACCP 페이지를 열어서 모든 탭을 하나씩 눌러보고, 에러 나는 탭이 있으면 알려줘.

> 주역 운세 사이트에서 괘를 하나 뽑는 과정을 실행해 보고, 결과 화면을 스크린샷으로 보여줘.

⚠️ 결제, 로그인, 글 게시처럼 되돌릴 수 없는 동작은 직접 확인한 뒤 진행하세요.

---

## 3. GitHub MCP — 저장소, 이슈, PR 관리

**하는 일**: GitHub 공식 서버. 저장소 검색, 이슈 관리, PR 리뷰 등을 대화로 처리합니다.

**이럴 때 사용**
- GitHub에서 찾은 오픈소스(예: 데일리 브리프봇)의 구조를 빠르게 파악할 때
- 내 저장소의 이슈 정리, 코드 수정 후 PR 생성

**설치 (원격 서버, 권장)**
- 서버 주소: `https://api.githubcopilot.com/mcp/`
- 인증: GitHub 개인 액세스 토큰(PAT)을 `Authorization: Bearer 토큰` 헤더로 넣거나 OAuth 로그인
- Claude Code:
  ```
  claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer 내_PAT"
  ```
- 실수가 걱정되면 읽기 전용 모드로 설정 가능

**예제 프롬프트**
> 이 저장소의 README와 폴더 구조를 보고, 데일리 브리프봇이 어떤 순서로 동작하는지 설명해줘.

> 내 auction-price 저장소에 열려 있는 이슈를 우선순위별로 정리해줘.

---

## 4. MarkItDown — 문서를 Markdown으로 변환

**하는 일**: Microsoft 제작. PDF, Word, Excel, PPT, HTML, 이미지 등을 AI가 읽기 좋은 Markdown으로 바꿉니다.
MCP 도구: `convert_to_markdown`

**이럴 때 사용**
- RAG·파인튜닝용 데이터 전처리 (주역 원문 PDF, 해설서)
- HACCP 기준서, 탄소중립 보고서(Word·PDF)를 AI로 분석하기 전 정리
- Excel 표를 Markdown 표로 바꿔 블로그 글에 넣을 때

**설치**
```
pip install markitdown-mcp
```
```json
"markitdown": {
  "command": "markitdown-mcp",
  "args": []
}
```
Claude Desktop에서는 공식적으로 Docker 이미지 실행을 권장합니다 (의존성 포함, 오류 적음).

**예제 프롬프트**
> C:\자료\HACCP_기준서.pdf를 Markdown으로 변환해서 중요관리점(CCP) 항목만 표로 뽑아줘.

> 대진이엔지 에너지사용량.xlsx를 Markdown으로 바꿔서 월별 전력 사용 추이를 요약해줘.

---

## 5. Filesystem MCP — 내 컴퓨터 폴더 읽기·쓰기

**하는 일**: 지정한 폴더 안에서만 파일 읽기, 쓰기, 검색, 이동을 합니다. 지정하지 않은 폴더는 접근할 수 없습니다.

**이럴 때 사용**
- 프로젝트 폴더의 코드를 AI가 직접 읽고 수정
- 블로그 원고 폴더에서 파일명 일괄 정리, 키워드 검색
- MarkItDown과 함께: 폴더의 PDF 전체를 변환해 같은 폴더에 저장

**설치** (마지막 인자에 허용할 폴더 경로)
```json
"filesystem": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem",
           "C:\\Users\\USER\\Documents\\projects"]
}
```

**예제 프롬프트**
> projects 폴더에서 'katRealTime2'가 들어간 파이썬 파일을 모두 찾아서 API 키가 코드에 하드코딩된 곳이 있는지 확인해줘.

> blog_drafts 폴더의 .md 파일을 날짜순으로 이름 바꾸고 목록을 index.md로 만들어줘.

---

## 5개를 한 번에 등록하는 설정 예시 (Claude Desktop, Windows)

```json
{
  "mcpServers": {
    "context7":   { "command": "npx", "args": ["-y", "@upstash/context7-mcp"] },
    "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] },
    "github": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.githubcopilot.com/mcp/",
               "--header", "Authorization: Bearer 내_PAT"]
    },
    "markitdown": { "command": "markitdown-mcp", "args": [] },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\USER\\Documents"]
    }
  }
}
```

> GitHub은 원격 서버라서 Desktop 설정 파일에서는 `mcp-remote`로 연결하는 방식을 예시로 넣었습니다.
> 설정 → 커넥터 → *사용자 지정 커넥터 추가*에서 URL을 직접 넣는 방식도 있습니다.
> ⚠️ PAT 같은 토큰은 이 저장소에 커밋하지 마세요.

---

## 조합 활용 예

| 시나리오 | 사용 흐름 |
|---|---|
| 주역 데이터셋 구축 | Filesystem으로 원문 폴더 읽기 → MarkItDown으로 PDF 변환 → 정리 데이터 저장 |
| HACCP 앱 개선 | Filesystem으로 `index_haccp.html` 수정 → Context7로 Apps Script 문법 확인 → Playwright로 화면 테스트 |
| 오픈소스 참고 개발 | GitHub로 브리프봇 저장소 분석 → Context7로 라이브러리 문서 확인 → Filesystem으로 내 버전 작성 |

처음에는 **MarkItDown + Filesystem**부터 시작하는 것을 권장합니다.

### 참고 링크
- Context7: https://context7.com
- GitHub MCP Server: https://github.com/github/github-mcp-server
- MarkItDown: https://github.com/microsoft/markitdown
- Playwright MCP: https://github.com/microsoft/playwright-mcp
