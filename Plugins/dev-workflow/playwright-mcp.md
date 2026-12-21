---
type: plugin
name: Playwright MCP
status: candidate
category: dev-workflow
subcategory: browser-automation-mcp
tasks: [브라우저 테스트, E2E 검증, 화면 확인, UI 자동화]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [chrome-devtools-mcp, verify-all]
last_verified: 2026-12-21
github: https://github.com/microsoft/playwright-mcp
source: https://github.com/microsoft/playwright-mcp
install_path: 
---

# Playwright MCP

## 분류
**플러그인/MCP 서버**입니다. Microsoft 공식 도구로, 스타 약 4만 개 수준입니다.

## GitHub
- https://github.com/microsoft/playwright-mcp

## 쉽게 말하면
Playwright MCP는 AI 에이전트가 **실제 브라우저를 열고 클릭·입력·이동하면서 화면을 확인**하게 해주는 도구입니다.

스크린샷을 찍어 눈으로 보는 방식이 아니라, 접근성 트리(accessibility snapshot)라는 구조화된 화면 정보를 읽습니다. 그래서 버튼·입력칸 같은 요소를 정확히 집어 조작할 수 있고, 스크린샷보다 토큰도 적게 씁니다.

## 왜 필요한가
- "코드는 짰는데 실제로 화면에서 되는지"를 에이전트가 스스로 검증할 수 있습니다.
- 로그인 → 목록 → 상세 같은 사용자 흐름을 끝까지 눌러보며 확인할 수 있습니다.
- 사람이 매번 브라우저를 열어 확인하는 수고를 줄입니다.

## 어떻게 동작하는가
- 로컬에서 실행되며 Node.js 환경이 필요합니다.
- 에이전트가 페이지 이동, 클릭, 텍스트 입력, 스냅샷 확인 같은 도구를 호출합니다.
- 여러 브라우저 엔진(Chromium, Firefox, WebKit)을 지원합니다.

## 언제 쓰면 좋은가
- 프론트엔드 기능 구현 후 실제 동작 검증
- 폼 제출, 로그인 등 흐름이 있는 화면 테스트
- 버그 재현 절차를 에이전트가 직접 따라가며 확인할 때

## 언제 조심해야 하는가
- 실제 서비스 계정으로 조작하면 데이터가 바뀔 수 있습니다. 테스트 환경·테스트 계정을 쓰는 것이 원칙입니다.
- 스냅샷이 큰 페이지는 토큰을 많이 씁니다.
- 자동화 탐지가 있는 외부 사이트에서는 막힐 수 있고, 약관 문제도 생길 수 있습니다.

## 내 워크플로우에서의 위치
verify-all이 테스트·타입체크 같은 기계적 검증을 맡는다면, Playwright MCP는 "사람이 눌러보는 검증"을 맡습니다. Chrome DevTools MCP와는 역할이 다릅니다. Playwright는 조작·흐름 검증, DevTools는 콘솔·네트워크·성능 디버깅입니다.

## 장점
- Microsoft 공식이라 안정적이고 업데이트가 빠르다.
- 접근성 스냅샷 방식이라 요소 조작이 정확하다.
- 구현 후 검증까지 에이전트 안에서 닫힌 루프를 만들 수 있다.

## 단점
- 브라우저 실행 환경이 필요해 무겁다.
- 큰 페이지에서는 스냅샷 토큰 비용이 크다.
- 실제 데이터 변경 위험이 있어 환경 분리가 필요하다.

## 한 줄 기억법
**Playwright MCP = 에이전트가 실제 브라우저를 눌러보며 검증하게 하는 도구**
