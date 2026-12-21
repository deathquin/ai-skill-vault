---
type: skill
name: vue-skills
status: candidate
category: dev-workflow
tasks: [Vue 3 개발, Composition API, Pinia, Vue 테스트, Vue 디버깅]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: medium
cost: low
overlap_with: [context7]
last_verified: 2026-12-21
github: https://github.com/vuejs-ai/skills
source: https://github.com/vuejs-ai/skills
install_path:
---

# vue-skills (vuejs-ai/skills)

## 분류
**스킬 모음**입니다. Vue 팀 쪽 조직(`vuejs-ai`)에서 만든 Vue 3 개발용 에이전트 스킬 저장소로, Claude Code 마켓플레이스와 `npx skills add` 양쪽으로 설치할 수 있습니다.

## GitHub
- https://github.com/vuejs-ai/skills

## 쉽게 말하면
AI가 Vue 3 코드를 쓸 때 흔히 틀리는 지점(Composition API 관용구, 반응성 함정, Pinia 스토어 패턴, 테스트 방식)을 스킬 형태로 가르쳐주는 모음입니다. React식으로 Vue 코드를 쓰는 실수를 줄이는 게 핵심 가치입니다.

포함 스킬:
- `vue-best-practices` — Vue 3 + Composition API + TypeScript 모범 사례, 흔한 함정, 성능
- `vue-pinia-best-practices` — Pinia 스토어 구성, 반응성, 상태 패턴
- `vue-testing-best-practices` — Vitest, Vue Test Utils, Playwright 테스트
- `vue-router-best-practices` — Vue Router 4 가드, 파라미터, 라이프사이클
- `vue-debug-guides` — 런타임 오류, 경고, 비동기 오류 처리
- `create-adaptable-composable` — 재사용 composable 작성 패턴
- `vue-options-api-best-practices`, `vue-jsx-best-practices` — 해당 방식 쓸 때만

## 왜 필요한가
- React에서 Vue로 전환한 프로젝트는 AI가 React 관용구를 Vue 코드에 섞어 쓰는 일이 잦습니다.
- 반응성(`ref`/`reactive`) 함정은 코드 리뷰로 잡기 어렵고 런타임에야 드러납니다.
- Pinia 스토어 구조를 처음부터 제대로 잡으면 나중에 상태 관리를 뜯을 일이 줄어듭니다.

## 어떻게 동작하는가
- 설치: `npx skills add vuejs-ai/skills` 또는 Claude Code에서 `/plugin marketplace add vuejs-ai/skills` 후 개별 설치
- 가장 확실하게 동작시키려면 프롬프트 앞에 `use vue skill`을 붙이라고 README가 안내합니다.
- 전부 설치하지 말고 필요한 것만 골라 설치하는 방식이 가능합니다.

## 언제 쓰면 좋은가
- Vue 3 + Pinia 프론트엔드를 새로 구축할 때 (예: Context Lab MVP의 Vue Flow 화면)
- React 경험은 있지만 Vue 관용구에 익숙하지 않은 팀
- Vue 컴포넌트 테스트를 처음 세팅할 때

## 언제 조심해야 하는가
- **초기 실험 단계**입니다. README에 "Early Experiment / Community Project", "환각으로 불완전할 수 있음"이라고 명시돼 있습니다. 스킬 내용을 맹신하지 말고 공식 문서(Context7 등)와 대조하세요.
- 전부 설치하면 컨텍스트만 먹습니다. `vue-best-practices`와 `vue-pinia-best-practices` 두 개부터 시작하는 게 좋습니다.
- Options API/JSX 스킬은 Composition API 프로젝트에선 불필요합니다.

## 장점
- Vue 팀 쪽 조직이 만들어 방향성은 신뢰할 만합니다.
- 스킬 단위로 골라 설치할 수 있어 가볍습니다.
- 테스트·디버깅까지 커버합니다.

## 단점
- 초기 실험이라 완성도와 유지보수 지속성이 검증되지 않았습니다.
- 자동 활성화가 확실하지 않아 프롬프트 접두사가 필요할 수 있습니다.

## 한 줄 기억법
Vue 코드의 React식 실수를 막는 스킬 모음. 단, 초기 실험이라 best-practices와 pinia만 골라 쓰고 공식 문서로 대조할 것.
