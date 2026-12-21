---
type: plugin
name: hairline
status: candidate
category: design-ui
subcategory: ui-library
tasks: [인터랙티브 일러스트, 랜딩 페이지 장식, React 컴포넌트, SVG 라인 아트]
platforms: [generic]
tested_on: []
risk: low
cost: low
overlap_with: [21st.dev MCP, Hallmark, Astryx]
last_verified: 2026-12-21
github: https://github.com/lucasmarkes/hairline
source: https://github.com/lucasmarkes/hairline
install_path: 
---

# hairline

## 분류
엄밀히는 **UI 라이브러리**입니다. 스킬이나 플러그인이 본체는 아니지만, 이 Vault에서는 외부 도구로 분류해 `Plugins`에 둡니다. 저장소에는 새 그림을 만들거나 기존 SVG를 hairline 스타일로 바꾸는 코딩 에이전트용 스킬도 함께 들어 있습니다.

## GitHub
- https://github.com/lucasmarkes/hairline

## 쉽게 말하면
hairline은 마우스 움직임에 반응하는 **얇은 선 그림 컴포넌트 모음**입니다.

카드, 지형, 키보드, 금고 다이얼 같은 아이소메트릭 라인 일러스트가 포인터 위치에 따라 움직입니다. 정적인 이미지보다 생동감 있고, 일반적인 애니메이션 라이브러리보다 가벼운 인상을 줄 수 있습니다.

## 왜 필요한가
랜딩 페이지나 제품 소개 화면에서 장식 요소가 너무 흔하면 브랜드 인상이 약해집니다. hairline은 일관된 선 스타일과 인터랙션으로 화면에 개성을 줄 수 있습니다.

## 어떻게 쓰는가
React에서는 컴포넌트로 가져오고, React가 아닌 환경에서는 DOM 요소에 그리는 함수 형태로 사용할 수 있습니다. npm 패키지나 shadcn 방식으로 설치할 수 있습니다.

## 언제 쓰면 좋은가
- 랜딩 페이지 히어로 영역
- 제품 기능 소개 카드
- 대시보드나 개발자 도구 소개 화면
- 정적 일러스트보다 인터랙티브한 장식이 필요할 때

## 언제 조심해야 하는가
- 업무용 관리자 화면처럼 장식보다 정보 밀도가 중요한 경우
- 아직 1.0 이전 버전이라 API 변경 가능성을 감안해야 하는 경우
- 모바일 터치 환경에서 포인터 반응이 약할 수 있는 경우

## 장점
- 가볍고 의존성이 적다.
- React와 일반 DOM 모두에서 쓸 수 있다.
- 부속 스킬로 새 figure를 만들 수 있다.

## 단점
- 모든 서비스 분위기에 맞지는 않는다.
- 장식 요소라 핵심 기능 개발과는 직접 관련이 적다.
- 버전 고정과 업데이트 확인이 필요하다.

## 한 줄 기억법
**hairline = 마우스에 반응하는 얇은 선 일러스트 라이브러리**
