---
type: skill
name: ui-ux-pro-max-skill
status: candidate
category: design-ui
tasks: [UI 디자인, UX 설계, 색상 팔레트, 폰트 조합, 랜딩 페이지, 디자인 시스템]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Hallmark, Impeccable, taste-skill, Astryx]
last_verified: 2026-12-21
github: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
install_path: 
---

# ui-ux-pro-max-skill

## 분류
**스킬**입니다. Claude Code에서는 플러그인 방식으로 설치할 수 있지만, 본체는 디자인 데이터와 검색 스크립트를 함께 제공하는 Agent Skill입니다.

## GitHub
- https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

## 쉽게 말하면
ui-ux-pro-max-skill은 AI에게 **디자인 참고 자료집을 검색해서 보게 하는 스킬**입니다.

색상, 폰트, 레이아웃, 제품 유형별 UI 패턴, UX 규칙을 데이터로 들고 있고, AI가 화면을 만들기 전에 관련 규칙을 찾아보게 합니다.

## 왜 필요한가
AI는 디자인 결정을 감으로 반복하는 경우가 많습니다. 이 스킬은 제품 종류에 맞는 색상 팔레트, 폰트 조합, 페이지 패턴을 먼저 조회하게 해서 선택 근거를 만들게 합니다.

## 어떻게 동작하는가
1. 만들려는 제품과 화면 목적을 파악한다.
2. 로컬 디자인 데이터에서 스타일, 팔레트, 폰트, UX 규칙을 검색한다.
3. 검색 결과를 바탕으로 디자인 방향을 정한다.
4. 접근성, 반응형, 상호작용 규칙을 확인하며 구현한다.

## 언제 쓰면 좋은가
- 랜딩 페이지나 대시보드 디자인을 시작할 때
- 색상과 폰트 조합을 빠르게 정해야 할 때
- 제품 유형별 UI 패턴 참고가 필요할 때
- 디자이너 없이 AI로 화면을 만들 때

## 언제 조심해야 하는가
- 이미 브랜드 디자인 시스템이 강하게 정해진 경우
- 스킬 파일이 커서 토큰 사용량이 늘어나는 경우
- 검색 결과가 비슷한 제품을 비슷한 디자인으로 몰아갈 수 있는 경우

## 다른 디자인 스킬과의 차이
Hallmark와 taste-skill은 AI 티 제거와 취향 방향에 강하고, Impeccable은 기존 화면 감사와 다듬기에 강합니다. ui-ux-pro-max-skill은 디자인 데이터 검색과 초기 방향 설정에 강합니다.

## 장점
- 디자인 선택 근거를 데이터에서 찾을 수 있다.
- 제품 유형별 팔레트와 패턴이 많다.
- 여러 코딩 에이전트에서 사용할 수 있다.

## 단점
- 스킬 크기가 커서 컨텍스트를 많이 쓸 수 있다.
- Python 검색 스크립트 실행 환경이 필요하다.
- 데이터가 많다고 좋은 디자인이 보장되지는 않는다.

## 한 줄 기억법
**ui-ux-pro-max-skill = 디자인 자료집을 검색해 화면 방향을 잡는 스킬**
