---
type: skill
name: prompt-master
status: candidate
category: prompt-writing
tasks: [프롬프트 작성, 프롬프트 개선, AI 도구별 지시문, 이미지 프롬프트, 코딩 프롬프트]
platforms: [claude, claude-code, chatgpt, gemini, codex, cursor, generic]
tested_on: []
risk: low
cost: low
overlap_with: []
last_verified: 2026-12-21
github: https://github.com/nidhinjs/prompt-master
source: https://github.com/nidhinjs/prompt-master
install_path: 
---

# prompt-master

## 분류
**스킬**입니다. Claude에서 다른 AI 도구에 넣을 프롬프트를 작성·개선해주는 Agent Skill입니다.

## GitHub
- https://github.com/nidhinjs/prompt-master

## 쉽게 말하면
prompt-master는 **AI에게 시킬 말을 대신 잘 써주는 스킬**입니다.

막연한 요청을 ChatGPT, Claude, Gemini, Cursor, Midjourney 같은 대상 도구에 맞는 프롬프트로 바꿔줍니다. 목적, 입력, 출력 형식, 제약, 성공 기준을 정리해 한 번에 복사해 쓸 수 있는 형태로 제공합니다.

## 왜 필요한가
같은 요청이라도 AI 도구마다 잘 먹는 지시 방식이 다릅니다. 코딩 에이전트에게는 파일 범위와 검증 명령이 중요하고, 이미지 AI에게는 스타일과 구도 표현이 중요합니다.

prompt-master는 대상 도구를 먼저 확인하고, 그 도구에 맞는 프롬프트 구조를 고르는 데 목적이 있습니다.

## 어떻게 동작하는가
1. 어떤 AI 도구에 넣을 프롬프트인지 확인한다.
2. 작업, 입력, 출력, 제약, 맥락, 성공 기준을 뽑아낸다.
3. 부족한 정보는 최대 몇 개만 질문한다.
4. 도구별 형식에 맞춰 프롬프트를 작성한다.
5. 복사 가능한 프롬프트와 짧은 전략 설명을 제공한다.

## 언제 쓰면 좋은가
- 다른 AI에게 맡길 지시문을 만들 때
- 코딩 에이전트용 작업 지시를 다듬을 때
- 이미지·영상 생성 프롬프트를 만들 때
- 프롬프트를 여러 번 고치는 시간을 줄이고 싶을 때

## 언제 조심해야 하는가
- 이미 요구사항이 명확해서 바로 실행하면 되는 경우
- 프롬프트가 길어져 오히려 핵심이 흐려지는 경우
- 대상 도구의 최신 기능을 확인하지 않고 오래된 형식을 쓰는 경우

## 장점
- 막연한 요청을 실행 가능한 지시로 바꾼다.
- 도구별 프롬프트 차이를 반영한다.
- 복사해서 바로 쓸 수 있는 결과를 준다.

## 단점
- 간단한 요청에는 과할 수 있다.
- 좋은 프롬프트가 좋은 결과를 보장하지는 않는다.
- 스킬 내용이 길면 토큰 사용량이 늘 수 있다.

## 한 줄 기억법
**prompt-master = 다른 AI에게 시킬 말을 도구별로 다듬어주는 스킬**
