---
type: skill
name: Anatomy
status: candidate
category: docs-diagram
tasks: [개념 설명 그림, 아이소메트릭 일러스트, SVG 다이어그램, 기술 문서 시각화]
platforms: [claude-code, codex, generic]
tested_on: []
risk: low
cost: medium
overlap_with: [Archify, hairline]
last_verified: 2026-12-23
github: https://github.com/wheresryan22/anatomy
source: https://github.com/wheresryan22/anatomy
install_path:
---

# Anatomy

## 분류
**스킬**입니다. 기술 개념을 실제 작동하는 물체로 발명해 인터랙티브 아이소메트릭 일러스트(SVG, WebGL, 3D)로 그려주는 에이전트 스킬입니다. MIT 라이선스.

## GitHub
- https://github.com/wheresryan22/anatomy

## 쉽게 말하면
"토큰 버킷 레이트 리미터를 설명해줘"라고 하면, 개념의 동작 자체가 되는 기계 장치를 발명해서 작은 부품들이 움직이는 그림으로 보여줍니다. 캐시 키는 핀 텀블러 자물쇠처럼요.

## 왜 필요한가
- 발표 자료나 문서에서 복잡한 개념을 한 장으로 설명할 때
- 아키텍처·시스템 동작을 시각적으로 보여줘야 할 때

## 어떻게 동작하는가
- 설치: `npx skills add wheresryan22/anatomy -g`. Node.js 내장 모듈만 쓰고 API 키가 필요 없습니다.
- 수치 수집 → 물체 발명 → 부품 목록 → 지오메트리 생성 → 검증의 고정 절차를 따릅니다.

## 언제 쓰면 좋은가
- 기술 발표, 블로그, 문서의 개념 설명 그림
- 시스템 동작 원리를 보여주는 인터랙티브 도해

## 언제 조심해야 하는가
- 차트 라이브러리가 아닙니다. 데이터 플롯 용도는 아닙니다.
- 그림 한 장 생성에 토큰이 꽤 듭니다. 핵심 개념에만 쓰는 편이 낫습니다.

## 내 워크플로우에서의 위치
문서·다이어그램 후보입니다. Archify가 구조 다이어그램이라면 Anatomy는 개념 설명 일러스트 쪽입니다.

## 장점
- 개념을 물체로 바꾸는 발상이 설명력을 높인다.
- 의존성 없음, MIT 무료.

## 단점
- 생성 비용이 크고, 데이터 차트에는 안 맞는다.

## 한 줄 기억법
**Anatomy = 기술 개념을 작동하는 기계 그림으로 바꿔주는 설명 일러스트 스킬 후보**
