---
type: plugin
name: Perplexity MCP
status: candidate
category: research-web
subcategory: mcp-server
tasks: [웹 검색, 딥 리서치, 인용 답변, 실시간 정보]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Exa MCP, Firecrawl MCP, research]
last_verified: 2026-12-23
github: https://github.com/perplexityai/modelcontextprotocol
source: https://github.com/perplexityai/modelcontextprotocol
install_path:
---

# Perplexity MCP

## 분류
**플러그인(MCP 서버)**입니다. Perplexity 공식 MCP 서버로, 에이전트에게 실시간 웹 검색·추론·리서치 능력을 붙입니다. MIT 라이선스.

## GitHub
- https://github.com/perplexityai/modelcontextprotocol

## 쉽게 말하면
Claude Code 같은 코딩 에이전트가 모르는 최신 정보를 Perplexity API로 검색해 인용이 달린 답변을 받아오는 도구입니다. 링크 목록이 아니라 정리된 답변을 주는 게 특징입니다.

## 왜 필요한가
- 라이브러리 최신 버전, 가격, 정책처럼 바뀌는 정보를 근거와 함께 확인할 때
- 기술 선택 검증처럼 출처가 필요한 리서치를 에이전트 안에서 끝낼 때

## 어떻게 동작하는가
- 원격 서버 `https://api.perplexity.ai/mcp`에 API 키로 연결하거나, 로컬에서 `npx -y @perplexity-ai/mcp-server`로 실행합니다.
- Perplexity API 키가 필요하고 사용량만큼 과금됩니다.

## 언제 쓰면 좋은가
- 최신 정보 확인과 인용이 필요한 리서치 단계
- Exa(검색 결과 원문)보다 정리된 답변이 필요할 때

## 언제 조심해야 하는가
- API 키와 과금이 필요합니다. 상시 켜두면 MCP 스키마가 컨텍스트를 차지하니 리서치 단계에만 켜는 편이 낫습니다.
- 정리된 답변은 원문 확인을 대체하지 않습니다. 중요한 수치는 출처를 열어 확인해야 합니다.

## 내 워크플로우에서의 위치
리서치·웹 후보입니다. Exa MCP, Firecrawl MCP와 겹치므로 셋을 다 켜기보다 용도별로 하나씩 고르는 것이 맞습니다.

## 장점
- 공식 서버, 원격 연결이면 설치가 없다.
- 인용 달린 정리 답변을 바로 받는다.

## 단점
- API 키·과금 필요.
- 답변 요약 과정에서 세부 조건이 빠질 수 있다.

## 한 줄 기억법
**Perplexity MCP = 인용 달린 실시간 검색·리서치를 에이전트에 붙이는 공식 MCP 후보**
