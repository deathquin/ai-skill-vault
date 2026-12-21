---
type: plugin
name: Chrome DevTools MCP
status: candidate
category: dev-workflow
subcategory: browser-debugging-mcp
tasks: [브라우저 디버깅, 콘솔 확인, 네트워크 분석, 성능 측정]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [playwright-mcp]
last_verified: 2026-12-21
github: https://github.com/ChromeDevTools/chrome-devtools-mcp
source: https://github.com/ChromeDevTools/chrome-devtools-mcp
install_path: 
---

# Chrome DevTools MCP

## 분류
**플러그인/MCP 서버**입니다. Google(Chrome DevTools 팀) 공식 도구로, 스타 약 5.5만~6만 개 수준입니다.

## GitHub
- https://github.com/ChromeDevTools/chrome-devtools-mcp

## 쉽게 말하면
Chrome DevTools MCP는 AI 에이전트에게 **개발자 도구(F12)의 눈**을 달아주는 도구입니다.

에이전트가 실제 Chrome을 띄워 콘솔 에러, 네트워크 요청, 성능 트레이스를 직접 읽습니다. "화면이 안 떠요" 같은 문제를 사람이 콘솔을 복사해 알려주는 대신, 에이전트가 원인을 스스로 찾을 수 있습니다.

## 왜 필요한가
- 프론트엔드 버그는 코드만 봐서는 원인이 안 보이는 경우가 많습니다. 콘솔 에러와 네트워크 응답이 결정적 단서입니다.
- 성능 문제(느린 로딩, 큰 번들)는 트레이스를 봐야 원인을 특정할 수 있습니다.
- 소스맵이 있으면 압축된 코드의 에러를 원본 위치로 연결해 볼 수 있습니다.

## 어떻게 동작하는가
- 로컬에서 Chrome을 실행하고 DevTools 프로토콜로 연결합니다. Node.js와 Chrome이 필요합니다.
- 콘솔 메시지, 네트워크 요청 목록, 성능 트레이스, 스크린샷, 요소 검사 등의 도구를 제공합니다.
- 이미 떠 있는 Chrome에 붙는 방식도 가능합니다.

## 언제 쓰면 좋은가
- 콘솔 에러·네트워크 실패의 원인 추적
- 페이지 로딩 성능 측정과 병목 확인
- 구현한 화면이 실제로 어떻게 동작하는지 디버깅할 때

## 언제 조심해야 하는가
- 로그인된 실제 브라우저에 붙으면 쿠키·세션 정보가 에이전트 컨텍스트에 들어갈 수 있습니다. 전용 프로필 사용을 권장합니다.
- 네트워크 로그에는 토큰 같은 민감 정보가 섞일 수 있습니다.
- Chrome 전용이라 Firefox·Safari 문제는 확인할 수 없습니다.

## 내 워크플로우에서의 위치
Playwright MCP가 "사용자 흐름을 눌러보는 검증"이라면, Chrome DevTools MCP는 "왜 안 되는지 파헤치는 디버깅"입니다. 프론트엔드 비중이 크면 둘 다, 아니면 디버깅이 잦은 쪽 하나만 골라도 됩니다. Superpowers의 systematic-debugging 단계에서 증거 수집 도구로 쓸 수 있습니다.

## 장점
- Google 공식이라 DevTools 기능과 정확히 맞물린다.
- 콘솔·네트워크·성능을 한 번에 본다.
- 사람이 로그를 복사해 주는 왕복이 사라진다.

## 단점
- Chrome 전용이다.
- 민감 정보가 컨텍스트에 들어갈 수 있어 프로필 분리가 필요하다.
- 트레이스 같은 큰 출력은 토큰 비용이 크다.

## 한 줄 기억법
**Chrome DevTools MCP = 에이전트에게 F12 개발자 도구의 눈을 달아주는 도구**
