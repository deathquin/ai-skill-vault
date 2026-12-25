---
type: skill
name: mcp-builder
status: candidate
category: dev-workflow
tasks: [MCP 서버 개발, 도구 설계, 외부 API 연동, 평가 작성]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [skill-creator, cli-anything]
last_verified: 2026-12-25
github: https://github.com/anthropics/skills
source: https://github.com/anthropics/skills/tree/main/skills/mcp-builder
install_path:
---

# mcp-builder

## 분류
**스킬**입니다. Anthropic 공식 anthropics/skills 레포의 예제 스킬(example-skills 플러그인 포함)로, LLM이 외부 서비스와 잘 설계된 도구로 상호작용할 수 있는 MCP 서버를 만드는 가이드입니다.

## GitHub
- https://github.com/anthropics/skills (skills/mcp-builder)

## 쉽게 말하면
MCP 서버를 만들 때 도구 설계, 입력 검증, 에러 처리, 테스트, 평가까지 4단계로 안내하는 공식 레시피입니다. Python(FastMCP)과 TypeScript(MCP SDK) 둘 다 다룹니다.

## 왜 필요한가
- 사내 시스템이나 외부 API를 에이전트 도구로 노출하고 싶을 때
- 도구를 대충 만들면 에이전트가 잘못 쓰기 쉬운데, 그 설계 기준이 필요할 때

## 어떻게 동작하는가
- 설치: `npx skills add anthropics/skills --skill mcp-builder -a claude-code` 또는 `/plugin install example-skills@anthropic-agent-skills`
- 4단계: 조사·계획 → 구현 → 리뷰·테스트 → 평가 작성(LLM이 실제로 도구를 쓸 수 있는지 검증하는 평가 문항)
- 도구 이름·설명·입력 스키마 설계, 에러 메시지, 페이지네이션 같은 실무 기준 포함

## 언제 쓰면 좋은가
- 새 MCP 서버를 처음부터 만들 때
- 기존 MCP 도구의 설명·스키마 품질을 올릴 때

## 언제 조심해야 하는가
- MCP 서버를 만드는 스킬이지, 만들어진 서버의 보안·권한 설계까지 보장하지 않습니다. 인증, 읽기/쓰기 분리, 비밀 관리는 별도로 챙겨야 합니다.
- 예제 스킬이라 공식 제품 지원 범위는 아닙니다.

## 내 워크플로우에서의 위치
개발 워크플로우 후보 중 도구 제작 칸입니다. skill-creator가 스킬 제작, cli-anything이 GUI 앱의 CLI화가 담당이고, 이건 MCP 서버 제작 담당으로 겹치지 않습니다. Spec Kit 스펙에 MCP 연동이 들어갈 때 구현 단계 가이드로 씁니다.

## 장점
- Anthropic 공식 가이드라 MCP 설계 기준이 최신이다.
- 평가 작성 단계까지 있어 "에이전트가 실제로 쓸 수 있는가"를 검증한다.

## 단점
- 보안·운영 설계는 범위 밖이다.

## 한 줄 기억법
**mcp-builder = MCP 서버를 제대로 만드는 Anthropic 공식 가이드 스킬 후보**
