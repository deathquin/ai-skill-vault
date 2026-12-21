---
type: plugin
name: fluent-korean
status: candidate
category: prompt-writing
subcategory: output-style
tasks: [한국어 응답, 출력 스타일, Claude Code 한국어, 문장 교정]
platforms: [claude-code]
tested_on: []
risk: low
cost: low
overlap_with: [im-not-ai]
last_verified: 2026-12-21
github: https://github.com/snflkd/fluent-korean
source: https://github.com/snflkd/fluent-korean
install_path: 
---

# fluent-korean

## 분류
**플러그인**입니다. Claude Code의 출력 스타일을 바꿔 한국어를 더 명확하고 자연스럽게 쓰게 하는 output-style 플러그인입니다.

## GitHub
- https://github.com/snflkd/fluent-korean

## 쉽게 말하면
fluent-korean은 Claude Code가 답변할 때 **조사와 어미를 갖춘 자연스러운 한국어 문장**을 쓰게 도와주는 플러그인입니다.

AI 코딩 도구는 짧고 전보문 같은 한국어로 답하거나, 영어식 표현을 섞는 경우가 있습니다. 이 플러그인은 그런 응답 습관을 줄이는 데 목적이 있습니다.

## 왜 필요한가
개발 설명은 정확성도 중요하지만 읽기 쉬워야 합니다. 한국어 문장이 어색하면 기술 내용을 이해하는 데 추가 피로가 생깁니다.

fluent-korean은 코딩 지침을 유지하는 버전과, 코딩 지침 없이 한국어 스타일만 적용하는 버전을 제공합니다.

## 어떻게 동작하는가
1. Claude Code 플러그인으로 설치한다.
2. 원하는 출력 스타일을 선택한다.
3. 이후 응답에서 한국어 문장 규칙을 따른다.

## 언제 쓰면 좋은가
- Claude Code 답변 한국어가 어색할 때
- 긴 개발 설명을 한국어로 읽고 싶을 때
- 팀 문서나 보고서 초안의 기본 문체를 맞추고 싶을 때

## 언제 조심해야 하는가
- Claude Code가 아닌 다른 AI 도구에서 쓰려는 경우
- 긴 세션이나 지시가 많은 상황에서 스타일이 약해질 수 있는 경우
- 서브에이전트 응답까지 항상 같은 스타일이 보장되지는 않는 경우

## im-not-ai와의 차이
fluent-korean은 처음부터 자연스럽게 말하게 하는 출력 스타일입니다. im-not-ai는 이미 쓴 글을 검사하고 윤문하는 후처리 스킬입니다.

## 장점
- 설치가 단순하다.
- 한국어 응답 가독성을 높일 수 있다.
- 코딩 지침 유지 여부를 고를 수 있다.

## 단점
- Claude Code 중심이라 범용성이 낮다.
- 모델과 세션 상태에 따라 효과가 달라질 수 있다.
- 문체만 바꿀 뿐 사실 정확성을 보장하지 않는다.

## 한 줄 기억법
**fluent-korean = Claude Code가 자연스러운 한국어로 답하게 하는 출력 스타일 플러그인**
