---
type: plugin
name: MarkItDown
status: candidate
category: docs-diagram
subcategory: document-conversion
tasks: [문서 변환, PDF Markdown, Word 변환, Excel 변환, RAG 전처리]
platforms: [generic]
tested_on: []
risk: medium
cost: low
overlap_with: []
last_verified: 2026-12-21
github: https://github.com/microsoft/markitdown
source: https://github.com/microsoft/markitdown
install_path: 
---

# MarkItDown

## 분류
**플러그인/도구**입니다. 스킬이 아니라 Microsoft가 만든 Python 문서 변환 도구입니다. MCP 서버 형태로 연결할 수도 있습니다.

## GitHub
- https://github.com/microsoft/markitdown

## 쉽게 말하면
MarkItDown은 PDF, Word, Excel, PowerPoint 같은 파일을 **AI가 읽기 좋은 Markdown 텍스트**로 바꿔주는 도구입니다.

문서를 그대로 AI에게 던지는 대신, 제목과 표 구조를 어느 정도 살린 텍스트로 변환해 분석이나 요약에 쓰기 쉽게 만듭니다.

## 왜 필요한가
업무 문서는 대부분 PDF나 Office 파일 형태입니다. AI가 이런 파일을 직접 읽으면 구조가 깨지거나 비용이 커질 수 있습니다.

MarkItDown은 문서를 Markdown으로 바꿔 RAG, 요약, 검색, 보고서 분석의 입력으로 쓰기 좋게 합니다.

## 어떻게 동작하는가
1. 파일 경로를 입력한다.
2. 형식에 맞는 변환기가 내용을 추출한다.
3. Markdown 텍스트로 출력한다.
4. 필요하면 OCR이나 이미지 설명 같은 플러그인을 붙인다.

## 언제 쓰면 좋은가
- PDF 보고서를 AI에게 분석시킬 때
- Word, Excel, PowerPoint 문서를 Markdown으로 정리할 때
- RAG 입력 문서를 전처리할 때
- Obsidian 노트로 문서를 옮길 때

## 언제 조심해야 하는가
- 원본 디자인을 그대로 보존해야 하는 경우
- 표나 수식이 복잡해 변환 품질 확인이 필요한 경우
- 신뢰할 수 없는 파일이나 URL을 변환할 때
- 이미지 설명, 음성 전사처럼 외부 서비스가 붙는 기능을 쓸 때

## 장점
- Microsoft 공식 오픈소스 도구다.
- 지원하는 파일 형식이 많다.
- Python 라이브러리와 CLI로 모두 쓸 수 있다.

## 단점
- 변환 결과가 항상 원본과 같지는 않다.
- 복잡한 표, 스캔 PDF, 수식은 별도 확인이 필요하다.
- 파일 접근 권한이 있는 프로세스로 실행되므로 입력 검증이 필요하다.

## 한 줄 기억법
**MarkItDown = 문서를 AI가 읽기 좋은 Markdown으로 바꾸는 도구**
