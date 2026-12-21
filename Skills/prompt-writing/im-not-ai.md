---
type: skill
name: im-not-ai
status: candidate
category: prompt-writing
tasks: [한국어 윤문, AI 티 제거, 번역투 교정, 보고서 다듬기, 커밋 메시지]
platforms: [claude, claude-code, chatgpt, codex, gemini-cli, github-copilot, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [fluent-korean]
last_verified: 2026-12-21
github: https://github.com/epoko77-ai/im-not-ai
source: https://github.com/epoko77-ai/im-not-ai
install_path: 
---

# im-not-ai

## 분류
**스킬**입니다. 일부 환경에서는 플러그인 마켓플레이스로 설치하지만, 본체는 한국어 글을 자연스럽게 윤문하는 Agent Skill 묶음입니다.

## GitHub
- https://github.com/epoko77-ai/im-not-ai

## 쉽게 말하면
im-not-ai는 AI가 쓴 한국어에서 **번역투와 기계적인 문장 습관**을 줄여 자연스러운 한국어로 바꿔주는 스킬입니다.

내용, 숫자, 고유명사, 인용은 바꾸지 않고 문체와 리듬, 표현만 다듬는 것을 목표로 합니다.

## 왜 필요한가
AI 한국어 글은 문법은 맞아도 영어 문장을 번역한 것처럼 느껴지는 경우가 많습니다. 예를 들면 과한 수동태, 기계적인 나열, 뻔한 연결어, 지나친 불릿과 이모지가 반복됩니다.

im-not-ai는 이런 패턴을 분류해서 찾아내고, 글의 심각도에 따라 가볍게 또는 강하게 윤문합니다.

## 어떻게 동작하는가
1. 입력 글을 검사해 AI 티 패턴을 찾는다.
2. 글 상태에 따라 light, standard, heavy 경로를 고른다.
3. 사실과 숫자는 유지한 채 문장과 표현을 고친다.
4. 필요하면 다시 검사하거나 재윤문한다.

## 언제 쓰면 좋은가
- AI가 쓴 보고서, 제안서, 블로그 글을 다듬을 때
- 한국어 문장이 번역투처럼 느껴질 때
- 커밋 메시지나 문서 표현을 자연스럽게 만들 때
- 내용 변경 없이 문체만 고치고 싶을 때

## 언제 조심해야 하는가
- 법률 문구, 학술 용어, 직접 인용처럼 원문 유지가 중요한 경우
- 글쓴이의 개성 있는 문체를 그대로 살려야 하는 경우
- 윤문 결과를 사람이 최종 확인하지 않을 때

## fluent-korean과의 차이
fluent-korean은 Claude Code가 처음부터 자연스러운 한국어로 답하게 만드는 출력 스타일에 가깝습니다. im-not-ai는 이미 작성된 글을 검사하고 윤문하는 후처리 스킬에 가깝습니다.

## 장점
- 한국어 특화 패턴을 다룬다.
- 사실 유지 원칙이 분명하다.
- 여러 AI 도구에서 사용할 수 있다.

## 단점
- 긴 글은 토큰 비용이 커질 수 있다.
- 윤문 후 의미가 미묘하게 바뀌지 않았는지 확인해야 한다.
- 모든 문체를 자연스럽게 만드는 만능 도구는 아니다.

## 한 줄 기억법
**im-not-ai = AI 한국어 글의 번역투를 줄이는 윤문 스킬**
