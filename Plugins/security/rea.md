---
type: plugin
name: REA
status: candidate
category: security
subcategory: reverse-engineering
tasks: [리버스 엔지니어링, 바이너리 분석, 앱 동작 분석, 보안 감사]
platforms: [claude-code, codex, cursor, gemini-cli, generic]
tested_on: []
risk: high
cost: high
overlap_with: [security-audit, security-guidance]
last_verified: 2026-12-23
github: https://github.com/morluto/rea
source: https://github.com/morluto/rea
install_path:
---

# REA

## 분류
**플러그인(MCP+CLI+스킬)**입니다. REA는 Reverse Engineer Anything의 약자로, 소스 코드 없이 바이너리·Electron 앱·.NET·APK·웹사이트를 분석하는 MCP 서버와 CLI, 워크플로 스킬을 묶은 도구입니다. MIT 라이선스.

## GitHub
- https://github.com/morluto/rea

## 쉽게 말하면
다른 앱에서 본 기능이 어떻게 동작하는지 궁금할 때, 에이전트가 REA 도구로 앱 내부를 검사해 근거와 함께 설명하고, 필요하면 비슷한 구현까지 만들어줍니다.

## 왜 필요한가
- 레거시·외부 시스템의 동작을 소스 없이 파악해야 할 때
- 보안 감사에서 바이너리·앱 내부 구조를 확인할 때

## 어떻게 동작하는가
- 설치: `npx rea-agents setup`이 MCP 등록과 스킬 설치를 안내합니다. Node.js 22+가 필요합니다.
- 결론마다 근거(evidence)를 붙이는 조사 절차를 강제합니다.

## 언제 쓰면 좋은가
- 권한 있는 대상의 동작 분석, 상호운용성 조사, 보안 감사
- 문서 없는 시스템의 구조 파악

## 언제 조심해야 하는가
- **분석 권한이 있는 대상에만** 써야 합니다. 타사 소프트웨어 분석은 라이선스·법적 조건을 먼저 확인해야 합니다.
- 사용자 권한으로 실행되는 도구라 샌드박스가 아닙니다. 대상 파일 취급에 주의가 필요합니다.
- 상용 리버스 엔지니어링 도구(IDA Pro 등)는 별도 라이선스가 필요합니다.

## 내 워크플로우에서의 위치
보안 후보입니다. 일상 개발이 아니라 분석이 필요한 상황에서만 켜는 고위험 도구로 분류합니다.

## 장점
- 바이너리부터 웹까지 분석 대상이 넓다.
- 근거 기반 조사 절차가 강제된다.

## 단점
- 법적·라이선스 확인이 선행돼야 한다.
- 실행 권한이 커서 취급 주의가 필요하다.

## 한 줄 기억법
**REA = 소스 없이 앱·바이너리를 근거 기반으로 분석하는 리버스 엔지니어링 MCP 후보 (권한 있는 대상만)**
