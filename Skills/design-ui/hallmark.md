---
type: skill
name: Hallmark
status: candidate
category: design-ui
tasks: [UI 디자인, 랜딩 페이지, 디자인 감사, AI 티 제거]
platforms: [claude-code, codex, cursor, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [21st.dev MCP, Astryx, hairline]
last_verified: 2026-12-21
github: https://github.com/Nutlope/hallmark
source: https://github.com/Nutlope/hallmark
install_path: 
---

# Hallmark

## 분류
**스킬**입니다. Claude Code에서는 플러그인 형태로도 설치할 수 있지만, 본체는 AI가 UI를 만들 때 따라야 할 디자인 규칙과 검사 절차를 담은 Agent Skill입니다.

## GitHub
- https://github.com/Nutlope/hallmark

## 쉽게 말하면
Hallmark는 AI가 만든 웹페이지가 **너무 AI 티 나지 않게** 도와주는 디자인 스킬입니다.

AI UI는 종종 비슷한 그라데이션, 뻔한 카드 배치, 과한 둥근 모서리, 의미 없는 장식으로 흘러갑니다. Hallmark는 테마, 레이아웃 규칙, 접근성 기준, 디자인 검사 도구를 이용해 더 의도적으로 설계된 화면을 만들게 합니다.

## 왜 필요한가
기능은 동작해도 디자인이 흔하면 제품 신뢰도가 떨어져 보입니다. Hallmark는 AI에게 디자인 감각을 말로만 요구하는 대신, 구체적인 규칙과 검사 기준을 제공합니다.

## 어떻게 동작하는가
1. 만들 페이지의 목적과 핵심 행동을 정한다.
2. 테마와 레이아웃 방향을 고른다.
3. 규칙에 따라 UI를 생성하거나 기존 UI를 감사한다.
4. `sloplint` 같은 검사로 AI 티 나는 패턴을 확인한다.

## 언제 쓰면 좋은가
- 랜딩 페이지나 마케팅 페이지 제작
- 기존 화면 디자인 감사
- AI가 만든 UI를 더 고급스럽게 다듬고 싶을 때
- 테마 기반 디자인 방향이 필요할 때

## 언제 조심해야 하는가
- 이미 회사 디자인 시스템이 강하게 정해져 있을 때
- 관리자 화면처럼 일관성과 정보 밀도가 더 중요할 때
- 설치 스크립트와 검사 스크립트를 확인하지 않고 실행할 때

## 장점
- AI UI의 뻔한 패턴을 줄인다.
- 테마와 검사 기준이 함께 있다.
- Claude Code, Codex, Cursor 등 여러 도구에서 쓸 수 있다.

## 단점
- 디자인 취향이 프로젝트와 맞지 않을 수 있다.
- 규칙이 많아 작은 수정에는 과할 수 있다.
- 스크립트 실행 전 내용을 확인하는 습관이 필요하다.

## 한 줄 기억법
**Hallmark = AI 티 나는 UI를 막는 디자인 스킬**
