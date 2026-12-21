---
type: plugin
name: code-review
status: candidate
category: dev-workflow
subcategory: official-plugin
tasks: [PR 리뷰, 버그 탐지, 코드 품질 점검]
platforms: [claude-code]
tested_on: []
risk: low
cost: medium
overlap_with: [pr-ready, Superpowers]
last_verified: 2026-12-21
github: https://github.com/anthropics/claude-plugins-official
source: https://github.com/anthropics/claude-plugins-official
install_path:
---

# code-review

## 분류
**플러그인**입니다. Anthropic 공식 플러그인 마켓플레이스(`anthropics/claude-plugins-official`)에 포함된 공식 플러그인으로, Claude Code에서 설치해 씁니다.

## GitHub
- https://github.com/anthropics/claude-plugins-official

## 쉽게 말하면
풀 리퀘스트(PR)를 여러 명의 리뷰어 에이전트가 나눠서 검토하고, **확신도가 낮은 지적은 걸러낸 뒤** 진짜 문제만 보고하는 자동 코드 리뷰 도구입니다.

AI 리뷰의 흔한 문제는 그럴듯하지만 틀린 지적이 많아서 사람이 다 걸러내야 하는 것입니다. 이 플러그인은 각 지적에 확신도 점수를 매기고 기준 이하를 버려서, 리뷰 피로를 줄이는 데 초점이 있습니다.

## 왜 필요한가
- 혼자 개발하면 PR을 봐줄 사람이 없습니다. 자동 리뷰가 최소한의 2차 눈 역할을 합니다.
- 에이전트가 쓴 코드는 그 에이전트 스스로 리뷰하면 같은 맹점을 공유합니다. 별도 리뷰 에이전트가 낫습니다.
- 버그·규칙 위반을 머지 전에 잡으면 수정 비용이 가장 쌉니다.

## 어떻게 동작하는가
- `/code-review` 명령으로 PR 리뷰를 실행합니다.
- 여러 전문 에이전트가 병렬로 프로젝트 규칙 준수, 버그, 변경 이력 맥락, 코드 주석 등을 나눠 봅니다.
- 각 지적에 확신도 점수를 매기고, 기준을 넘은 것만 최종 보고에 남깁니다.

## 언제 쓰면 좋은가
- PR을 올린 뒤 머지 전 1차 리뷰로
- 에이전트가 작성한 큰 변경을 사람이 보기 전에 거를 때
- 팀 리뷰어의 시간을 아끼고 싶을 때

## 언제 조심해야 하는가
- 자동 리뷰가 통과했다고 코드가 옳다는 보장은 아닙니다. 설계 판단과 비즈니스 로직은 사람이 봐야 합니다.
- 에이전트 여러 개가 도는 구조라 토큰 비용이 듭니다. 작은 PR에는 과할 수 있습니다.
- Claude Code 전용입니다. 다른 에이전트에서는 같은 방식으로 쓸 수 없습니다.

## 내 워크플로우에서의 위치
pr-ready가 "PR을 올리기 전 정리"라면, code-review는 "올린 뒤 검토"입니다. Superpowers의 리뷰 단계와 역할이 겹치므로, 둘을 다 돌리기보다 PR 단위 리뷰는 이쪽, 작업 중 리뷰는 Superpowers로 나누는 식의 역할 분담이 필요합니다. 비슷한 공식 플러그인 pr-review-toolkit(테스트·타입 등 전문 리뷰 에이전트 모음)은 겹침 때문에 아직 Vault에 넣지 않았습니다. 둘 중 하나만 고르는 것이 좋습니다.

## 장점
- Anthropic 공식이라 설치와 유지보수가 안정적이다.
- 확신도 필터로 오탐 지적이 줄어 리뷰 피로가 낮다.
- 병렬 에이전트라 리뷰 속도가 빠르다.

## 단점
- Claude Code 전용이다.
- 토큰 비용이 들고, 작은 변경에는 과하다.
- 설계 수준의 판단은 대신해주지 못한다.

## 다른 도구와의 관계
- pr-ready: PR 전 정리 vs PR 후 리뷰로 단계가 다릅니다.
- Superpowers: 작업 중 리뷰·검증과 겹칩니다. 역할 분담을 정하고 쓰는 것이 좋습니다.
- security-audit·security-guidance: 저쪽은 보안 전문, 이쪽은 일반 코드 품질·버그 중심입니다.

## 한 줄 기억법
**code-review = 확신도 낮은 지적은 버리는 다중 에이전트 PR 리뷰**
