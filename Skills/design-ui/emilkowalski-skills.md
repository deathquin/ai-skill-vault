---
type: skill
name: emilkowalski/skills
status: candidate
category: design-ui
tasks: [애니메이션, UI 마감, 모션 리뷰, 디자인 엔지니어링, 취향 규칙 축적]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: low
cost: low
overlap_with: [frontend-design, impeccable, hallmark, taste-skill]
last_verified: 2026-12-25
github: https://github.com/emilkowalski/skills
source: https://github.com/emilkowalski/skills
install_path:
---

# emilkowalski/skills

## 분류
**스킬 모음**입니다. Vercel·Linear 출신 디자인 엔지니어 Emil Kowalski(Sonner, Vaul 제작자)가 만든 디자인 엔지니어링 스킬 세트로, 방향 설정보다 애니메이션과 UI 디테일 마감에 중심이 있습니다. 2026-12-25 확인 기준 스킬 약 20종, 스타 약 66k, MIT 라이선스입니다.

## GitHub
- https://github.com/emilkowalski/skills

## 쉽게 말하면
"이 애니메이션은 곡선이 틀렸다, 지속 시간이 길다" 같은 마감 기준을 에이전트에게 가르치는 스킬들입니다. 새 디자인을 발명하는 게 아니라, 만든 화면의 모션과 디테일을 전문가 기준으로 다듬고 검수하게 합니다.

## 왜 필요한가
- UI는 만들었는데 움직임이 어색하거나 촌스러울 때
- 애니메이션 코드 리뷰 기준이 필요할 때
- 세션에서 고친 디자인 지적을 규칙으로 쌓아 다음에 반복하지 않게 하고 싶을 때

## 어떻게 동작하는가
- 설치: `npx skills@latest add emilkowalski/skills` 또는 Claude Code 플러그인 `/plugin marketplace add emilkowalski/skills` 후 `/plugin install emil@emilkowalski` (호출은 `/emil:animate`처럼 네임스페이스 붙음)
- emil-design-eng: 메인 스킬. 애니메이션 중심에 디자인 조언 포함.
- animate: 곡선·지속 시간·속성을 골라 애니메이션을 처음부터 구현.
- review-animations: 기존 애니메이션을 엄격한 규칙으로 리뷰.
- improve-animations: 코드베이스 전체 애니메이션을 감사해 우선순위 있는 실행 계획 제시.
- find-animation-opportunities: 모션을 넣으면 좋은 곳과 넣지 말아야 할 곳을 찾음.
- animation-performance: 프레임 드롭 애니메이션 수정.
- apple-design: Apple 인터페이스·모션 원칙을 웹용으로 번역.
- learn-taste: 세션 끝에서 디자인 수정 지시를 이유와 함께 DESIGN.md 규칙으로 축적.
- 그 외 animate-expo(React Native), mobile-native, break-ui(최악 데이터로 UI 깨뜨려보기), pick-ui-library, ui-research, ask-emil(라우터) 등.

## 언제 쓰면 좋은가
- UI 태스크의 마감·검증 단계에서 모션 품질 검수
- DESIGN.md에 취향 규칙을 쌓아가는 구조와 함께 쓸 때 (learn-taste)

## 언제 조심해야 하는가
- 디자인 방향 자체를 잡아주는 스킬이 아닙니다. 방향은 frontend-design이나 레퍼런스 기반 동결이 따로 필요합니다.
- animate, prototype 같은 이름은 다른 스킬과 충돌해 덮어쓸 수 있습니다.
- React 생태계 중심이라 Vue 프로젝트에서는 원칙만 참고하고 구현은 옮겨 써야 합니다.

## 내 워크플로우에서의 위치
디자인/UI 후보 중 마감 칸입니다. Spec Kit 쪽에서 DESIGN.md로 방향을 동결하고, Superpowers UI 태스크 구현·검증 단계에서 review-animations와 learn-taste를 쓰는 조합이 맞습니다. impeccable의 audit/polish와 겹치므로 둘 다 켜기보다 하나를 고릅니다.

## 장점
- 실무 디자인 엔지니어의 구체적 수치·규칙 기반이라 검수 기준이 명확하다.
- learn-taste로 수정 지시가 규칙 자산으로 쌓인다.

## 단점
- 방향 설정은 못 한다.
- 스킬 수가 많아 전부 설치하면 상시 비용이 는다. 필요한 것만 골라 설치하는 편이 낫다.

## 한 줄 기억법
**emilkowalski/skills = 애니메이션·UI 마감 검수와 취향 규칙 축적 스킬 후보**
