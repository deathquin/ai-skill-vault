---
type: skill
name: Anthropic Document Skills
status: candidate
category: docs-diagram
tasks: [PPT 제작, 문서 생성, 스프레드시트, PDF 처리, 보고서 변환]
platforms: [claude, claude-code]
tested_on: []
risk: low
cost: medium
overlap_with: [MarkItDown, Archify]
last_verified: 2026-12-21
github: https://github.com/anthropics/skills
source: https://github.com/anthropics/skills
install_path: 
---

# Anthropic Document Skills

## 분류
**스킬 모음**입니다. Anthropic 공식 스킬 저장소(`anthropics/skills`, 스타 약 19만 개 수준)에 들어 있는 문서 제작 스킬들(pptx, docx, xlsx, pdf 등)을 한 항목으로 묶었습니다. 스킬마다 라이선스가 다를 수 있어 사용 전 확인이 필요합니다.

## GitHub
- https://github.com/anthropics/skills

## 쉽게 말하면
Anthropic Document Skills는 AI가 **PPT, Word, Excel, PDF 파일을 실제로 만들어내는** 공식 스킬들입니다.

텍스트로 슬라이드 내용을 적어주는 수준이 아니라, 발표 자료 파일 자체를 생성하고 기존 파일을 수정할 수 있습니다. 짧은 보고서를 워크플로우와 화면(UI/UX) 중심으로 그려 PPT로 만드는 작업에 직접 연결됩니다.

## 왜 필요한가
- 보고서 내용을 슬라이드로 옮기는 수작업이 큽니다. 구조화와 파일 생성을 에이전트가 맡으면 사람은 내용 검토에 집중할 수 있습니다.
- 표·차트가 들어간 스프레드시트나 정형 문서를 반복 생성할 때 일관성이 유지됩니다.
- 공식 스킬이라 파일 형식 처리의 완성도가 높습니다.

## 어떻게 동작하는가
- pptx 스킬: 슬라이드 생성·편집, 레이아웃과 도형 배치
- docx 스킬: Word 문서 생성·편집
- xlsx 스킬: 스프레드시트 생성, 수식과 서식 처리
- pdf 스킬: PDF 읽기·병합·분할·양식 처리 등

각 스킬은 해당 파일 형식을 다루는 절차와 스크립트를 포함합니다.

## 언제 쓰면 좋은가
- 보고서·기획 내용을 PPT로 만들 때
- 정형화된 문서나 표를 반복 생성할 때
- 기존 오피스 파일을 프로그램적으로 수정해야 할 때

## 언제 조심해야 하는가
- 스킬별 라이선스가 다를 수 있습니다. 상업적 사용 전 확인하세요.
- 디자인 완성도는 별도 문제입니다. 내용 구조는 잡아주지만, 보기 좋은 슬라이드는 디자인 스킬(design-ui 카테고리)과 함께 써야 합니다.
- Claude 계열 환경 중심입니다.

## 내 워크플로우에서의 위치
MarkItDown이 문서를 Markdown으로 "읽어들이는" 도구라면, 이 스킬들은 문서를 "만들어내는" 쪽입니다. Archify가 다이어그램을 그린다면, 이쪽은 그 그림이 들어갈 발표 자료 틀을 만듭니다. 보고서 → PPT 작업에서는 셋이 순서대로 이어질 수 있습니다.

## 장점
- Anthropic 공식이라 형식 처리 완성도가 높다.
- PPT·Word·Excel·PDF를 한 모음에서 다룬다.
- 파일 생성까지 에이전트 안에서 끝난다.

## 단점
- 스킬별 라이선스 확인이 필요하다.
- 디자인 품질은 별도 스킬이 필요하다.
- Claude 환경에 묶여 있다.

## 한 줄 기억법
**Anthropic Document Skills = AI가 PPT·문서·표 파일을 실제로 만들어내는 공식 스킬 모음**
