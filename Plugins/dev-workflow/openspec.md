---
type: plugin
name: OpenSpec
status: candidate
category: dev-workflow
subcategory: specification
tasks: [변경 스펙, delta spec, 기존 시스템 수정, 스펙 아카이브]
platforms: [claude-code, codex, cursor, gemini-cli, github-copilot, generic]
tested_on: []
risk: low
cost: low
overlap_with: [Spec-Kit]
last_verified: 2026-12-21
github: https://github.com/Fission-AI/OpenSpec
source: https://github.com/Fission-AI/OpenSpec
install_path:
---

# OpenSpec

## 분류
**플러그인/프레임워크**입니다. Fission AI가 만든 스펙 주도 개발 도구로, 기존 시스템에 변경을 가할 때의 스펙 관리에 초점이 있습니다.

## GitHub
- https://github.com/Fission-AI/OpenSpec

## 쉽게 말하면
시스템 전체 스펙을 매번 다시 쓰는 대신, **"무엇이 어떻게 바뀌는지"만 delta(차이)로 기록**하는 스펙 관리 도구입니다.

현재 동작의 진실은 `openspec/specs/`에 있고, 새 변경은 `openspec/changes/`에 제안서로 작성합니다. 변경이 완료되면 아카이브 과정에서 `ADDED`/`MODIFIED`/`REMOVED` 델타가 현재 스펙에 병합되어, 스펙이 항상 최신 상태를 유지합니다.

## 왜 필요한가
- 처음 개발할 때는 전체 스펙이 필요하지만, 운영 중인 시스템의 수정은 대부분 작은 변경입니다. 전체 스펙을 다시 쓰는 것은 과합니다.
- 변경 이력이 델타로 남으면 "언제 무엇이 왜 바뀌었는지"를 추적할 수 있습니다.
- 에이전트에게 현재 스펙과 변경 제안만 주면 되므로, 맥락이 가벼워집니다.

## 어떻게 동작하는가
- `openspec/specs/`: 현재 시스템 동작의 단일 진실 원본입니다.
- `openspec/changes/`: 변경 제안 폴더입니다. 무엇을 왜 바꾸는지와 델타 스펙을 적습니다.
- 구현이 끝나면 아카이브를 실행해 델타를 현재 스펙에 병합합니다.
- 주요 코딩 에이전트들과 연동되는 슬래시 명령을 제공합니다.

## 언제 쓰면 좋은가
- 초기 개발이 끝나고 기능 추가·수정이 반복되는 장기 운영 프로젝트
- 변경 단위가 작고 잦아서 전체 스펙 절차가 무겁게 느껴질 때
- 스펙이 실제 코드와 어긋나기 시작했을 때, 현재 상태를 다시 단일 원본으로 모으고 싶을 때

## 언제 조심해야 하는가
- **채택이 확정된 도구가 아닙니다.** 후보로 기록해둔 상태이며, 실제 도입 여부는 프로젝트 상황에 따라 결정합니다.
- Spec Kit과 OpenSpec이 같은 스펙을 동시에 관리하게 두면 안 됩니다. 진실 원본이 둘로 갈라지는 순간 둘 다 못 믿게 됩니다.
- 짧은 프로젝트나 변경이 드문 프로젝트에서는 Spec Kit만으로 충분하고, 도구 추가가 오히려 관리 비용이 됩니다.
- 아카이브를 빼먹으면 현재 스펙이 낡습니다. 절차를 지키는 습관이 전제입니다.

## 내 워크플로우에서의 위치
이전에 논의한 하이브리드 안의 후보입니다. 초기 전체 개발은 Spec Kit으로 하고, 이후 추가·수정은 OpenSpec의 델타 방식으로 전환하는 그림입니다. 전환 시에는 핵심 동작을 OpenSpec 스펙으로 옮기고 Spec Kit 기능 스펙은 아카이브하며, 헌법(constitution)·ADR·계약은 유지합니다. 현재 동작의 진실 원본은 OpenSpec 하나로 두고, Superpowers는 여전히 설계하지 않고 구현만 담당합니다. 이 전환 자체는 아직 결정되지 않았습니다.

## 장점
- 작은 변경에 맞는 가벼운 스펙 절차를 제공한다.
- 변경 이력이 델타로 남아 추적이 쉽다.
- 현재 스펙이 항상 최신으로 유지되는 구조다.

## 단점
- Spec Kit과 병행하면 진실 원본이 갈라질 위험이 있다.
- 아카이브 절차를 지키지 않으면 스펙이 낡는다.
- 프로젝트 규모가 작으면 도구 자체가 과하다.

## 다른 도구와의 관계
- Spec Kit: 초기 전체 개발·표준화에 강한 쪽이 Spec Kit, 이후 변경 관리에 강한 쪽이 OpenSpec입니다. 대체 관계가 아니라 시기별 역할 분담 후보입니다.
- Superpowers: 어느 쪽 스펙을 쓰든 구현·검증 전용이라는 역할은 변하지 않습니다.

## 한 줄 기억법
**OpenSpec = 전체 스펙이 아니라 변경분(delta)만 기록해 현재 스펙을 최신으로 유지하는 도구**
