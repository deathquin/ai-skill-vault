---
type: plugin
name: Supabase MCP
status: candidate
category: data-db
subcategory: database-mcp
tasks: [Supabase 관리, SQL 실행, 마이그레이션, 로그 확인, Edge Functions]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: high
cost: low
overlap_with: [postgres-mcp-pro]
last_verified: 2026-12-21
github: https://github.com/supabase-community/supabase-mcp
source: https://github.com/supabase-community/supabase-mcp
install_path:
---

# Supabase MCP

## 분류
**플러그인/MCP 서버**입니다. Supabase가 공식 지원하는 MCP 서버로, GitHub 스타 약 3천 개 수준입니다(2026-12 확인). Supabase 프로젝트의 데이터베이스와 플랫폼 기능을 에이전트가 직접 다룰 수 있게 해줍니다.

## GitHub
- https://github.com/supabase-community/supabase-mcp

## 쉽게 말하면
Supabase 대시보드를 사람이 클릭하는 대신, AI 에이전트가 프로젝트를 직접 조회하고 관리하게 해주는 리모컨입니다.

테이블 구조 확인, SQL 실행, 마이그레이션 적용, 로그 조회, 보안·성능 어드바이저 확인, Edge Functions 배포까지 에이전트가 처리할 수 있습니다.

## 왜 필요한가
- Supabase 프로젝트에서는 DB·인증·스토리지·함수가 한곳에 묶여 있어서, 에이전트가 전체 상태를 봐야 정확한 코드를 쓸 수 있습니다.
- 마이그레이션을 파일로만 쓰면 실제 DB 상태와 어긋나기 쉽습니다. 적용 결과를 바로 확인할 수 있습니다.
- 에러 로그와 어드바이저 경고를 에이전트가 직접 읽으면 디버깅 왕복이 줄어듭니다.

## 어떻게 동작하는가
- 원격 MCP 서버로 연결하며, 개인 액세스 토큰으로 인증합니다.
- 프로젝트 범위를 URL 파라미터로 제한할 수 있습니다. 특정 프로젝트만 보이게 좁히는 것이 좋습니다.
- 읽기 전용(read-only) 모드를 URL로 지정할 수 있어, 조회만 허용하는 구성이 가능합니다.
- SQL 실행, 마이그레이션, 로그, 어드바이저, Edge Functions, 타입 생성 등의 도구를 제공합니다.

## 언제 쓰면 좋은가
- Supabase로 백엔드를 구축·운영 중일 때
- 스키마 변경과 마이그레이션을 에이전트와 함께 진행할 때
- 운영 에러 로그를 에이전트가 직접 확인하며 디버깅할 때

## 언제 조심해야 하는가
- **Supabase를 쓰지 않으면 가치가 없습니다.** 자체 PostgreSQL이면 Postgres MCP Pro 쪽이 맞습니다.
- 프로젝트 전체에 쓰기 권한이 열리므로, 프로젝트 범위 제한과 읽기 전용 모드부터 시작합니다.
- 운영 프로젝트에 마이그레이션을 에이전트가 바로 적용하게 두는 것은 위험합니다. 개발 프로젝트에서 먼저 검증합니다.
- 액세스 토큰은 비밀 정보입니다. public Vault나 저장소에 적지 않습니다.

## 내 워크플로우에서의 위치
Supabase를 채택한 프로젝트에서만 의미가 있는 후보입니다. 지금 워크플로우의 기본 구성 요소가 아니라, 스택이 정해졌을 때 꺼내는 카드입니다.

## 장점
- Supabase 공식 지원이라 플랫폼 기능 전반을 다룬다.
- 프로젝트 범위·읽기 전용 제한으로 안전하게 시작할 수 있다.
- 로그와 어드바이저까지 에이전트가 읽어 디버깅이 빨라진다.

## 단점
- Supabase 전용이라 다른 환경에서는 쓸 수 없다.
- 쓰기 권한 범위가 넓어 설정 실수 시 영향이 크다.
- 토큰 관리가 필요하다.

## 다른 도구와의 관계
- Postgres MCP Pro: 일반 PostgreSQL의 쿼리 튜닝에 강합니다. Supabase 프로젝트 안에서는 이쪽이 플랫폼 기능까지 포함해 더 넓습니다.

## 한 줄 기억법
**Supabase MCP = Supabase 프로젝트를 에이전트에게 맡기는 리모컨, 단 범위 제한과 읽기 전용부터**
