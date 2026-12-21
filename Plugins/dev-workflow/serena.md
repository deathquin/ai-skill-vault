---
type: plugin
name: Serena
status: candidate
category: dev-workflow
subcategory: semantic-code-tools
tasks: [코드 탐색, 심볼 검색, 참조 찾기, 리팩터링, 큰 코드베이스]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [context-mode]
last_verified: 2026-12-21
github: https://github.com/oraios/serena
source: https://github.com/oraios/serena
install_path: 
---

# Serena

## 분류
**플러그인/MCP 서버**입니다. Oraios AI가 만든 도구로, 스타 약 3.1만 개 수준입니다. 라이선스는 GPL-3.0-or-later(일부 MIT)라 회사에서 쓸 때는 라이선스 확인이 필요합니다.

## GitHub
- https://github.com/oraios/serena

## 쉽게 말하면
Serena는 AI 에이전트에게 **IDE의 코드 이해 능력**을 주는 도구입니다.

보통 에이전트는 텍스트 검색(grep)으로 코드를 찾는데, 같은 이름이 여러 곳에 있으면 엉뚱한 곳을 고치기 쉽습니다. Serena는 언어 서버(LSP)를 이용해 함수·클래스 같은 심볼 단위로 정의와 참조를 정확히 찾고, 그 단위로 편집합니다.

## 왜 필요한가
- 큰 코드베이스에서는 파일 전체를 읽는 것만으로 토큰이 많이 듭니다. 필요한 심볼만 가져오면 비용이 줄어듭니다.
- 이름 변경, 참조 추적 같은 리팩터링은 텍스트 치환으로는 위험합니다.
- "이 함수를 누가 호출하는가" 같은 질문에 정확히 답할 수 있습니다.

## 어떻게 동작하는가
- 로컬에서 실행되며 언어 서버를 통해 40개 이상의 언어를 지원합니다.
- 심볼 찾기, 참조 찾기, 심볼 단위 교체 같은 도구를 MCP로 제공합니다.
- JetBrains IDE 연동 백엔드는 유료 플러그인입니다. 기본 언어 서버 방식은 무료입니다.

## 언제 쓰면 좋은가
- 파일이 많고 구조가 큰 프로젝트에서 작업할 때
- 이름 변경·이동 같은 리팩터링이 잦을 때
- 에이전트가 코드 탐색에 토큰을 많이 쓰는 경우

## 언제 조심해야 하는가
- GPL 라이선스라 회사 정책에 따라 사용이 제한될 수 있습니다.
- 언어 서버 설정이 프로젝트마다 필요할 수 있어 초기 설정 비용이 있습니다.
- 작은 프로젝트에서는 grep만으로 충분해 오히려 과합니다.

## 내 워크플로우에서의 위치
task-packet-compiler가 작업 범위를 나누고 Superpowers가 구현할 때, Serena는 구현 에이전트가 코드를 정확히 찾고 고치는 손 역할을 합니다. 토큰 절감 효과도 있어 context-cost 성격이 일부 있지만, 주 용도는 개발 워크플로우라 이 카테고리에 둡니다.

## 장점
- 심볼 단위라 탐색·편집 정확도가 높다.
- 필요한 부분만 읽어 토큰을 아낀다.
- 지원 언어가 넓다.

## 단점
- GPL 라이선스 확인이 필요하다.
- 언어 서버 설정과 인덱싱 초기 비용이 있다.
- 작은 프로젝트에서는 이득이 작다.

## 한 줄 기억법
**Serena = 에이전트에게 IDE처럼 심볼 단위로 코드를 읽고 고치는 능력을 주는 도구**
