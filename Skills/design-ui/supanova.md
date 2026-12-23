---
type: skill
name: Supanova
status: candidate
category: design-ui
tasks: [랜딩 페이지, 랜딩 페이지 리디자인, 한국어 타이포그래피, 전환 최적화, HTML 디자인]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [frontend-design, hallmark, taste-skill, impeccable]
last_verified: 2026-12-23
github: https://github.com/uxjoseph/supanova-design-skill
source: https://github.com/uxjoseph/supanova-design-skill
install_path:
---

# Supanova

## 분류
**스킬**입니다. 한국어 랜딩 페이지를 프리미엄하게 만드는 디자인 스킬 4종 모음(supanova-design-engine, supanova-redesign-engine, supanova-premium-aesthetic, supanova-full-output)으로, 순수 HTML + Tailwind CSS(CDN) 단일 파일 출력을 강제합니다. 원본 taste-skill을 기반으로 한국어·단일 HTML 출력에 맞게 바꾼 포크입니다.

## GitHub
- https://github.com/uxjoseph/supanova-design-skill

## 쉽게 말하면
AI가 흔히 만드는 뻔한 템플릿 느낌을 규칙으로 차단하고, Pretendard 폰트와 한국어 타이포그래피 기준, 색상·간격·모션 수치를 못 박아 에이전시급 랜딩 페이지를 뽑게 하는 스킬입니다.

## 왜 필요한가
- 한국어 제품 소개·랜딩 페이지를 빠르게 만들 때
- 보라색 그라데이션 같은 AI 티 나는 기본값을 피하고 싶을 때

## 어떻게 동작하는가
- 설치: `npx skills add uxjoseph/supanova-design-skill --skill supanova-design-engine` (스킬별로 따로 설치합니다)
- design-engine: 디자인 분산도·모션 강도·시각 밀도 같은 수치를 조정해 방향을 잡고, 섹션 라이브러리와 고정된 페이지 공식을 따릅니다.
- redesign-engine: 기존 랜딩 페이지를 진단해 가장 임팩트 있는 개선부터 직접 적용합니다. 새로 만드는 게 아니라 기존 HTML을 고치는 스킬입니다.
- premium-aesthetic: 에이전시급 마감(카드 구조, 스프링 애니메이션, 글래스 내비게이션) 기준을 정의합니다.
- full-output 스킬은 플레이스홀더 없이 완성본 전체를 출력하게 강제합니다.
- 추천 조합: 새 페이지 design-engine + full-output, 기존 페이지 업그레이드 redesign-engine, 최고 품질 design-engine + premium-aesthetic + full-output.

## 언제 쓰면 좋은가
- 랜딩 페이지, 제품 소개 페이지, 포트폴리오 페이지
- 한국어 콘텐츠가 기본인 마케팅 페이지

## 언제 조심해야 하는가
- 랜딩 페이지 전용입니다. 기업용 대시보드나 복잡한 업무 화면에는 맞지 않습니다.
- 단일 HTML 파일 출력이라 Vue/React 프로젝트에 그대로 넣는 용도가 아닙니다. 방향 참고용으로 보는 편이 낫습니다.
- 개인 제작 스킬이라 검증 수준은 공식 스킬보다 낮습니다.

## 내 워크플로우에서의 위치
디자인/UI 후보 중 랜딩 페이지 칸입니다. taste-skill의 포크라 그와는 독립적인 대안이 아니라 한국어 특화 버전이므로, 둘을 같이 켜지 말고 하나만 고릅니다. frontend-design, hallmark와도 겹칩니다. redesign-engine은 기존 HTML을 직접 고치므로, Superpowers 태스크로 관리하는 코드에 쓸 때는 태스크 안에서 실행해 수정 내역을 남기는 편이 맞습니다.

## 장점
- 한국어 타이포그래피·Pretendard 기준이 내장돼 있다.
- AI 기본값 차단을 수치 규칙으로 강제한다.

## 단점
- 랜딩 페이지 전용, 단일 HTML 출력.
- 개인 제작이라 유지보수 보장이 약하다.

## 한 줄 기억법
**Supanova = 한국어 랜딩 페이지를 에이전시급으로 뽑는 디자인 스킬 후보**
