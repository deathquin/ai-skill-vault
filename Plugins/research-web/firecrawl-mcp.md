---
type: plugin
name: Firecrawl MCP
status: candidate
category: research-web
subcategory: web-extraction-mcp
tasks: [웹 스크래핑, 크롤링, 사이트 Markdown 변환, 구조화 추출]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [exa-mcp, research, markitdown]
last_verified: 2026-12-21
github: https://github.com/firecrawl/firecrawl-mcp-server
source: https://github.com/firecrawl/firecrawl-mcp-server
install_path:
---

# Firecrawl MCP

## 분류
**플러그인/MCP 서버**입니다. Firecrawl의 공식 MCP 서버로, MCP 저장소 기준 GitHub 스타 약 8천 개 수준입니다(2026-12 확인). 웹사이트를 AI가 읽기 좋은 Markdown으로 바꿔주는 추출 도구입니다.

## GitHub
- https://github.com/firecrawl/firecrawl-mcp-server

## 쉽게 말하면
웹사이트를 통째로 읽어서 광고·메뉴 같은 군더더기를 걷어내고, 본문만 깔끔한 Markdown으로 정리해 에이전트에게 주는 도구입니다.

한 페이지만 긁는 스크래핑, 사이트 전체를 돌아다니는 크롤링, 사이트 구조를 파악하는 사이트맵, 스키마를 정해 원하는 필드만 뽑는 구조화 추출까지 지원합니다.

## 왜 필요한가
- 문서 사이트나 제품 페이지는 HTML 그대로는 에이전트가 읽기 어렵고 토큰도 많이 듭니다.
- 자바스크립트로 렌더링되는 페이지는 단순 fetch로 본문이 안 잡히는 경우가 많습니다.
- 여러 페이지에 흩어진 정보를 한 번에 모아 비교·요약하려면 크롤링이 필요합니다.

## 어떻게 동작하는가
- MCP 서버로 연결하고 API 키로 인증합니다.
- scrape: 지정한 URL 하나를 Markdown으로 변환합니다.
- crawl: 시작 URL에서 링크를 따라가며 여러 페이지를 수집합니다.
- map: 사이트의 URL 구조를 파악합니다.
- extract: 스키마를 주면 페이지에서 구조화된 데이터(JSON)를 뽑아냅니다.

## 언제 쓰면 좋은가
- 공식 문서 사이트를 통째로 읽고 요약·비교할 때
- 경쟁 제품·가격 페이지처럼 구조가 일정한 페이지를 정기적으로 수집할 때
- 웹 자료를 Markdown으로 바꿔 Vault나 프로젝트 문서에 넣을 때

## 언제 조심해야 하는가
- API 키와 사용량 기반 비용이 있습니다. 크롤링 범위를 좁히지 않으면 비용과 토큰이 함께 늘어납니다.
- 대상 사이트의 이용 약관과 robots 정책을 존중해야 합니다. 무단 대량 수집은 분쟁 소지가 있습니다.
- 긁어온 웹 콘텐츠는 **신뢰할 수 없는 입력**입니다. 페이지 안에 숨은 지시문(프롬프트 인젝션)이 있을 수 있으니, 에이전트가 그 내용을 명령으로 따르지 않게 해야 합니다.
- 로그인 뒤의 페이지나 개인정보가 든 페이지는 다루지 않는 것이 원칙입니다.

## 내 워크플로우에서의 위치
조사 단계에서 특정 사이트를 깊게 읽어야 할 때 꺼내는 도구입니다. Exa로 후보를 찾고, Firecrawl로 본문을 깊게 가져오는 조합이 자연스럽습니다.

## 장점
- 자바스크립트 렌더링 페이지까지 본문을 잘 뽑아낸다.
- Markdown 변환 품질이 좋아 토큰 효율이 높다.
- 구조화 추출로 표·가격 같은 데이터를 JSON으로 받을 수 있다.

## 단점
- 유료 API라 대량 크롤링은 비용이 든다.
- 사이트 약관·차단 정책을 신경 써야 한다.
- 수집한 콘텐츠의 신뢰성은 별도로 검증해야 한다.

## 다른 도구와의 관계
- Exa MCP: 저쪽이 "찾기", 이쪽이 "깊게 긁어오기"입니다.
- MarkItDown: 저쪽은 로컬 파일(PDF·오피스)을 Markdown으로 바꾸고, 이쪽은 웹 페이지를 바꿉니다.
- research 스킬: 조사 절차 쪽이고, Firecrawl은 그 절차에서 쓰는 수집 도구입니다.

## 한 줄 기억법
**Firecrawl = 웹사이트를 AI가 읽기 좋은 Markdown으로 긁어오는 도구**
