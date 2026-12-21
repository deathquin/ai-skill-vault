---
type: plugin
name: commit-commands
status: candidate
category: dev-workflow
subcategory: official-plugin
tasks: [커밋, 푸시, PR 생성, 브랜치 정리]
platforms: [claude-code]
tested_on: []
risk: medium
cost: low
overlap_with: [pr-ready, github-mcp]
last_verified: 2026-12-21
github: https://github.com/anthropics/claude-plugins-official
source: https://github.com/anthropics/claude-plugins-official
install_path:
---

# commit-commands

## 분류
**플러그인**입니다. Anthropic 공식 플러그인 마켓플레이스(`anthropics/claude-plugins-official`)의 공식 플러그인으로, Claude Code에서 설치해 씁니다. Anthropic 문서에서 플러그인 설치 예시로 자주 등장하는 대표 플러그인입니다.

## GitHub
- https://github.com/anthropics/claude-plugins-official

## 쉽게 말하면
커밋 메시지 작성, 푸시, PR 생성 같은 Git 반복 작업을 명령 하나로 처리해주는 도구입니다.

변경 내용을 읽고 저장소의 기존 커밋 스타일에 맞는 메시지를 써주므로, "fix", "수정" 같은 의미 없는 커밋 메시지가 줄어듭니다.

## 왜 필요한가
- 커밋 메시지를 매번 고민하는 것은 작지만 반복되는 마찰입니다.
- 커밋 → 푸시 → PR 생성은 순서가 정해진 작업이라 자동화에 잘 맞습니다.
- 삭제된 원격 브랜치를 정리하는 것 같은 자잘한 유지보수도 명령으로 처리됩니다.

## 어떻게 동작하는가
- `/commit`: 변경 내용을 분석해 저장소 스타일에 맞는 커밋 메시지로 커밋합니다.
- `/commit-push-pr`: 커밋, 푸시, PR 생성을 한 번에 처리합니다.
- `/clean_gone`: 원격에서 삭제된 브랜치의 로컬 잔재를 정리합니다.

## 언제 쓰면 좋은가
- 작업 단위가 끝날 때마다 커밋을 남기는 습관을 만들 때
- 커밋 메시지 품질을 일정하게 유지하고 싶을 때
- PR 생성까지의 반복 절차를 줄이고 싶을 때

## 언제 조심해야 하는가
- **푸시와 PR 생성은 외부로 나가는 행동입니다.** 에이전트가 임의로 실행하지 않도록, 실행 전 사용자 승인 규칙을 정해두는 것이 좋습니다.
- 커밋에 비밀 파일(.env, 키 파일)이 섞이지 않았는지 확인하는 절차는 여전히 필요합니다. 자동 커밋이 이를 대신 보장하지 않습니다.
- 큰 변경을 한 커밋으로 뭉치는 습관이 생기지 않게, 작업 단위 분리는 사람이 챙겨야 합니다.
- Claude Code 전용입니다.

## 내 워크플로우에서의 위치
Superpowers 구현이 끝나고 verify-all 검증을 통과한 뒤, pr-ready로 PR 내용을 정리하는 흐름의 마지막 실행 단계입니다. pr-ready가 "무엇을 쓸지"를 정리한다면 commit-commands는 "실제로 커밋·푸시·PR을 만드는" 손입니다.

## 장점
- Anthropic 공식이라 안정적이고 설치가 쉽다.
- 커밋 메시지 품질과 스타일이 일정해진다.
- 반복 절차가 줄어 작업 흐름이 끊기지 않는다.

## 단점
- Claude Code 전용이다.
- 푸시·PR 같은 외부 행동은 승인 규칙 없이 맡기면 위험하다.
- 커밋 단위 설계 같은 판단은 대신해주지 않는다.

## 다른 도구와의 관계
- pr-ready: PR 내용 정리(판단)와 커밋·푸시 실행(행동)으로 역할이 나뉩니다.
- GitHub MCP: 저쪽은 이슈·PR·CI를 읽고 쓰는 넓은 연동이고, 이쪽은 로컬 Git 작업 명령에 집중합니다.

## 한 줄 기억법
**commit-commands = 커밋·푸시·PR 생성을 명령 하나로, 단 푸시는 승인 규칙과 함께**
