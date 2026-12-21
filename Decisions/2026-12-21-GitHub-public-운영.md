---
type: decision
date: 2026-12-21
status: active
related: []
---

# GitHub public 운영

## 결정
AI Skill Vault는 특정 컴퓨터에 종속되지 않도록 GitHub public 저장소로 관리한다.

## 이유
- 노트북, 집 컴퓨터, 회사 컴퓨터에서 같은 기준으로 사용할 수 있다.
- AI에게 저장소 경로만 알려주면 `00_Index.md`와 `registry.json`부터 읽게 할 수 있다.
- 변경 이력이 남아 스킬 선택 기준이 어떻게 바뀌었는지 추적할 수 있다.

## 주의점
- public 저장소이므로 비밀번호, 토큰, API 키, 회사 내부 정보, 개인정보를 넣지 않는다.
- 컴퓨터마다 다른 절대 경로는 문서의 기준으로 삼지 않는다.
- 항목을 추가하면 `registry.json`도 함께 갱신한다.
