---
type: plugin
name: HyperFrames
status: candidate
category: design-ui
subcategory: video-framework
tasks: [영상 제작, 모션 그래픽, 자막, HTML 영상 렌더링]
platforms: [claude-code, codex, cursor, gemini-cli, generic]
tested_on: []
risk: medium
cost: medium
overlap_with: [gstack]
last_verified: 2026-12-23
github: https://github.com/heygen-com/hyperframes
source: https://github.com/heygen-com/hyperframes
install_path:
---

# HyperFrames

## 분류
**플러그인(프레임워크+스킬)**입니다. HeyGen이 공개한 오픈소스 영상 제작 프레임워크로, HTML을 쓰면 MP4 영상이 렌더링됩니다. Apache-2.0 라이선스, 에이전트용 스킬 9~10개를 함께 제공합니다.

## GitHub
- https://github.com/heygen-com/hyperframes

## 쉽게 말하면
영상 편집 타임라인 대신 HTML/CSS/JS로 장면을 만들고, 헤드리스 Chrome이 프레임마다 렌더링해 FFmpeg로 MP4를 만듭니다. 에이전트에게 "제품 소개 영상 만들어줘"라고 하면 스킬이 제작 절차를 안내합니다.

## 왜 필요한가
- 발표·데모 영상을 코드로 만들어 수정이 쉬운 형태로 유지할 때
- 자막, 모션 그래픽, 차트 애니메이션을 반복 제작할 때

## 어떻게 동작하는가
- 설치: `npx skills add heygen-com/hyperframes`로 스킬을 넣고, CLI로 미리보기·렌더링합니다. Node.js 22+와 FFmpeg가 필요합니다.
- 결정적 렌더링이라 같은 입력이면 같은 영상이 나옵니다. 한 줄만 고쳐 다시 뽑을 수 있습니다.

## 언제 쓰면 좋은가
- 제품 데모, 발표용 모션 그래픽, 자막 영상 제작
- Remotion 대안으로 React 없이 HTML만으로 영상을 만들 때

## 언제 조심해야 하는가
- 스킬이 여러 개라 전부 설치하면 컨텍스트 부담이 큽니다. 핵심 세트만 설치하는 편이 낫습니다.
- 클라우드 렌더링·미디어 생성은 HeyGen 크레딧 과금이 붙을 수 있습니다.

## 내 워크플로우에서의 위치
디자인/UI 후보 중 영상 제작 칸입니다. 일상 개발 워크플로와는 분리해, 영상 만들 때만 켜는 도구로 두는 것이 맞습니다.

## 장점
- HTML 기반이라 에이전트와 궁합이 좋고 수정이 쉽다.
- Apache-2.0 오픈소스, 결정적 렌더링.

## 단점
- Node·FFmpeg 환경이 필요하다.
- 스킬 수가 많아 선별 설치가 필요하다.

## 한 줄 기억법
**HyperFrames = HTML을 쓰면 MP4가 되는 에이전트용 영상 제작 프레임워크 후보**
