# AI Skill Vault

AI 스킬·플러그인·워크플로우를 정리해두고, 특정 업무를 AI에게 맡길 때 적합한 도구를 고르기 위한 Obsidian Vault입니다.

이 Vault는 특정 컴퓨터에 종속되지 않도록 GitHub public 저장소로 관리하는 것을 전제로 합니다. 노트북, 집 컴퓨터, 회사 컴퓨터 등 여러 환경에서 clone/pull 해서 같은 기준으로 사용할 수 있습니다.

## AI에게 이렇게 말하기

GitHub public 저장소를 웹으로 읽을 수 있는 AI에게는 clone 없이 이렇게 말합니다. 이 방식이 기본입니다.

> https://github.com/deathquin/ai-skill-vault 저장소의 `00_Index.md`와 `registry.json`을 먼저 읽고, 이 작업에 맞는 스킬을 골라줘. 후보를 고른 뒤에는 해당 항목 노트까지 읽고, 왜 그걸 골랐는지와 겹치는 대안은 무엇인지 알려줘.

웹 접근이 안 되거나, 로컬에서 직접 수정·검증해야 할 때만 clone해서 경로로 말합니다.

특정 컴퓨터 경로를 아는 경우:

> `C:\Users\deathquin\IdeaProjects\AI-Skill-Vault`의 `00_Index.md`와 `registry.json`을 먼저 읽고, 이 작업에 맞는 스킬을 골라줘.

GitHub 저장소를 clone한 다른 컴퓨터에서는 경로만 바꿔서 말합니다.

> 이 저장소의 `00_Index.md`와 `registry.json`을 먼저 읽고, 이 작업에 맞는 스킬을 골라줘.

## 사용 방법

1. GitHub에서 이 저장소를 clone한다.
2. Obsidian에서 clone한 폴더를 Vault로 연다.
3. 새 스킬은 `Templates/Skill-Template.md`, 새 플러그인은 `Templates/Plugin-Template.md`를 복사해서, 맞는 카테고리 하위 폴더에 작성한다.
4. 항목을 추가·수정하면 `registry.json`도 함께 갱신한다.
5. 변경 후 commit/push 하고, 다른 컴퓨터에서는 pull 해서 최신 상태를 맞춘다.

## 카테고리 안내

`Skills/`와 `Plugins/` 아래 항목은 용도별 카테고리 폴더로 나뉘어 있습니다. 처음 보는 분은 아래에서 지금 하려는 작업과 맞는 카테고리를 찾고, 그 폴더 안의 노트를 읽으면 됩니다. 각 노트에는 언제 쓰는지, 언제 쓰지 않는지, 장단점과 GitHub 주소가 적혀 있습니다.

### `dev-workflow` — 개발 워크플로우

AI로 소프트웨어를 개발하는 과정 자체를 돕는 도구들입니다. 스펙 작성, 작업 분해, 구현, 검증, PR 정리처럼 개발 절차를 단계별로 나눠 맡길 때 사용합니다.

- 예: Spec Kit(스펙·설계), Superpowers(구현·TDD·리뷰), ponytail(과잉 구현 방지), Context7(최신 라이브러리 문서), GitHub MCP(이슈·PR·CI 조회), Playwright MCP(브라우저 검증), Chrome DevTools MCP(브라우저 디버깅), Serena(심볼 단위 코드 탐색), skill-creator(스킬 제작·평가), grill-me(요구사항 인터뷰), code-review(PR 자동 리뷰), commit-commands(커밋·푸시·PR 명령), improve-codebase-architecture(구조 정기 점검), handoff(인수인계 문서), OpenSpec(변경 스펙 관리)
- 이런 작업에: 새 기능 개발, 리팩터링, 버그 수정 절차를 체계화하고 싶을 때

### `design-ui` — 디자인/UI

웹·앱 화면의 디자인 품질을 높이는 도구들입니다. AI가 만든 티가 나는 화면을 피하고, 레이아웃·색상·타이포그래피 같은 디자인 결정을 근거 있게 내릴 때 사용합니다.

- 예: hallmark, impeccable, taste-skill(디자인 규칙·점검), ui-ux-pro-max-skill(디자인 자료 검색), Astryx(디자인 시스템)
- 이런 작업에: 새 페이지 디자인, 기존 화면 다듬기, UI 컴포넌트 선택

### `prompt-writing` — 프롬프트·글쓰기

AI에게 주는 지시문(프롬프트)을 잘 쓰거나, AI가 쓴 글을 자연스럽게 다듬는 도구들입니다.

- 예: prompt-master(프롬프트 작성·개선), im-not-ai(한국어 AI 티 제거), fluent-korean(자연스러운 한국어 출력)
- 이런 작업에: 다른 AI 도구에 넣을 프롬프트를 만들 때, 보고서·문서를 자연스러운 한국어로 고칠 때

### `docs-diagram` — 문서·다이어그램

문서를 만들거나 변환하고, 구조를 그림으로 표현하는 도구들입니다.

- 예: archify(아키텍처·흐름 다이어그램), MarkItDown(PDF·오피스 문서를 Markdown으로 변환), Anthropic Document Skills(PPT·Word·Excel·PDF 생성)
- 이런 작업에: 시스템 구조 설명, 워크플로우 도식화, 문서를 AI가 읽기 좋은 형태로 바꿀 때

### `security` — 보안

코드와 시스템의 보안 취약점을 점검하는 도구들입니다.

- 예: security-audit(AI 에이전트 기반 보안 감사), security-guidance(코딩 도중 보안 경고)
- 이런 작업에: 배포 전 보안 점검, 취약점 후보 찾기와 검증

### `context-cost` — 컨텍스트·비용

AI에게 보내는 입력(컨텍스트)을 줄여 토큰 비용과 응답 품질을 관리하는 도구들입니다.

- 예: headroom(도구 출력·로그·파일 압축), RTK(셸 명령 출력 압축), caveman(짧은 답변으로 출력 토큰 절약), Context Mode(도구 출력 격리), claude-mem(세션 간 기억으로 재설명 절감), ccusage(토큰 사용량 측정으로 절감 효과 검증)
- 이런 작업에: 긴 로그·큰 코드베이스를 다루며 비용이 부담될 때, 에이전트 실행이 길어질 때

### `data-db` — 데이터·DB

데이터베이스를 에이전트가 직접 조회·분석하게 해주는 도구들입니다. 실제 스키마와 데이터를 근거로 코딩하고, 느린 쿼리를 진단할 때 사용합니다. DB 접근 권한이 걸리므로 읽기 전용·최소 권한으로 시작하는 것이 원칙입니다.

- 예: Postgres MCP Pro(PostgreSQL 스키마 조회·쿼리 튜닝), Supabase MCP(Supabase 프로젝트 관리)
- 이런 작업에: 쿼리 성능 분석, 데이터 모델 검토, 마이그레이션 전 상태 파악

### `research-web` — 리서치·웹

웹에서 자료를 찾고 수집해 근거를 갖추는 도구들입니다. 모델의 학습 데이터만으로 답하기 어려운 최신 정보나, 설계 결정의 근거 자료가 필요할 때 사용합니다.

- 예: Exa MCP(본문 추출까지 해주는 웹 검색), Firecrawl MCP(웹사이트를 Markdown으로 추출), research(1차 출처 조사 절차)
- 이런 작업에: 기술 동향·라이브러리 비교 조사, 공식 문서 수집, 결정 근거 자료 정리

카테고리가 겹쳐 보이면 주된 용도 하나로 정합니다. 예를 들어 한국어 출력 스타일은 `prompt-writing`, 화면 디자인 규칙은 `design-ui`에 둡니다. 새 카테고리는 기존 8개로 설명이 안 될 때만 추가합니다.

## 작성 원칙

- 특정 컴퓨터의 절대 경로에 의존하지 않는다.
- 실제 설치 경로는 컴퓨터마다 다를 수 있으므로, 가능하면 상대 경로나 설치 방법 중심으로 적는다.
- GitHub 주소가 있는 항목은 `github` 필드와 본문에 함께 적는다.
- ChatGPT용인지 Claude용인지 Gemini용인지는 폴더로 나누지 않고 `platforms` 필드로 구분한다. 예: `chatgpt`, `claude`, `claude-code`, `gemini`, `gemini-cli`, `codex`, `cursor`, `github-copilot`, `generic`.
- 실제로 써본 환경은 `tested_on`에 적는다. 지원한다고 적힌 것과 직접 검증한 것을 구분하기 위해서다.
- public 저장소이므로 비밀번호, 토큰, API 키, 회사 내부 정보, 개인정보를 넣지 않는다.
- 상태값은 `candidate`, `testing`, `adopted`, `deprecated` 중 하나를 사용한다.
- 항목은 카테고리 하위 폴더(`Skills/<category>/`, `Plugins/<category>/`)에 두고, 노트 frontmatter와 `registry.json`의 `category` 필드도 같은 값으로 맞춘다. 카테고리 값: `dev-workflow`(개발 워크플로우), `design-ui`(디자인/UI), `prompt-writing`(프롬프트·글쓰기), `docs-diagram`(문서·다이어그램), `security`(보안), `context-cost`(컨텍스트·비용), `data-db`(데이터·DB), `research-web`(리서치·웹).
- 실제 `SKILL.md` 실행 파일은 각 프로젝트 경로에 두고, 여기에는 선택 기준·평가·실패 사례를 기록한다.

## 폴더 구조

- `00_Index.md` — 전체 입구와 선택 규칙
- `01_AI-READING-GUIDE.md` — AI가 읽는 순서
- `registry.json` — 기계가 읽기 쉬운 항목 목록
- `Skills/<category>/` — 개별 스킬 카드 (카테고리별 하위 폴더)
- `Plugins/<category>/` — 플러그인·프레임워크·MCP 카드 (카테고리별 하위 폴더)
- `Workflows/` — 업무별 조합
- `Decisions/` — 선택·폐기 이유와 실패 기록
- `Templates/` — 새 카드 템플릿
- `Inbox/` — 아직 평가하지 않은 후보
