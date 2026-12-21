---
type: plugin
name: pyright-lsp
status: candidate
category: dev-workflow
subcategory: lsp
tasks: [Python 타입 검사, 코드 인텔리전스, 정의 이동, 참조 찾기, 편집 후 진단]
platforms: [claude-code]
tested_on: []
risk: low
cost: low
overlap_with: [serena]
last_verified: 2026-12-21
github: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pyright-lsp
source: https://code.claude.com/docs/en/plugins/code-intelligence
install_path: 
---

# pyright-lsp

## 분류
**플러그인**입니다. Anthropic 공식 플러그인 마켓플레이스(`claude-plugins-official`)에 들어 있는 Python용 LSP(언어 서버) 플러그인입니다. 실제 분석은 Microsoft의 Pyright 언어 서버가 합니다.

## GitHub
- 플러그인: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pyright-lsp
- Pyright 본체: https://github.com/microsoft/pyright

## 쉽게 말하면
pyright-lsp는 Claude Code에게 에디터(VS Code)가 가진 Python 코드 이해 능력을 붙여주는 플러그인입니다.

평소 에이전트는 코드를 텍스트로 읽고 검색해서 구조를 파악합니다. LSP가 연결되면 "이 함수의 정의가 어디인지", "이 변수를 어디서 쓰는지", "지금 고친 코드에 타입 오류가 생겼는지"를 언어 서버가 정확히 알려줍니다. 특히 편집 직후 타입 오류·누락된 import 같은 진단이 자동으로 돌아와서, 빌드나 테스트를 돌리기 전에 에이전트가 스스로 고칠 수 있습니다.

## 왜 필요한가
- Python은 타입 힌트가 있어도 실행 전에는 오류가 드러나지 않아, 에이전트가 만든 타입 실수가 테스트 단계까지 숨어 있기 쉽습니다.
- 텍스트 검색(grep)은 동명이인 함수나 문자열 속 이름까지 잡아내지만, LSP는 심볼 단위로 정확히 찾습니다.
- 진단이 편집 직후에 오면 수정 루프가 짧아져, 리뷰·검증 단계에서 반려되는 횟수가 줄어듭니다.

## 어떻게 동작하는가
- 플러그인 자체는 연결 설정만 담고 있고, 언어 서버 바이너리는 따로 설치해야 합니다.
  1. `npm install -g pyright` (또는 `pip install pyright`)로 `pyright-langserver`를 PATH에 올립니다.
  2. Claude Code에서 `/plugin install pyright-lsp@claude-plugins-official`로 플러그인을 설치합니다.
- `.py`, `.pyi` 파일에 대해 정의 이동, 참조 찾기, 호버 타입 정보, 실시간 진단을 제공합니다.
- 바이너리가 PATH에 없으면 플러그인만 설치된 채 아무 일도 일어나지 않으므로, 설치 후 `pyright --version`으로 확인하는 것이 좋습니다.

## 언제 쓰면 좋은가
- FastAPI처럼 타입 힌트와 Pydantic 모델이 많은 Python 프로젝트
- 모듈이 많아 정의·참조를 텍스트 검색으로 찾기 번거로운 코드베이스
- Superpowers 구현 단계에서 편집 직후 타입 오류를 바로 잡고 싶을 때

## 언제 조심해야 하는가
- 플러그인만 설치하고 바이너리를 빼먹으면 조용히 동작하지 않습니다. 가장 흔한 실패 지점입니다.
- Pyright의 엄격도는 프로젝트 설정(`pyrightconfig.json`, `pyproject.toml`)에 따라 달라집니다. 설정이 없으면 기본 모드로 동작해, 기대보다 느슨하거나 시끄러울 수 있습니다.
- 타입 검사는 런타임 동작을 보장하지 않습니다. 테스트와 검증 게이트를 대체하지 못합니다.
- Claude Code 전용입니다. 다른 에이전트에서는 각자의 LSP 연결 방식을 써야 합니다.

## 내 워크플로우에서의 위치
Serena가 여러 언어에서 심볼 단위 탐색·편집을 제공하는 범용 도구라면, pyright-lsp는 Python 한 언어에 집중한 공식 연결입니다. Python 백엔드(FastAPI) 비중이 큰 프로젝트에서는 가볍게 켜두기 좋고, 코드베이스가 커져 다언어 심볼 탐색이 필요해지면 Serena와 겹치는 부분을 비교하면 됩니다. Superpowers 구현·검증 단계의 1차 진단으로 위치가 자연스럽습니다.

## 장점
- Anthropic 공식 플러그인이라 설치와 유지가 단순하다.
- 편집 직후 진단으로 타입 실수를 같은 턴에 고칠 수 있다.
- 정의·참조 찾기가 텍스트 검색보다 정확해 탐색 토큰이 줄어든다.

## 단점
- 언어 서버 바이너리를 따로 설치해야 하고, 빠뜨리면 조용히 실패한다.
- Python 전용이다. TypeScript 쪽은 typescript-lsp를 따로 켜야 한다.
- 프로젝트 타입 설정이 부실하면 진단 품질도 그만큼 떨어진다.

## 한 줄 기억법
**pyright-lsp = Claude Code에 Pyright를 연결해 편집 직후 타입 진단을 받는 공식 플러그인, 바이너리 설치를 잊지 말 것**
