---
type: skill
name: skill-creator
status: candidate
category: dev-workflow
tasks: [스킬 제작, 스킬 평가, 프롬프트 다듬기, 커스텀 스킬 개선]
platforms: [claude, claude-code]
tested_on: []
risk: low
cost: medium
overlap_with: []
last_verified: 2026-12-21
github: https://github.com/anthropics/skills
source: https://github.com/anthropics/skills
install_path: 
---

# skill-creator

## 분류
**스킬**입니다. Anthropic 공식 스킬 모음(`anthropics/skills`, 스타 약 19만 개 수준)에 들어 있으며, 공식 플러그인 마켓플레이스(`claude-plugins-official`)로도 설치할 수 있습니다.

## GitHub
- https://github.com/anthropics/skills (skill-creator 폴더)
- https://github.com/anthropics/claude-plugins-official

## 쉽게 말하면
skill-creator는 **스킬을 만드는 스킬**입니다.

"이런 작업을 자동화하는 스킬을 만들고 싶다"고 하면, 인터뷰로 요구사항을 캐묻고, `SKILL.md` 초안을 쓰고, 테스트 프롬프트로 실제로 돌려보고, 스킬이 제때 발동하도록 설명(description)을 다듬어줍니다.

## 왜 필요한가
- 스킬은 설명 문구가 정확해야 에이전트가 필요한 순간에 골라 씁니다. 이 문구를 감으로 쓰면 발동이 안 되거나 엉뚱하게 발동합니다.
- 만든 스킬이 실제로 효과가 있는지 테스트 없이 알 수 없습니다.
- lane-router, task-packet-compiler 같은 커스텀 스킬을 계속 다듬어야 하는 상황에서 개선 절차를 표준화할 수 있습니다.

## 어떻게 동작하는가
1. 만들려는 스킬의 목적과 사용 상황을 인터뷰한다.
2. `SKILL.md` 초안을 작성한다.
3. 테스트 프롬프트를 실행해 결과를 평가한다.
4. 설명과 본문을 수정하며 반복한다.

## 언제 쓰면 좋은가
- 새 커스텀 스킬을 만들 때
- 기존 스킬이 잘 발동하지 않거나 결과가 들쭉날쭉할 때
- 팀 공용 스킬의 품질을 일정 수준으로 맞추고 싶을 때

## 언제 조심해야 하는가
- Claude 계열 환경 중심이라 다른 에이전트에서는 그대로 안 될 수 있습니다.
- 테스트 반복에 토큰과 시간이 듭니다. 작은 스킬에는 과할 수 있습니다.
- 스킬을 많이 만들수록 유지보수 대상이 늘어납니다. 만들기 전에 정말 반복 작업인지 확인하세요.

## 내 워크플로우에서의 위치
Spec Kit + Superpowers 구조에서 부족한 부분을 메우는 커스텀 스킬 4종(lane-router 등)을 만들고 평가하는 도구입니다. 워크플로우 자체를 바꾸는 게 아니라, 그 워크플로우를 보조하는 스킬의 품질을 관리합니다.

## 장점
- Anthropic 공식이라 스킬 규격과 정확히 맞는다.
- 인터뷰 → 초안 → 테스트 → 개선의 절차가 갖춰져 있다.
- 설명 문구 최적화로 스킬 발동 정확도를 높인다.

## 단점
- Claude 환경에 묶여 있다.
- 평가 반복 비용이 든다.
- 스킬 남발을 부추길 수 있다.

## 한 줄 기억법
**skill-creator = 스킬을 인터뷰·초안·테스트로 제대로 만들게 돕는 공식 메타 스킬**
