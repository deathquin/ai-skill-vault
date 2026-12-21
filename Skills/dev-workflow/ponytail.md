---
type: skill
name: Ponytail
status: candidate
category: dev-workflow
tasks: [코드 단순화, 최소 변경, 과잉 구현 방지, 리팩터링]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: low
cost: low
overlap_with: [Superpowers]
last_verified: 2026-12-21
github: https://github.com/DietrichGebert/ponytail
source: https://github.com/DietrichGebert/ponytail
install_path: 
---

# Ponytail

## 분류
**스킬**입니다. Claude Code나 Codex에서는 플러그인 형태로 설치할 수 있지만, 본체는 AI의 코딩 습관을 바꾸는 스킬 규칙입니다.

## GitHub
- https://github.com/DietrichGebert/ponytail

## 쉽게 말하면
Ponytail은 AI에게 **가장 작고 단순한 변경으로 문제를 해결하라**고 가르치는 스킬입니다.

게으른 시니어 개발자처럼 생각하게 만듭니다. 새 코드를 쓰기 전에 먼저 묻습니다.

1. 이 기능이 정말 필요한가?
2. 이미 코드베이스에 있는 것을 재사용할 수 있는가?
3. 표준 라이브러리나 프레임워크 기본 기능으로 되는가?
4. 이미 설치된 의존성으로 되는가?
5. 그래도 안 되면 그때 최소 코드만 쓴다.

## 왜 필요한가
AI는 종종 간단한 요청에도 새 파일, 새 추상화, 새 라이브러리를 만들어 과하게 구현합니다. Ponytail은 그런 과잉 구현을 줄여 코드량, 토큰, 유지보수 부담을 낮추는 데 목적이 있습니다.

## 언제 쓰면 좋은가
- 작은 기능 추가나 버그 수정
- 기존 코드 재사용이 중요한 프로젝트
- AI가 자꾸 구조를 크게 벌리는 경우
- 리뷰에서 불필요한 변경을 줄이고 싶을 때

## 언제 조심해야 하는가
- 장기 확장을 위해 의도적으로 구조를 잡아야 하는 경우
- 단순함만 추구하다가 요구사항을 축소해버릴 수 있는 경우
- 보안, 접근성, 에러 처리처럼 줄이면 안 되는 부분을 건드릴 때

## 내 워크플로우에서의 위치
Spec Kit이 설계를 정하고 Superpowers가 구현할 때, Ponytail은 구현 단계에서 과잉 구현을 막는 보조 규칙으로 쓸 수 있습니다. 다만 Superpowers의 TDD·리뷰 절차와 충돌하지 않게 강도를 조절해야 합니다.

## 장점
- 코드 변경량이 줄어든다.
- 리뷰가 쉬워진다.
- 불필요한 의존성 추가를 막는다.

## 단점
- 너무 강하게 적용하면 필요한 설계까지 미룰 수 있다.
- 모델에 따라 생각 시간이 늘어 비용이 오히려 오를 수 있다.

## 한 줄 기억법
**Ponytail = 새 코드를 쓰기 전에 재사용부터 찾게 만드는 최소 구현 스킬**
