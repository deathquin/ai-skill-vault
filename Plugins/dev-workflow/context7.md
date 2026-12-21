---
type: plugin
name: Context7
status: candidate
category: dev-workflow
subcategory: library-docs-mcp
tasks: [라이브러리 문서, API 확인, 환각 방지, 최신 문서 조회]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: low
cost: low
overlap_with: []
last_verified: 2026-12-21
github: https://github.com/upstash/context7
source: https://github.com/upstash/context7
install_path: 
---

# Context7

## 분류
**플러그인/MCP 서버**입니다. Upstash가 만든 도구로, GitHub 스타 약 6.5만 개 수준으로 코딩 에이전트용 MCP 중 가장 널리 쓰이는 축에 속합니다.

## GitHub
- https://github.com/upstash/context7

## 쉽게 말하면
Context7은 AI가 라이브러리를 쓸 때 **기억에 의존하지 않고 최신 공식 문서를 그때그때 찾아 읽게** 해주는 도구입니다.

모델의 학습 데이터에는 옛날 버전 API가 섞여 있어서, 존재하지 않는 함수나 바뀐 옵션을 그럴듯하게 지어내는 일이 잦습니다. Context7은 라이브러리 이름과 버전을 확인해 해당 버전의 문서와 코드 예시를 컨텍스트에 넣어줍니다.

## 왜 필요한가
- 프레임워크·라이브러리는 버전마다 API가 바뀝니다. 모델 기억만으로는 어느 버전 기준인지 알 수 없습니다.
- 잘못된 API로 쓴 코드는 빌드·테스트에서야 드러나서, 고치는 데 토큰과 시간이 더 듭니다.
- 문서를 사람이 복사해 붙여넣는 수고를 없앱니다.

## 어떻게 동작하는가
- 원격 MCP 서버(`https://mcp.context7.com/mcp`)로 연결하는 방식이 기본입니다.
- 에이전트가 라이브러리를 식별(resolve)한 뒤, 필요한 주제의 문서를 조회해 컨텍스트에 넣습니다.
- API 키 발급을 권장합니다. 키가 있으면 호출 한도가 늘어납니다.

## 언제 쓰면 좋은가
- 자주 업데이트되는 프레임워크·SDK로 개발할 때
- AI가 자꾸 옛날 API나 없는 옵션을 쓸 때
- 새 라이브러리를 처음 도입해 사용법을 확인할 때

## 언제 조심해야 하는가
- 사내 라이브러리나 비공개 문서는 Context7에 없습니다. 그 경우는 프로젝트 내 문서가 기준입니다.
- 문서 조회 결과가 길면 토큰을 씁니다. 필요한 주제만 좁혀서 조회하게 해야 합니다.
- 원격 서버 방식이라 회사망·보안 정책상 외부 연결이 막힌 환경에서는 쓸 수 없습니다.

## 내 워크플로우에서의 위치
Spec Kit이 설계를 정하고 Superpowers가 구현할 때, 구현 단계에서 라이브러리 API를 확인할 때 쓰는 보조 도구입니다. 설계 결정을 바꾸는 도구가 아니라 사실 확인용이라 기존 구조와 충돌이 적고, 가장 먼저 추가해볼 만한 후보입니다.

## 장점
- 환각 API와 구버전 코드 작성을 줄인다.
- 설치가 가볍고 대부분의 코딩 에이전트에서 쓸 수 있다.
- 버전 지정이 가능해 프로젝트의 실제 버전에 맞출 수 있다.

## 단점
- 외부 서비스 의존이라 오프라인·폐쇄망에서는 못 쓴다.
- 문서 품질은 원본 라이브러리 문서 수준에 좌우된다.
- 무분별하게 조회하면 컨텍스트가 길어져 토큰 비용이 는다.

## 한 줄 기억법
**Context7 = AI가 기억 대신 최신 라이브러리 문서를 읽고 코딩하게 하는 도구**
