---
type: index
updated: 2026-12-21
---

# AI Skill Vault

AI에게 특정 업무를 시킬 때, 이 Vault를 먼저 읽고 적합한 스킬·플러그인·워크플로우를 선택하기 위한 카탈로그입니다.

AI는 먼저 [[01_AI-READING-GUIDE]]와 `registry.json`을 확인한다.

## AI 선택 규칙

1. 작업 유형과 위험도를 먼저 판단한다.
2. `status: adopted`인 항목을 우선한다.
3. 후보가 겹치면 `last_verified`가 최신이고, 겹침(overlap_with)이 적은 항목을 고른다.
4. 선택 이유와 쓰지 않은 대안을 짧게 설명한다.
5. 실제 실행 파일은 프로젝트의 스킬 경로를 사용하고, 이 Vault는 선택 기준과 평가 기록으로만 사용한다.

## 카테고리별 구성

### 개발 워크플로우 (`dev-workflow`)

- [[lane-router]] — S/M/L 작업 분류 후보
- [[task-packet-compiler]] — 병렬 실행용 태스크 패킷 후보
- [[verify-all]] — 검증 게이트 후보
- [[pr-ready]] — PR 정리 후보
- [[ponytail]] — 최소 변경·과잉 구현 방지 스킬 후보
- [[Spec-Kit]] — 스펙·설계·태스크의 단일 진실 원본
- [[Superpowers]] — 구현·TDD·디버깅·리뷰·검증 전용, 설계 금지

### 디자인/UI (`design-ui`)

- [[hallmark]] — AI 티 나는 UI를 막는 디자인 스킬 후보
- [[impeccable]] — UI 디자인 감사·다듬기 스킬 후보
- [[ui-ux-pro-max-skill]] — 디자인 데이터 검색 기반 UI/UX 스킬 후보
- [[taste-skill]] — 프론트엔드 디자인 취향 스킬 후보
- [[21st-dev-mcp]] — UI 컴포넌트 검색·설치 MCP 후보
- [[hairline]] — 인터랙티브 라인 일러스트 라이브러리 후보
- [[astryx]] — Meta React 디자인 시스템 후보

### 프롬프트·글쓰기 (`prompt-writing`)

- [[prompt-master]] — AI 도구별 프롬프트 작성 스킬 후보
- [[im-not-ai]] — 한국어 AI 티 제거 윤문 스킬 후보
- [[fluent-korean]] — Claude Code 한국어 출력 스타일 플러그인 후보

### 문서·다이어그램 (`docs-diagram`)

- [[archify]] — 아키텍처 다이어그램 생성 스킬 후보
- [[markitdown]] — 문서 Markdown 변환 도구 후보

### 보안 (`security`)

- [[security-audit]] — 코드 보안 감사 스킬 후보

### 컨텍스트·비용 (`context-cost`)

- [[headroom]] — 컨텍스트 압축·토큰 절약 도구 후보
- [[rtk]] — 셸 명령 출력 압축으로 토큰 절약 후보 (가장 먼저 시험해볼 만함)
- [[caveman]] — 답변을 짧게 만들어 출력 토큰 절약 후보
- [[context-mode]] — 도구 출력을 컨텍스트 밖에 격리하는 토큰 절약 후보

## 폴더

- `Skills/<category>/` — 개별 스킬 카드 (카테고리 하위 폴더: `dev-workflow`, `design-ui`, `prompt-writing`, `docs-diagram`, `security`, `context-cost`)
- `Plugins/<category>/` — 플러그인·프레임워크·MCP 카드 (카테고리 하위 폴더는 Skills와 동일)
- `Workflows/` — 업무별 조합
- `Decisions/` — 선택·폐기 이유와 실패 기록
- `Templates/` — 새 카드 템플릿
- `Inbox/` — 아직 평가하지 않은 후보
