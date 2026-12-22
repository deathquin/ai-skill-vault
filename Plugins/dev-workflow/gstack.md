---
type: plugin
name: gstack
status: candidate
category: dev-workflow
subcategory: skill-bundle
tasks: [아이디어 검토, 계획 리뷰, 코드 리뷰, 디자인 탐색, 시각 감사, 브라우저 QA, PR 출하, 파괴적 명령 차단]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Superpowers, Spec-Kit, code-review, commit-commands, playwright-mcp, grill-me, hallmark, impeccable]
last_verified: 2026-12-22
github: https://github.com/garrytan/gstack
source: https://github.com/garrytan/gstack
install_path:
---

# gstack

## 분류
**플러그인(스킬 번들)**입니다. Y Combinator 대표 Garry Tan이 공개한 에이전트 스킬 모음으로, 마크다운 스킬만이 아니라 자체 스크립트·컴파일된 CLI 도구·브라우저·훅까지 함께 설치됩니다. 그래서 순수 스킬이 아니라 플러그인으로 분류합니다. MIT 라이선스, 2026-12-21 기준 GitHub 스타 약 14.5만 개로 보고됐습니다.

## GitHub
- https://github.com/garrytan/gstack

## 쉽게 말하면
gstack은 코딩 에이전트 하나를 작은 엔지니어링 팀처럼 나눠 쓰는 스킬 묶음입니다. 단계마다 역할이 정해져 있습니다.

- `/office-hours` — 코드 짜기 전에 아이디어의 전제를 캐묻고 설계 문서를 씁니다.
- `/plan-ceo-review`, `/plan-eng-review`, `/autoplan` — 계획의 범위와 아키텍처를 검토합니다.
- `/review` — diff에서 테스트는 통과하지만 운영에서 터질 버그를 찾습니다.
- `/qa` — 실제 브라우저를 열어 테스트하고, 버그마다 회귀 테스트를 만듭니다.
- `/gstack-ship` — 테스트와 리뷰를 돌리고 PR을 엽니다.
- `/careful`, `/freeze` — 파일 삭제·데이터 소실 같은 파괴적 명령을 실행 전에 막는 가드입니다.
- `/design-consultation` — 제품 공간을 조사해 디자인 시스템을 처음부터 제안하고 `DESIGN.md`를 씁니다. 폰트·색상 미리보기와 목업 포함.
- `/design-shotgun` — 디자인 변형 여러 개를 생성해 브라우저 비교 보드에서 고르고 반복합니다. 취향 기억이 다음 변형에 반영됩니다.
- `/plan-design-review` — 개발 전 계획 단계에서 디자인 차원별로 점수를 매기고 빈 상태·오류 상태·모바일 같은 빈틈을 짚습니다.
- `/design-review` — 실제 사이트를 시각 감사(간격·위계·AI 티 나는 패턴)하고, 찾은 것을 원자 커밋으로 직접 고치며 전후 스크린샷을 남깁니다.
- `/design-html` — 확정된 목업을 반응형 HTML/CSS로 바꿉니다. React·Vue·Svelte 감지.

기본 설치는 핵심 10개 스킬만 연결하고, 전체는 60개 이상(보고 시점마다 63~73개로 다름)입니다.

## 왜 필요한가
- 아이디어 검토부터 출하까지 단계별 절차가 이미 짜여 있어, 혼자 개발할 때 빠뜨리기 쉬운 검토·QA·출하 단계를 강제합니다.
- 파괴적 명령 가드는 에이전트가 실수로 파일을 지우는 사고를 실행 전에 막습니다.
- 브라우저 QA가 스킬 안에 들어 있어 UI 검증까지 한 흐름으로 이어집니다.

## 어떻게 동작하는가
- 설치: `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` (Git과 Bun 필요). 플러그인 경로(`/plugin marketplace add garrytan/gstack`)도 있지만 결국 같은 setup을 실행합니다.
- 스킬이 단계마다 자체 바이너리를 호출합니다. 순수 지시문 스킬이 아니므로, 설치 전에 스크립트가 무엇을 실행하는지 읽어보는 것이 좋습니다.
- 텔레메트리와 API 키 환경변수(`GSTACK_ANTHROPIC_API_KEY` 등)를 쓰는 기능이 있어, 켜기 전에 프라이버시 문서를 확인해야 합니다.

## 언제 쓰면 좋은가
- 혼자 빠르게 제품을 만들며 아이디어 검토→계획→리뷰→QA→출하를 한 흐름으로 돌리고 싶을 때
- 파괴적 명령 가드만이라도 켜서 에이전트 사고를 막고 싶을 때
- 기존 워크플로가 없는 새 프로젝트에서 절차를 통째로 빌려 쓰고 싶을 때

## 언제 조심해야 하는가
- **Spec Kit + Superpowers와 역할이 크게 겹칩니다.** office-hours·plan 리뷰는 Spec Kit의 스펙·설계와, review·qa·ship은 Superpowers의 리뷰·검증·PR과 중복됩니다. 전체를 얹으면 설계와 리뷰가 두 번씩 돌아 토큰과 시간이 늘어납니다.
- 스킬 수가 많아 상시 컨텍스트 부담과 절차 강제 비용이 큽니다. 핵심 10개만 켜는 기본 설치를 유지하는 편이 낫습니다.
- 자체 스크립트·바이너리를 실행하므로, 설치 전 코드 확인과 텔레메트리 설정 확인이 필요합니다.

## 내 워크플로우에서의 위치
전체를 도입하기보다 **골라 쓰는 후보**입니다. Spec Kit이 스펙·설계, Superpowers가 구현·리뷰를 맡는 현재 구조에서 gstack의 계획·코드 리뷰 스킬은 중복입니다. 겹치지 않는 칸은 세 가지입니다.

1. **디자인 탐색** — Spec Kit의 "설계"는 요구사항·아키텍처 설계이지 시각 디자인이 아닙니다. 목업 생성, 변형 비교, 디자인 시스템 제안은 Spec Kit에 없습니다. `/design-consultation`·`/design-shotgun`으로 방향을 정하고, 확정된 결과(`DESIGN.md`)를 Spec Kit 스펙의 디자인 요구사항으로 고정하는 순서가 맞습니다.
2. **파괴적 명령 가드** (`/careful`, `/freeze`)
3. **브라우저 QA 흐름** (`/qa`)

주의할 경계:

- `/plan-design-review`는 계획을 직접 고치는 스킬이라, Spec Kit이 plan의 진실 원본인 구조와 충돌할 수 있습니다. 쓴다면 plan 확정 **전** 리뷰 입력으로만 쓰고, 반영은 Spec Kit 쪽에서 합니다.
- `/design-review`는 감사에서 끝나지 않고 코드를 직접 고쳐 커밋합니다. Superpowers 리뷰를 거치지 않는 수정이 되므로, 감사 결과만 받아 수정은 Superpowers로 돌리거나, 이 예외를 명시적으로 허용할지 정해야 합니다.
- `/design-html`은 구현이라 Superpowers와 겹칩니다. 목업을 코드로 옮기는 단계는 Superpowers 쪽에 두는 편이 일관됩니다.
- 디자인 후보인 hallmark·impeccable과도 겹칩니다. gstack 디자인 스킬은 목업·변형 생성까지 하고, hallmark·impeccable은 규칙·감사 중심이라 용도가 조금 다릅니다.

## 장점
- 단계별 역할 분리가 검증된 형태로 짜여 있고, 커뮤니티 규모가 크다.
- 파괴적 명령 가드와 브라우저 QA가 기본 포함이다.
- MIT 라이선스로 무료다.

## 단점
- 기존 Spec Kit + Superpowers와 설계·리뷰가 중복된다.
- 스킬·도구가 많아 컨텍스트·토큰 부담과 유지 비용이 크다.
- 자체 바이너리 실행과 텔레메트리 확인이 필요하다.

## 한 줄 기억법
**gstack = 역할별 스킬 묶음, 전체 도입보다 디자인 탐색·가드·QA만 골라 쓰는 후보 (Spec Kit이 못 하는 시각 디자인이 핵심 빈칸)**
