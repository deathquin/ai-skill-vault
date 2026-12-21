---
type: plugin
name: Headroom
status: candidate
category: context-cost
subcategory: context-compression
tasks: [토큰 절약, 컨텍스트 압축, 로그 압축, RAG 최적화, 비용 절감]
platforms: [claude-code, codex, cursor, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: []
last_verified: 2026-12-21
github: https://github.com/headroomlabs-ai/headroom
source: https://github.com/headroomlabs-ai/headroom
install_path: 
---

# Headroom

## 분류
**플러그인/도구**입니다. 단순 스킬이라기보다 라이브러리, 프록시, MCP 서버 형태로 AI가 읽는 내용을 압축해주는 컨텍스트 압축 도구입니다.

주의: 같은 이름의 다른 프로젝트도 있습니다. 이 노트는 토큰 압축 도구인 `headroomlabs-ai/headroom` 기준입니다. 구독 한도 확인 도구인 `Apertur3/headroom`과는 다릅니다.

## GitHub
- https://github.com/headroomlabs-ai/headroom

## 쉽게 말하면
Headroom은 AI에게 긴 로그, 파일, 도구 출력, RAG 문서를 그대로 넘기지 않고 **핵심만 압축해서 전달**하는 도구입니다.

회의 자료 100쪽을 그대로 읽히는 대신, 중요한 내용만 요약본으로 주는 것과 비슷합니다. 목적은 답변 품질을 유지하면서 입력 토큰과 비용을 줄이는 것입니다.

## 왜 필요한가
코딩 에이전트는 테스트 로그, 검색 결과, 파일 내용, 대화 기록을 많이 읽습니다. 이 내용이 길수록 토큰 비용이 오르고, 컨텍스트 한도도 빨리 찹니다.

Headroom은 특히 반복되는 JSON, 로그, 도구 출력처럼 압축 여지가 큰 내용을 줄이는 데 강합니다.

## 어떻게 동작하는가
- 라이브러리: 앱 코드 안에서 메시지를 압축한다.
- 프록시: AI 요청이 지나가는 길목에서 압축한다.
- MCP 서버: 에이전트가 필요할 때 압축 도구를 호출한다.
- Agent wrap: Claude Code, Codex 같은 코딩 에이전트를 감싸서 실행한다.

## 언제 쓰면 좋은가
- 긴 로그와 테스트 출력을 자주 AI에게 넘길 때
- RAG 문서가 많아 토큰 비용이 클 때
- 멀티에이전트 개발로 컨텍스트 사용량이 빠르게 늘 때
- 같은 JSON 구조가 반복되는 도구 출력이 많을 때

## 언제 조심해야 하는가
- 압축 과정에서 중요한 세부사항이 사라질 수 있는 경우
- 회사 보안 정책상 프록시나 외부 도구 사용이 제한되는 경우
- 짧은 프롬프트만 쓰는 작업이라 효과가 작은 경우

## 장점
- 입력 토큰과 비용을 줄일 수 있다.
- 로컬 실행을 전제로 하면 데이터 외부 전송 부담이 적다.
- 여러 코딩 에이전트와 연결할 수 있다.

## 단점
- 압축 품질 검증이 필요하다.
- 프록시 방식은 설정과 장애 지점이 늘어난다.
- 이름이 같은 다른 Headroom 프로젝트와 혼동하기 쉽다.

## 한 줄 기억법
**Headroom = AI가 읽는 긴 내용을 압축해 토큰을 아끼는 도구**
