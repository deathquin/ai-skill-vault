---
type: plugin
name: 21st.dev MCP
status: candidate
category: design-ui
subcategory: mcp
tasks: [UI 컴포넌트 검색, React 컴포넌트 설치, UI 생성, 디자인 참고]
platforms: [claude-code, codex, cursor, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Hallmark, Astryx, hairline]
last_verified: 2026-12-21
github: https://github.com/21st-dev/magic-mcp
source: https://github.com/21st-dev/magic-mcp
install_path: 
---

# 21st.dev MCP

## 분류
**플러그인/MCP**입니다. 스킬이라기보다 AI 코딩 도구가 외부 컴포넌트 라이브러리를 검색하고 가져올 수 있게 연결해주는 MCP 서버입니다.

## GitHub
- https://github.com/21st-dev/magic-mcp

## 쉽게 말하면
21st.dev MCP는 AI에게 **UI 컴포넌트 창고 열쇠**를 주는 도구입니다.

AI가 버튼, 카드, 랜딩 섹션, 대시보드 같은 화면 요소를 처음부터 만들지 않고, 21st.dev에 있는 React/Tailwind 컴포넌트를 검색해서 프로젝트에 가져오거나 참고할 수 있습니다.

## 왜 필요한가
AI가 UI를 만들면 비슷비슷한 디자인이 나오거나, 세부 완성도가 떨어지는 경우가 많습니다. 21st.dev MCP를 쓰면 실제 컴포넌트 예시를 기반으로 더 빠르게 화면을 만들 수 있습니다.

## 어떻게 동작하는가
1. MCP 클라이언트에 21st MCP를 연결한다.
2. AI가 필요한 UI를 검색한다.
3. 컴포넌트 코드를 가져와 프로젝트에 맞게 수정한다.
4. 필요하면 새 UI 생성이나 로고 검색도 사용한다.

예전 Magic MCP는 현재 21st MCP로 통합된 것으로 보입니다. 오래된 설정이나 API 키는 다시 확인해야 합니다.

## 언제 쓰면 좋은가
- React/Tailwind 기반 화면을 빠르게 만들 때
- 랜딩 페이지, 대시보드, 카드 UI 같은 컴포넌트가 필요할 때
- 디자인 레퍼런스를 코드와 함께 가져오고 싶을 때

## 언제 조심해야 하는가
- 회사 내부 디자인 시스템이 이미 정해져 있을 때
- 가져온 컴포넌트 라이선스와 의존성을 확인하지 않을 때
- API 키가 필요한데 public 저장소에 키를 넣으려 할 때

## 장점
- UI 제작 속도가 빠르다.
- 실제 컴포넌트 기반이라 완성도가 높을 수 있다.
- Cursor, Claude Code, Codex 등 MCP 클라이언트와 연결할 수 있다.

## 단점
- 외부 서비스와 계정, API 키, 요금제에 영향을 받는다.
- 가져온 코드가 프로젝트 스타일과 맞지 않을 수 있다.
- 컴포넌트 품질과 라이선스를 직접 확인해야 한다.

## 한 줄 기억법
**21st.dev MCP = AI가 UI 컴포넌트 창고를 검색해 가져오는 연결 도구**
