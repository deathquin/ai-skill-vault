---
type: plugin
name: security-guidance
status: candidate
category: security
subcategory: security-guidance-plugin
tasks: [보안 경고, 코딩 중 점검, 취약 패턴 방지, 보안 가이드]
platforms: [claude-code]
tested_on: []
risk: low
cost: low
overlap_with: [security-audit]
last_verified: 2026-12-21
github: https://github.com/anthropics/claude-plugins-official
source: https://github.com/anthropics/claude-plugins-official
install_path: 
---

# security-guidance

## 분류
**플러그인**입니다. Anthropic 공식 플러그인 마켓플레이스(`anthropics/claude-plugins-official`)에 들어 있는 공식 플러그인입니다.

## GitHub
- https://github.com/anthropics/claude-plugins-official

## 쉽게 말하면
security-guidance는 코딩하는 **도중에** 보안상 위험한 패턴이 나오면 바로 경고해주는 플러그인입니다.

다 짠 뒤에 감사하는 방식이 아니라, 에이전트가 코드를 쓰는 순간에 "이 방식은 위험하다"고 알려줘서 처음부터 안전한 방향으로 고치게 합니다.

## 왜 필요한가
- 보안 문제는 다 만든 뒤 고치는 것보다 쓰는 순간 막는 것이 훨씬 쌉니다.
- 에이전트는 동작하는 코드를 우선시하다가 입력 검증, 비밀값 하드코딩 같은 기본을 놓칠 수 있습니다.
- 공식 플러그인이라 설치와 유지가 단순합니다.

## 어떻게 동작하는가
- Claude Code 플러그인으로 설치하면, 코드 작성·수정 과정에서 보안 관련 패턴을 점검합니다.
- 위험 패턴이 감지되면 경고와 함께 안전한 대안을 안내합니다.

## 언제 쓰면 좋은가
- 인증, 결제, 개인정보를 다루는 코드를 짤 때
- 에이전트에게 구현을 맡기는 일상 개발 전반
- 보안 감사를 하기 전 1차 방어선으로

## 언제 조심해야 하는가
- 경고가 없다고 안전한 것은 아닙니다. 정밀 감사는 security-audit 같은 별도 절차가 필요합니다.
- 경고가 잦으면 무시하게 될 수 있어, 실제 위험과 구분하는 판단이 필요합니다.
- Claude Code 환경 전용에 가깝습니다.

## 내 워크플로우에서의 위치
security-audit가 완성된 코드를 사후에 감사하는 스킬이라면, security-guidance는 구현 중 실시간 가이드입니다. Superpowers 구현 단계에 상시로 켜두고, 배포 전에는 security-audit로 정밀 점검하는 조합이 자연스럽습니다.

## 장점
- 쓰는 순간 막아 수정 비용이 낮다.
- Anthropic 공식이라 신뢰도와 유지보수가 좋다.
- 설치 후 별도 절차 없이 동작한다.

## 단점
- 정밀 감사를 대체하지 못한다.
- 오탐 경고가 쌓이면 피로해진다.
- Claude Code 중심이다.

## 한 줄 기억법
**security-guidance = 코딩 도중 보안 위험을 바로 경고하는 공식 플러그인, 감사는 security-audit 몫**
