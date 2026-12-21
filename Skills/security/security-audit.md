---
type: skill
name: security-audit
status: candidate
category: security
tasks: [보안 감사, 취약점 점검, 코드 리뷰, 인증 점검, 권한 점검]
platforms: [claude-code, codex, github-copilot, generic]
tested_on: []
risk: high
cost: high
overlap_with: [verify-all, Superpowers]
last_verified: 2026-12-21
github: https://github.com/cloudflare/security-audit-skill
source: https://github.com/cloudflare/security-audit-skill
install_path: 
---

# security-audit

## 분류
**스킬**입니다. 코딩 에이전트를 보안 감사자처럼 동작하게 만드는 Agent Skill입니다.

주의: `security-audit`라는 이름의 스킬은 여러 개 있습니다. 이 노트는 Cloudflare가 공개한 `cloudflare/security-audit-skill` 기준입니다.

## GitHub
- https://github.com/cloudflare/security-audit-skill

## 쉽게 말하면
security-audit는 AI에게 코드베이스를 읽고 **보안 취약점이 어디서 어떻게 악용될 수 있는지** 찾아보게 하는 스킬입니다.

단순히 의심스러운 줄을 나열하는 것이 아니라, 공격 경로, 영향, 수정 방법, 독립 검증 결과를 보고서로 정리하는 것을 목표로 합니다.

## 왜 필요한가
보안 문제는 코드 한 줄만 봐서는 잘 드러나지 않습니다. 인증, 권한, 입력 처리, 데이터 흐름이 연결될 때 취약점이 됩니다.

이 스킬은 여러 에이전트를 나눠 구조 파악, 취약점 탐색, 후보 검증, 보고서 작성을 단계별로 진행합니다.

## 어떻게 동작하는가
1. 코드베이스 구조와 신뢰 경계를 파악한다.
2. 입력 지점과 권한 흐름을 중심으로 취약점을 찾는다.
3. 찾은 후보를 별도 검증자가 반박하거나 확인한다.
4. 확정, 추가 검증 필요, 기각으로 나눠 보고한다.
5. 필요하면 변경분만 CI에서 다시 검사한다.

## 언제 쓰면 좋은가
- 출시 전 보안 점검이 필요할 때
- 인증, 권한, 결제, 개인정보 코드가 있을 때
- 외부 입력을 많이 받는 API나 웹앱을 점검할 때
- 보안 리뷰를 체계적으로 남기고 싶을 때

## 언제 조심해야 하는가
- 신뢰할 수 없는 코드를 내 컴퓨터에서 바로 실행할 때
- 실제 운영 사이트에 공격성 테스트를 할 때
- AI가 찾은 결과를 검증 없이 확정 취약점으로 믿을 때
- 비용과 시간이 큰 전체 감사를 작은 수정마다 돌릴 때

## 장점
- 공격 경로와 영향까지 설명한다.
- 독립 검증 단계가 있어 오탐을 줄이는 데 도움이 된다.
- 보고서 형태로 남기기 좋다.

## 단점
- 전체 감사는 시간과 토큰 비용이 크다.
- 결과는 강한 단서이지 최종 증명은 아니다.
- 샌드박스나 컨테이너 같은 실행 환경 준비가 필요할 수 있다.

## 한 줄 기억법
**security-audit = AI 에이전트에게 코드 보안 감사를 시키는 스킬**
