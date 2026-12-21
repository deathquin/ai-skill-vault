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

## 작성 원칙

- 특정 컴퓨터의 절대 경로에 의존하지 않는다.
- 실제 설치 경로는 컴퓨터마다 다를 수 있으므로, 가능하면 상대 경로나 설치 방법 중심으로 적는다.
- GitHub 주소가 있는 항목은 `github` 필드와 본문에 함께 적는다.
- ChatGPT용인지 Claude용인지 Gemini용인지는 폴더로 나누지 않고 `platforms` 필드로 구분한다. 예: `chatgpt`, `claude`, `claude-code`, `gemini`, `gemini-cli`, `codex`, `cursor`, `github-copilot`, `generic`.
- 실제로 써본 환경은 `tested_on`에 적는다. 지원한다고 적힌 것과 직접 검증한 것을 구분하기 위해서다.
- public 저장소이므로 비밀번호, 토큰, API 키, 회사 내부 정보, 개인정보를 넣지 않는다.
- 상태값은 `candidate`, `testing`, `adopted`, `deprecated` 중 하나를 사용한다.
- 항목은 카테고리 하위 폴더(`Skills/<category>/`, `Plugins/<category>/`)에 두고, 노트 frontmatter와 `registry.json`의 `category` 필드도 같은 값으로 맞춘다. 카테고리 값: `dev-workflow`(개발 워크플로우), `design-ui`(디자인/UI), `prompt-writing`(프롬프트·글쓰기), `docs-diagram`(문서·다이어그램), `security`(보안), `context-cost`(컨텍스트·비용).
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
