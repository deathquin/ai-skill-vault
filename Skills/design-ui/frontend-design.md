---
type: skill
name: frontend-design
status: candidate
category: design-ui
tasks: [UI 디자인, 디자인 방향 설정, AI 티 제거, 랜딩 페이지]
platforms: [claude-code, codex, cursor, gemini-cli, generic]
tested_on: []
risk: low
cost: low
overlap_with: [Hallmark, Impeccable, taste-skill, gstack]
last_verified: 2026-12-22
github: https://github.com/anthropics/skills
source: https://github.com/anthropics/skills
install_path:
---

# frontend-design

## 분류
**스킬**입니다. Anthropic 공식 스킬로, Claude Code 공식 플러그인 마켓플레이스(`claude-plugins-official`)와 `anthropics/skills` 저장소에 같은 SKILL.md 파일로 들어 있습니다. 본체는 약 9KB짜리 지시문 파일 하나이고 스크립트·훅·MCP가 없어서, 디자인 스킬 중 가장 가벼운 축입니다. Apache-2.0 라이선스.

## GitHub
- https://github.com/anthropics/skills (skills/frontend-design)

## 쉽게 말하면
frontend-design은 코딩 에이전트에게 **디자인 리드처럼 생각하고 화면을 만들게** 하는 스킬입니다.

코드부터 짜지 않고 먼저 짧은 디자인 계획을 세웁니다. 이름 붙인 색상 4~6개, 서체와 그 역할, ASCII 와이어프레임 수준의 레이아웃 개념, 지킬 원칙 몇 가지를 정한 뒤 그 계획을 brief와 대조하고 나서 구현합니다. AI 디자인이 빠지기 쉬운 뻔한 패턴(보라색 그라데이션, 템플릿 같은 카드 배치 등) 목록을 명시해 피하게 합니다.

## 왜 필요한가
- Spec Kit의 "설계"는 요구사항·아키텍처 설계이지 시각 디자인이 아닙니다. 디자인 방향을 정하는 칸이 비어 있는데, 이 스킬이 그 칸을 가볍게 채웁니다.
- gstack 같은 역할 번들을 통째로 들이지 않고 디자인 스킬 하나만 끼울 수 있습니다.
- 프레임워크를 가리지 않아 React·Vue·일반 HTML 모두에 쓸 수 있습니다.

## 어떻게 동작하는가
- 설치: Claude Code에서 `/plugin install frontend-design@claude-plugins-official`. 또는 `npx skills add https://github.com/anthropics/skills --skill frontend-design`으로 프로젝트 `.claude/skills/`에 넣을 수 있습니다.
- UI 작업 요청이 오면 자동으로 로드되고, 이름으로 직접 호출할 수도 있습니다.
- 실행 코드가 없는 순수 지시문이라, 동작은 에이전트가 계획을 세우는 방식을 바꾸는 것으로 이뤄집니다.

## 언제 쓰면 좋은가
- 새 제품·랜딩 페이지처럼 디자인 정체성을 처음 정해야 할 때
- Spec Kit 스펙에 디자인 요구사항을 적고, 디자인 패스에서 방향안(DESIGN.md·목업)을 만들 때
- Superpowers UI 태스크에서만 로드해 구현 품질을 올리고 싶을 때

## 언제 조심해야 하는가
- **프로젝트마다 새 정체성을 발명하는 방향 스킬**입니다. 이미 디자인 시스템이 있는 기업용 대시보드에 새 페이지를 붙이는 상황에서는 과할 수 있습니다. 그런 경우엔 impeccable·hallmark 같은 감사·다듬기형 스킬이 맞습니다.
- 디자인 결정이 문서로 남지 않으면 다음 화면에서 또 흔들립니다. 확정된 방향은 `DESIGN.md`로 적어 Spec Kit 스펙·plan reference에 걸어두는 편이 좋습니다.
- 계획 단계를 거치므로 단순 UI 수정에서는 턴과 비용이 늘어납니다.

## 내 워크플로우에서의 위치
Spec Kit이 스펙·설계, Superpowers가 구현·리뷰를 맡는 구조에서 **디자인 칸만 채우는 후보**입니다. 권장 흐름은 specify에 디자인 요구사항 기록 → 이 스킬로 디자인 패스(DESIGN.md·목업 방향 확정) → 확정본을 스펙에 동결 → Superpowers UI 태스크에서 로드 → Playwright 스크린샷으로 DESIGN.md 대조 감사입니다. gstack 디자인 스킬(목업 변형 생성·비교 보드)보다는 가볍고, 대신 변형 비교 UI는 없습니다.

## 장점
- Anthropic 공식, 파일 하나로 가볍고 설치가 쉽다.
- 프레임워크 무관, Apache-2.0 무료.
- 계획 먼저 세우는 방식이라 디자인 결정 근거가 남는다.

## 단점
- 기존 디자인 시스템이 있는 화면에는 방향 발명이 과할 수 있다.
- 목업 변형 비교·시각 감사 자동화는 없다 (감사는 별도 루프 필요).
- 단순 수정에서도 계획 단계 비용이 붙는다.

## 한 줄 기억법
**frontend-design = Anthropic 공식 디자인 방향 스킬, gstack 없이 디자인 칸만 가볍게 채우는 후보**
