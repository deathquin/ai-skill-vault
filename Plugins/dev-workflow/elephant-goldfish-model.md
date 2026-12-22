---
type: plugin
name: elephant-goldfish-model
status: candidate
category: dev-workflow
subcategory: design-review
tasks: [설계 문서 작성, 설계 리뷰, 가정 검증, 스펙 검토]
platforms: [claude-code, codex, chatgpt, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [Spec-Kit, grill-me]
last_verified: 2026-12-22
github: https://github.com/google/elephant-goldfish-model
source: https://github.com/google/elephant-goldfish-model
install_path:
---

# elephant-goldfish-model (EGM)

## 분류
**플러그인**입니다. Google이 오픈소스로 공개한 에이전트 플러그인으로, 스킬 7개와 리뷰어 프롬프트·문서 표준을 함께 설치해야 동작합니다. Apache-2.0 라이선스이며, README에 "공식 지원 Google 제품은 아니다"라고 명시돼 있습니다. 2026-11-14 기준 스타 약 1.86만 개로 보고됐습니다.

## GitHub
- https://github.com/google/elephant-goldfish-model

## 쉽게 말하면
"코끼리와 설계하고, 금붕어에게 리뷰받는다"는 모델입니다.

- **Elephant(코끼리)** — 프로젝트 맥락, 요구사항, 지난 결정을 전부 기억한 세션이 사용자와 논의하며 설계 문서(스펙)를 씁니다. 코드는 쓰지 않습니다.
- **Goldfish(금붕어)** — 앞선 대화를 전혀 모르는 새 서브에이전트 리뷰어들이, 완성된 문서와 그 문서가 인용한 원본 자료만 읽고 리뷰합니다. 맥락을 모르니 "당연하다고 넘긴 가정"과 빈틈이 드러납니다.
- **사용자** — 트레이드오프를 결정하고 설계를 승인합니다.

핵심은 설계한 쪽과 리뷰하는 쪽의 컨텍스트를 분리하는 것입니다. 같은 세션이 자기 설계를 리뷰하면 자기가 세운 가정을 그대로 통과시키기 쉽습니다.

## 왜 필요한가
- AI가 코드를 빨리 쓸수록 잘못된 방향으로도 빨리 갑니다. 구현 전에 설계 문서 단계에서 가정을 검증하면 재작업이 줄어듭니다.
- 설계 논의에 참여하지 않은 리뷰어는 문서만으로 이해가 안 되는 부분, 즉 구현자가 임의로 해석하게 될 부분을 정확히 짚어냅니다.
- 리뷰 결과가 문서에 대한 지적 목록으로 남아, 승인 전 결정 사항이 명시적으로 정리됩니다.

## 어떻게 동작하는가
- 스킬 7개: brainstorm(가정 검증 후 컨셉 브리프), draft(설계 문서 작성), review(금붕어 리뷰 5단계), resolve(지적 사항 정리·결정), bootstrap(기존 코드베이스 문서화), review-loop(리뷰어 그룹 구성), drift-report(문서와 코드의 어긋남 비교).
- 설치(Claude Code): `claude plugin marketplace add google/elephant-goldfish-model` 후 `claude plugin install egm@egm`. Codex CLI, Antigravity CLI, ChatGPT/Codex 데스크톱도 지원합니다.
- 금붕어 리뷰는 새 서브에이전트 컨텍스트를 만들 수 있는 세션이 필요합니다. 만들 수 없으면 리뷰를 흉내 내지 않고 중단합니다.
- 리뷰는 코드 리뷰나 테스트를 대체하지 않는다고 README가 명시합니다.

## 언제 쓰면 좋은가
- 큰 설계 문서나 스펙을 구현 전에 한 번 더 검증하고 싶을 때
- 설계 논의가 길어져 가정과 결정이 섞였을 때, 문서만으로 읽히는 지 확인하고 싶을 때
- Spec Kit 스펙을 확정하기 전, 독립 리뷰 단계로 끼워 넣을 때

## 언제 조심해야 하는가
- **Spec Kit의 스펙·설계 단계와 겹칩니다.** EGM이 설계 문서를 새로 쓰게 두면 스펙의 진실 원본이 둘로 갈라집니다. 쓴다면 "설계는 Spec Kit, 독립 리뷰만 EGM 금붕어"처럼 역할을 나눠야 합니다.
- 리뷰어 서브에이전트를 여러 개 돌리므로 토큰 비용이 큽니다. 모든 문서가 아니라 중요한 설계에만 쓰는 것이 맞습니다.
- 금붕어는 맥락이 없어서, 의도적으로 정한 결정까지 지적할 수 있습니다. 지적을 전부 수용하는 게 아니라 사용자가 골라 결정해야 합니다.

## 내 워크플로우에서의 위치
Spec Kit이 스펙·설계를 소유하고 Superpowers가 구현·리뷰를 맡는 구조에서, EGM은 **스펙 확정 직전의 독립 리뷰**로 끼울 수 있는 후보입니다. 특히 큰 설계서를 분할한 뒤 각 스펙이 문서만으로 자족적인지 검증하는 용도가 잘 맞습니다. 설계 작성 자체를 EGM에 맡기는 것은 Spec Kit와 중복이라 피합니다.

## 장점
- 설계자와 리뷰어의 컨텍스트 분리가 절차로 강제된다.
- 문서만으로 이해 안 되는 가정·빈틈을 구현 전에 드러낸다.
- Apache-2.0, 여러 에이전트 플랫폼 지원.

## 단점
- Spec Kit 설계 단계와 겹쳐 역할 분리가 필요하다.
- 서브에이전트 리뷰 비용(토큰)이 크다.
- 공식 지원 제품이 아니며, 리뷰가 테스트·코드 리뷰를 대체하지 않는다.

## 한 줄 기억법
**EGM = 코끼리가 설계하고 금붕어가 맥락 없이 리뷰하는 플러그인, 스펙 확정 전 독립 리뷰 후보**
