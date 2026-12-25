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
- [[context7]] — 최신·버전별 라이브러리 문서 조회 MCP 후보 (가장 먼저 추가할 만함)
- [[github-mcp]] — 이슈·PR·CI를 에이전트가 직접 읽는 GitHub 공식 MCP 후보
- [[playwright-mcp]] — 실제 브라우저 조작·흐름 검증 MCP 후보
- [[chrome-devtools-mcp]] — 콘솔·네트워크·성능 디버깅 MCP 후보
- [[serena]] — 심볼 단위 코드 탐색·편집 도구 후보
- [[skill-creator]] — 커스텀 스킬 제작·평가 공식 메타 스킬 후보
- [[grill-me]] — 구현 전 인터뷰로 요구사항 빈틈을 캐내는 스킬 후보
- [[code-review]] — 확신도 필터로 오탐을 거르는 다중 에이전트 PR 리뷰 공식 플러그인 후보
- [[commit-commands]] — 커밋·푸시·PR 생성 명령 공식 플러그인 후보
- [[improve-codebase-architecture]] — 구조 개선 기회를 보고서로 보여주는 정기 점검 스킬 후보
- [[handoff]] — 세션·에이전트 인수인계 문서 압축 스킬 후보
- [[openspec]] — 변경분(delta)만 기록하는 스펙 관리 도구 후보 (초기 개발 후 전환 후보, 채택 미확정)
- [[vue-skills]] — Vue 3·Pinia 모범 사례 스킬 모음 후보 (초기 실험, 골라 설치)
- [[pyright-lsp]] — Claude Code에 Pyright를 연결해 편집 직후 Python 타입 진단을 받는 공식 LSP 플러그인 후보 (바이너리 별도 설치)
- [[gstack]] — 아이디어 검토부터 QA·출하까지 역할별 스킬 번들 후보 (Spec Kit·Superpowers와 중복, 디자인 탐색·가드·QA만 선별)
- [[elephant-goldfish-model]] — 코끼리가 설계하고 금붕어가 맥락 없이 리뷰하는 Google 플러그인 후보 (스펙 확정 전 독립 리뷰)
- [[cli-anything]] — GUI 앱을 에이전트용 CLI로 바꿔주는 생성기·허브 후보
- [[mcp-builder]] — MCP 서버를 제대로 만드는 Anthropic 공식 가이드 스킬 후보

### 디자인/UI (`design-ui`)

- [[frontend-design]] — Anthropic 공식 디자인 방향 스킬 후보 (파일 하나, 가벼움)
- [[hallmark]] — AI 티 나는 UI를 막는 디자인 스킬 후보
- [[impeccable]] — UI 디자인 감사·다듬기 스킬 후보
- [[ui-ux-pro-max-skill]] — 디자인 데이터 검색 기반 UI/UX 스킬 후보
- [[taste-skill]] — 프론트엔드 디자인 취향 스킬 후보
- [[21st-dev-mcp]] — UI 컴포넌트 검색·설치 MCP 후보
- [[hairline]] — 인터랙티브 라인 일러스트 라이브러리 후보
- [[astryx]] — Meta React 디자인 시스템 후보
- [[hyperframes]] — HTML을 쓰면 MP4가 되는 영상 제작 프레임워크 후보
- [[supanova]] — 한국어 랜딩 페이지를 에이전시급으로 뽑는 디자인 스킬 후보
- [[emilkowalski-skills]] — 애니메이션·UI 마감 검수와 취향 규칙 축적 스킬 후보
- [[web-artifacts-builder]] — 복잡한 화면을 단일 HTML 프로토타입으로 만드는 공식 스킬 후보

### 프롬프트·글쓰기 (`prompt-writing`)

- [[prompt-master]] — AI 도구별 프롬프트 작성 스킬 후보
- [[im-not-ai]] — 한국어 AI 티 제거 윤문 스킬 후보
- [[fluent-korean]] — Claude Code 한국어 출력 스타일 플러그인 후보

### 문서·다이어그램 (`docs-diagram`)

- [[archify]] — 아키텍처 다이어그램 생성 스킬 후보
- [[markitdown]] — 문서 Markdown 변환 도구 후보
- [[anthropic-document-skills]] — PPT·Word·Excel·PDF 생성 공식 스킬 모음 후보
- [[anatomy]] — 기술 개념을 작동하는 기계 그림으로 바꿔주는 설명 일러스트 스킬 후보

### 보안 (`security`)

- [[security-audit]] — 코드 보안 감사 스킬 후보
- [[security-guidance]] — 코딩 도중 보안 위험을 경고하는 공식 플러그인 후보
- [[rea]] — 소스 없이 앱·바이너리를 분석하는 리버스 엔지니어링 MCP 후보 (권한 있는 대상만)

### 컨텍스트·비용 (`context-cost`)

- [[headroom]] — 컨텍스트 압축·토큰 절약 도구 후보
- [[rtk]] — 셸 명령 출력 압축으로 토큰 절약 후보 (가장 먼저 시험해볼 만함)
- [[caveman]] — 답변을 짧게 만들어 출력 토큰 절약 후보
- [[context-mode]] — 도구 출력을 컨텍스트 밖에 격리하는 토큰 절약 후보
- [[claude-mem]] — 세션 간 기억으로 재설명 비용을 줄이는 플러그인 후보
- [[ccusage]] — 토큰 사용량·비용 측정 도구 후보 (절감 효과 검증용)

### 데이터·DB (`data-db`)

- [[postgres-mcp-pro]] — PostgreSQL 스키마 조회·쿼리 튜닝 MCP 후보 (읽기 전용부터)
- [[supabase-mcp]] — Supabase 프로젝트 관리 공식 MCP 후보 (범위 제한·읽기 전용부터)

### 리서치·웹 (`research-web`)

- [[exa-mcp]] — 본문 추출까지 해주는 AI용 웹 검색 MCP 후보
- [[firecrawl-mcp]] — 웹사이트를 Markdown으로 긁어오는 추출 MCP 후보
- [[research]] — 1차 출처로 조사해 인용 붙은 파일로 남기는 스킬 후보
- [[perplexity-mcp]] — 인용 달린 실시간 검색·리서치 공식 MCP 후보

## 폴더

- `Skills/<category>/` — 개별 스킬 카드 (카테고리 하위 폴더: `dev-workflow`, `design-ui`, `prompt-writing`, `docs-diagram`, `security`, `context-cost`, `data-db`, `research-web`)
- `Plugins/<category>/` — 플러그인·프레임워크·MCP 카드 (카테고리 하위 폴더는 Skills와 동일)
- `Workflows/` — 업무별 조합
- `Decisions/` — 선택·폐기 이유와 실패 기록
- `Templates/` — 새 카드 템플릿
- `Inbox/` — 아직 평가하지 않은 후보
