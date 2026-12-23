---
type: plugin
name: CLI-Anything
status: candidate
category: dev-workflow
subcategory: cli-generator
tasks: [CLI 생성, 에이전트 네이티브 도구, GUI 앱 자동화, 하네스]
platforms: [claude-code, codex, cursor, generic]
tested_on: []
risk: medium
cost: high
overlap_with: [Serena, GitHub MCP Server]
last_verified: 2026-12-23
github: https://github.com/HKUDS/CLI-Anything
source: https://github.com/HKUDS/CLI-Anything
install_path:
---

# CLI-Anything

## 분류
**플러그인(생성기+레지스트리)**입니다. 홍콩대 HKUDS 연구실이 만든 도구로, 기존 소프트웨어의 소스를 읽어 에이전트가 쓸 수 있는 CLI를 생성합니다. Apache-2.0 라이선스.

## GitHub
- https://github.com/HKUDS/CLI-Anything

## 쉽게 말하면
Blender, GIMP, LibreOffice 같은 GUI 앱을 에이전트가 클릭으로 조작하는 대신, 구조화된 명령어와 JSON 출력으로 다루게 해줍니다. 이미 만들어진 CLI는 CLI-Hub에서 설치하고, 없으면 7단계 파이프라인으로 새로 생성합니다.

## 왜 필요한가
- GUI 앱을 에이전트 워크플로에 넣어야 할 때 (문서 변환, 이미지·영상 처리, GIS 등)
- 내부 도구를 에이전트 친화적 CLI로 감쌀 때

## 어떻게 동작하는가
- 설치: Claude Code에서 `/plugin marketplace add HKUDS/CLI-Anything` 후 `/plugin install cli-anything`. 기존 CLI는 `pip install cli-anything-hub`로 설치합니다.
- 생성 품질은 강한 모델에 의존합니다. 하네스는 대상 앱 자체를 별도로 설치해야 동작합니다.

## 언제 쓰면 좋은가
- 데스크톱 앱 자동화가 필요한 작업
- 사내 도구를 에이전트용 CLI로 만들 때

## 언제 조심해야 하는가
- 생성된 CLI는 커뮤니티 산출물이라 설치 전 코드 확인이 필요합니다.
- 생성 파이프라인이 길어 토큰 비용이 큽니다.

## 내 워크플로우에서의 위치
개발 워크플로우 후보입니다. 일상 코딩보다 앱 자동화가 필요할 때 꺼내 쓰는 도구입니다.

## 장점
- GUI 클릭 자동화보다 구조적이고 결정적이다.
- 기존 하네스 60개 이상을 바로 설치할 수 있다.

## 단점
- 생성 비용이 크고, 하네스 품질 편차가 있다.

## 한 줄 기억법
**CLI-Anything = GUI 앱을 에이전트용 CLI로 바꿔주는 생성기·허브 후보**
