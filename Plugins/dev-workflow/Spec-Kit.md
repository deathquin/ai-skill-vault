---
type: plugin
name: Spec Kit
status: adopted
category: dev-workflow
subcategory: specification
tasks: [스펙, 설계, 아키텍처, 태스크 분해]
platforms: [claude-code, codex, gemini-cli, github-copilot, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [Superpowers]
last_verified: 2026-12-21
github: https://github.com/github/spec-kit
source: https://github.com/github/spec-kit
install_path: 
---

# Spec Kit

## GitHub
- https://github.com/github/spec-kit

## 쉽게 말하면
Spec Kit은 AI에게 바로 코딩부터 시키지 않고, 먼저 **무엇을 만들지 문서로 확정하게 만드는 도구**입니다.

건축으로 비유하면 설계도면을 그리는 단계입니다. 방이 몇 개인지, 문은 어디에 둘지, 배관은 어떻게 연결할지를 먼저 정하고 그 다음에 공사를 시작합니다.

## 왜 필요한가
AI는 지시가 모호하면 그럴듯하게 추측해서 코드를 만듭니다. 처음에는 빨라 보이지만, 나중에 방향이 틀렸다는 걸 알게 되면 수정 비용이 커집니다.

Spec Kit은 요구사항, 설계, 태스크를 문서로 남겨서:
- 내가 원하는 것과 AI가 이해한 것을 맞출 수 있고
- 중간에 대화가 끊겨도 문서만 보고 이어갈 수 있고
- 여러 에이전트가 같은 기준을 보고 일할 수 있게 합니다.

## 어떻게 동작하는가
대략 이런 흐름입니다.

1. **Constitution**: 프로젝트의 원칙과 금지사항을 정한다.
2. **Specify**: 무엇을 만들지, 왜 필요한지 적는다.
3. **Clarify**: 모호한 부분을 질문으로 확정한다.
4. **Plan**: 기술 구조와 구현 방식을 설계한다.
5. **Tasks**: 실제 작업 단위로 쪼갠다.
6. **Analyze**: 스펙·계획·태스크가 서로 어긋나지 않는지 검사한다.
7. **Implement**: 확정된 문서를 기준으로 구현한다.

## 내 워크플로우에서의 위치
내 구조에서는 Spec Kit이 **설계의 단일 진실 원본**입니다.

- 강한 모델로 스펙과 아키텍처를 만든다.
- Superpowers는 이 문서를 보고 구현만 한다.
- 구현 중 설계 변경이 필요하면 임의로 바꾸지 않고 멈춰서 보고한다.

## 언제 쓰면 좋은가
- 새 기능을 만들 때
- API, DB, 모듈 경계처럼 나중에 바꾸기 비싼 결정을 할 때
- 여러 에이전트에게 나눠 맡길 때
- 요구사항이 복잡해서 말로만 설명하면 오해가 생길 때

## 언제 과한가
- 오타 수정, 문구 변경, 작은 버그 수정
- 이미 방향이 명확하고 변경 범위가 아주 작을 때

## 장점
- AI의 추측을 줄인다.
- 설계 결정이 문서로 남는다.
- 작업 인수인계와 재시작이 쉽다.

## 단점
- 작은 작업에도 쓰면 문서 작업이 실제 개발보다 길어질 수 있다.
- 스펙을 너무 자세히 쓰면 유지보수 부담이 생긴다.
- 문서와 코드가 어긋나면 오히려 혼란이 커진다.

## 한 줄 기억법
**Spec Kit = 코딩 전에 설계도를 확정하는 도구**
