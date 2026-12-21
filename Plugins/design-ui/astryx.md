---
type: plugin
name: Astryx
status: candidate
category: design-ui
subcategory: design-system
tasks: [React UI, 디자인 시스템, 컴포넌트, 테마, 템플릿]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [21st.dev MCP, Hallmark, hairline]
last_verified: 2026-12-21
github: https://github.com/meta/astryx
source: https://github.com/meta/astryx
install_path: 
---

# Astryx

## 분류
엄밀히는 **디자인 시스템/UI 라이브러리**입니다. 스킬 하나로 보기보다, React 컴포넌트와 테마, CLI, MCP, 에이전트용 스킬을 함께 제공하는 도구 묶음이라 이 Vault에서는 `Plugins`에 둡니다.

## GitHub
- https://github.com/meta/astryx

## 쉽게 말하면
Astryx는 Meta가 공개한 **React용 디자인 시스템**입니다.

버튼, 카드, 입력창, 레이아웃, 테마 같은 UI 부품을 미리 만들어두고, 사람과 AI가 같은 부품을 사용해 화면을 만들게 합니다. AI가 매번 CSS 값을 추측하는 대신 정해진 컴포넌트와 토큰을 쓰게 하는 것이 핵심입니다.

## 왜 필요한가
AI가 UI를 만들 때 색상, 간격, 폰트 크기를 제각각 정하면 화면 일관성이 깨집니다. Astryx 같은 디자인 시스템을 쓰면 컴포넌트와 테마 기준이 고정되어 결과물이 더 안정적입니다.

## 어떻게 동작하는가
1. React 프로젝트에 Astryx core와 theme, CLI를 설치한다.
2. 템플릿에서 화면을 시작한다.
3. 정해진 컴포넌트와 디자인 토큰으로 내용을 채운다.
4. AI 에이전트는 Astryx 스킬, CLI, MCP를 통해 컴포넌트 사용법을 확인한다.

## 언제 쓰면 좋은가
- React 19 기반 새 프로젝트
- 대시보드, 관리자 화면, 내부 도구처럼 일관된 UI가 중요한 경우
- AI에게 템플릿 기반으로 화면을 만들게 하고 싶을 때
- 테마를 바꿔가며 제품 분위기를 조정하고 싶을 때

## 언제 조심해야 하는가
- 이미 다른 디자인 시스템을 쓰고 있는 프로젝트
- React가 아닌 스택
- 베타 성격의 변경 가능성을 감안해야 하는 경우
- Meta 스타일이 서비스 브랜드와 맞지 않을 때

## 장점
- 컴포넌트와 테마 기준이 분명하다.
- AI가 참고할 CLI, MCP, 스킬이 함께 제공된다.
- 템플릿 기반으로 화면 제작 속도를 높일 수 있다.

## 단점
- 도입하면 프로젝트 UI 구조가 Astryx에 묶일 수 있다.
- 기존 프로젝트에 넣으면 마이그레이션 비용이 생긴다.
- 버전과 문서 변경을 계속 확인해야 한다.

## 한 줄 기억법
**Astryx = 사람과 AI가 같은 부품으로 화면을 만드는 Meta 디자인 시스템**
