---
type: skill
name: Archify
status: candidate
category: docs-diagram
tasks: [아키텍처 다이어그램, 워크플로우 그림, 시퀀스 다이어그램, ERD, PR 설명]
platforms: [claude-code, codex, cursor, github-copilot, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [Spec Kit]
last_verified: 2026-12-21
github: https://github.com/tt-a1i/archify
source: https://github.com/tt-a1i/archify
install_path: 
---

# Archify

## 분류
**스킬**입니다. 코딩 에이전트가 구조화된 JSON을 만들고, Archify 렌더러가 이를 검증해 인터랙티브 HTML 다이어그램으로 바꿉니다.

## GitHub
- https://github.com/tt-a1i/archify

## 쉽게 말하면
Archify는 AI에게 **그림을 직접 그리게 하지 않고, 설계도 데이터로 만들게 한 뒤 기계가 정확히 그려주는 도구**입니다.

AI가 SVG나 Mermaid를 직접 쓰면 선이 겹치거나 글자가 잘리는 일이 많습니다. Archify는 에이전트가 노드와 연결 관계를 JSON으로 정리하고, 렌더러가 배치와 선 경로를 계산합니다.

## 왜 필요한가
시스템 구조, 데이터 흐름, 워크플로우, ERD 같은 내용은 글보다 그림이 이해하기 쉽습니다. 특히 보고서나 PPT에 넣을 구조도를 만들 때 도움이 됩니다.

## 어떻게 동작하는가
1. AI가 코드베이스나 설명을 읽는다.
2. 다이어그램 종류에 맞는 JSON 구조를 만든다.
3. Archify가 스키마와 배치를 검증한다.
4. 오프라인에서도 열리는 단일 HTML 파일로 렌더링한다.
5. 필요하면 이미지나 발표 자료 형태로 내보낸다.

## 언제 쓰면 좋은가
- 프로젝트 아키텍처를 그림으로 설명할 때
- 워크플로우, 시퀀스, 데이터 흐름, ERD를 만들 때
- PR에서 구조 변경을 시각적으로 보여줄 때
- 보고서나 PPT용 구조도가 필요할 때

## 언제 조심해야 하는가
- 단순한 그림 하나면 충분한 경우
- Node.js 실행 환경이 없는 경우
- Mermaid 파일을 그대로 변환하는 용도로 기대하는 경우

## 장점
- 선 겹침과 글자 잘림을 줄일 수 있다.
- 결과물이 단일 HTML이라 공유하기 쉽다.
- 코드 구조 진단과 PR 변경 설명에도 쓸 수 있다.

## 단점
- 설치와 실행 환경이 필요하다.
- 다이어그램 품질은 AI가 만든 구조 데이터 품질에 영향을 받는다.
- 비슷한 이름의 상용 서비스와 혼동할 수 있다.

## 한 줄 기억법
**Archify = AI가 구조를 정리하면 기계가 깔끔한 다이어그램으로 그려주는 스킬**
