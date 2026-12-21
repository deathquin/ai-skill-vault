---
type: plugin
name: Postgres MCP Pro
status: candidate
category: data-db
subcategory: database-mcp
tasks: [PostgreSQL 조회, 쿼리 성능 분석, 인덱스 튜닝, 스키마 확인]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: high
cost: low
overlap_with: [supabase-mcp]
last_verified: 2026-12-21
github: https://github.com/crystaldba/postgres-mcp
source: https://github.com/crystaldba/postgres-mcp
install_path:
---

# Postgres MCP Pro

## 분류
**플러그인/MCP 서버**입니다. Crystal DBA가 만든 PostgreSQL 전용 MCP 서버로, GitHub 스타 약 3.4천 개 수준입니다(2026-12 확인). 단순히 쿼리를 실행하는 도구가 아니라, 쿼리 성능을 분석하고 튜닝까지 돕는 쪽에 초점이 있습니다.

## GitHub
- https://github.com/crystaldba/postgres-mcp

## 쉽게 말하면
AI 에이전트에게 PostgreSQL 데이터베이스를 직접 들여다볼 수 있는 눈과, 느린 쿼리를 진단하는 청진기를 달아주는 도구입니다.

에이전트가 스키마를 확인하고, `EXPLAIN`으로 쿼리 실행 계획을 읽고, "이 인덱스를 만들면 얼마나 빨라지는지"를 실제로 만들지 않고 가설 인덱스(hypothetical index)로 시뮬레이션할 수 있습니다. 작업 부하(workload)를 분석해 튜닝 방향을 제안하는 기능도 있습니다.

## 왜 필요한가
- 에이전트는 보통 DB 구조를 모른 채 코드를 씁니다. 실제 스키마·인덱스·데이터 분포를 보면 훨씬 정확한 코드를 쓸 수 있습니다.
- 느린 쿼리의 원인은 추측으로는 잘 안 잡힙니다. 실행 계획과 통계를 직접 봐야 합니다.
- 인덱스를 운영 DB에 바로 만들어보는 것은 위험합니다. 가설 인덱스로 먼저 효과를 재보면 안전합니다.
- AI Mapping Engine처럼 DB 스키마 자체가 작업 대상인 프로젝트에서는, 원본·표준 DB 구조를 에이전트가 직접 확인하는 것이 큰 도움이 됩니다.

## 어떻게 동작하는가
- MCP 서버로 연결하면 에이전트가 스키마 조회, 쿼리 실행, 실행 계획 분석 도구를 쓸 수 있게 됩니다.
- `EXPLAIN` 분석으로 병목 구간(순차 스캔, 정렬, 조인 방식 등)을 짚어줍니다.
- 가설 인덱스를 만들어 실제 인덱스 없이 성능 개선 폭을 추정합니다.
- 쿼리 작업 부하를 분석해 인덱스·설정 튜닝을 제안합니다.
- 접근 모드를 제한할 수 있어, 읽기 전용으로 시작하는 구성이 가능합니다.

## 언제 쓰면 좋은가
- 느린 쿼리나 API 응답 지연의 원인을 찾을 때
- 새 기능의 데이터 모델·인덱스 설계를 실제 데이터 기준으로 검토할 때
- 마이그레이션 전에 기존 스키마와 데이터 상태를 파악할 때
- 에이전트에게 DB 구조를 설명하는 대신 직접 보게 하고 싶을 때

## 언제 조심해야 하는가
- **DB 접근 권한이 걸린 도구라 위험도가 높습니다.** 반드시 읽기 전용 계정으로 시작하고, 최소 권한 원칙을 지킵니다.
- 운영(production) DB에 쓰기 권한을 기본값으로 주면 안 됩니다. 에이전트의 잘못된 쿼리 하나가 데이터를 망가뜨릴 수 있습니다.
- 개인정보·회사 내부 데이터가 든 DB를 외부 AI에 연결하는 것은 보안 정책 확인이 먼저입니다. public Vault에는 접속 정보·비밀번호를 절대 적지 않습니다.
- 무거운 분석 쿼리는 운영 DB에 부하를 줄 수 있습니다. 가능하면 복제본(replica)이나 개발 DB에 붙입니다.
- MySQL 전용 프로젝트라면 이 도구는 맞지 않습니다. PostgreSQL 전용입니다.

## 내 워크플로우에서의 위치
Spec Kit 설계 단계에서 데이터 모델을 검증하거나, 구현 단계에서 쿼리 성능을 확인할 때 쓰는 보조 도구입니다. 설계 결정을 대신 내리는 도구가 아니라, 실제 DB 상태를 근거로 삼게 해주는 도구입니다.

## 장점
- 실행 계획 분석과 가설 인덱스처럼, 단순 조회 MCP에는 없는 튜닝 기능이 있다.
- 에이전트가 실제 스키마를 보고 코딩하므로 추측성 코드가 줄어든다.
- 읽기 전용 모드로 안전하게 시작할 수 있다.

## 단점
- DB 자격 증명을 다루므로 설정 실수 시 보안·데이터 사고로 이어질 수 있다.
- PostgreSQL 전용이라 다른 DB에는 쓸 수 없다.
- 커뮤니티 프로젝트라 공식 도구만큼의 보장은 없다.

## 다른 도구와의 관계
- Supabase MCP: Supabase를 쓰는 경우에만 해당하고, 이쪽은 일반 PostgreSQL 전반을 다룹니다. Supabase 프로젝트라면 Supabase MCP가, 자체 PostgreSQL이면 이쪽이 맞습니다.

## 한 줄 기억법
**Postgres MCP Pro = 에이전트에게 DB를 보여주고 느린 쿼리를 진단하게 하는 도구, 단 읽기 전용부터**
