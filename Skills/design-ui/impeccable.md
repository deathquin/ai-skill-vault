---
type: skill
name: Impeccable
status: candidate
category: design-ui
tasks: [UI 디자인, 프론트엔드 품질, 디자인 감사, AI 슬롭 제거, 화면 다듬기]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Hallmark, Astryx, 21st.dev MCP]
last_verified: 2026-12-21
github: https://github.com/pbakaus/impeccable
source: https://github.com/pbakaus/impeccable
install_path: 
---

# Impeccable

## 분류
**스킬**입니다. 일부 환경에서는 플러그인이나 확장으로 설치할 수 있지만, 본체는 AI 코딩 에이전트에게 디자인 언어와 검사 규칙을 제공하는 스킬입니다.

## GitHub
- https://github.com/pbakaus/impeccable

## 쉽게 말하면
Impeccable은 AI가 만든 화면이 **뻔한 AI 디자인처럼 보이지 않게** 도와주는 디자인 스킬입니다.

AI UI에서 자주 보이는 보라색 그라데이션, 카드 안에 카드, 회색 글자, 과한 장식 같은 패턴을 피하게 하고, `polish`, `audit`, `critique`, `bolder`, `quieter` 같은 명령으로 화면을 다듬게 합니다.

## 왜 필요한가
AI는 기능 구현은 잘해도 디자인 선택이 비슷하게 반복되는 경우가 많습니다. Impeccable은 제품 목적과 사용자 맥락을 먼저 기록하고, 그 기준에 맞춰 화면을 평가하고 개선하게 합니다.

## 어떻게 동작하는가
1. 프로젝트에서 초기화해 제품 목적, 사용자, 제약, 목소리를 기록한다.
2. `/impeccable audit`나 `critique`로 기존 화면 문제를 찾는다.
3. `polish`, `distill`, `bolder`, `quieter` 같은 명령으로 방향을 조정한다.
4. 디자인 검사 도구가 규칙 위반을 자동으로 확인한다.

## 언제 쓰면 좋은가
- 이미 있는 화면을 더 완성도 있게 다듬을 때
- AI가 만든 UI의 뻔한 패턴을 줄이고 싶을 때
- 프론트엔드 품질 검사를 CI나 편집 과정에 넣고 싶을 때
- 디자인 피드백을 명령어로 주고 싶을 때

## 언제 조심해야 하는가
- 백엔드나 비시각 작업
- 이미 강한 디자인 시스템이 있어 규칙이 충돌할 때
- 훅이나 설치 스크립트를 확인하지 않고 실행할 때

## Hallmark와의 차이
Hallmark는 새 페이지 제작과 테마 선택에 강하고, Impeccable은 기존 화면 감사·다듬기와 자동 검사 규칙에 더 초점이 있습니다. 둘 다 AI 티 제거가 목적이라 겹침이 큽니다.

## 장점
- 디자인 명령어 체계가 분명하다.
- 자동 검사 규칙으로 반복 확인이 가능하다.
- 여러 코딩 에이전트에서 사용할 수 있다.

## 단점
- 설치 방식과 훅 동작을 확인해야 한다.
- 규칙이 많아 작은 화면 수정에는 과할 수 있다.
- Hallmark와 함께 쓰면 디자인 지시가 중복될 수 있다.

## 한 줄 기억법
**Impeccable = AI 화면의 뻔한 패턴을 검사하고 다듬는 디자인 스킬**
