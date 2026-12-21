---
type: plugin
name: Superpowers
status: adopted
category: dev-workflow
subcategory: implementation
tasks: [구현, TDD, 디버깅, 코드리뷰, 검증]
platforms: [claude-code, codex, gemini-cli, cursor, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Spec Kit]
last_verified: 2026-12-21
github: https://github.com/obra/superpowers
source: https://github.com/obra/superpowers
install_path: 
---

# Superpowers

## GitHub
- https://github.com/obra/superpowers

## 쉽게 말하면
Superpowers는 AI 개발자에게 **일하는 습관과 절차를 가르치는 스킬 묶음**입니다.

그냥 두면 AI는 코드를 빨리 쓰지만, 테스트를 빼먹거나, 원인을 확인하지 않고 고치거나, 다 됐다고 말만 하고 검증을 안 할 수 있습니다. Superpowers는 그런 행동을 줄이기 위해 단계별 규칙을 제공합니다.

## 왜 필요한가
AI 개발에서 자주 생기는 문제는 실력 부족보다 절차 부족인 경우가 많습니다.

예를 들면:
- 실패를 재현하지 않고 바로 수정한다.
- 테스트 없이 완료했다고 말한다.
- 큰 작업을 한 번에 처리하다가 중간에 방향을 잃는다.
- 자기 코드를 자기가 검토해서 문제를 놓친다.

Superpowers는 TDD, 체계적 디버깅, 코드 리뷰, 완료 전 검증 같은 절차를 강제해서 이런 문제를 줄입니다.

## 대표 기능
- **test-driven-development**: 실패하는 테스트를 먼저 만들고 구현한다.
- **systematic-debugging**: 추측으로 고치지 않고 원인을 단계별로 찾는다.
- **subagent-driven-development**: 작업을 나눠 여러 에이전트에게 맡긴다.
- **requesting-code-review**: 구현과 검토를 분리한다.
- **verification-before-completion**: 완료라고 말하기 전에 실제 명령으로 확인한다.

## 내 워크플로우에서의 위치
내 구조에서는 Superpowers가 **개발 담당**입니다.

- 설계는 Spec Kit이 한다.
- Superpowers는 승인된 스펙을 구현·테스트·리뷰·검증한다.
- Superpowers의 brainstorming과 writing-plans는 Spec Kit과 겹치므로 끄거나 제한한다.
- API 계약, 데이터 모델, 모듈 경계, 권한 정책을 바꾸려면 BLOCKED로 멈춘다.

## 언제 쓰면 좋은가
- 실제 코드 구현을 맡길 때
- 버그 원인을 제대로 찾고 싶을 때
- 멀티에이전트로 병렬 개발할 때
- 완료 기준을 테스트와 명령 결과로 확인하고 싶을 때

## 언제 과한가
- 아주 작은 수정인데도 전체 절차를 다 돌릴 때
- 탐색 단계라 방향이 계속 바뀌는 때

## 장점
- AI가 대충 끝내는 일을 줄인다.
- 테스트와 검증 증거가 남는다.
- 병렬 개발과 리뷰 분리에 강하다.

## 단점
- 절차가 많아 시간과 토큰을 더 쓴다.
- Spec Kit과 겹치는 기능을 켜두면 설계가 두 번 일어난다.
- 작은 작업에는 과하게 느껴질 수 있다.

## 한 줄 기억법
**Superpowers = AI 개발자에게 붙이는 작업 습관과 검수 절차**
