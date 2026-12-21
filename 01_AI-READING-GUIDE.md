---
type: ai-guide
updated: 2026-12-21
---

# AI Reading Guide

AI는 이 Vault를 사용할 때 아래 순서로 읽는다.

1. `00_Index.md`를 읽어 전체 구조와 선택 규칙을 확인한다.
2. `registry.json`에서 후보를 빠르게 찾는다. 작업 성격에 맞는 `category`(`dev-workflow`, `design-ui`, `prompt-writing`, `docs-diagram`, `security`, `context-cost`, `data-db`, `research-web`)로 먼저 좁히면 후보를 줄일 수 있다.
3. 관련 `Skills/<category>/`, `Plugins/<category>/`, `Workflows/` 노트의 frontmatter를 먼저 본다.
4. 현재 사용 중인 플랫폼(ChatGPT, Claude, Gemini, Codex 등)과 `platforms`가 맞는 항목을 먼저 본다. `generic`은 플랫폼 공통으로 쓸 수 있는 항목이다.
5. `status: adopted`를 우선하고, `candidate`는 사용자가 승인했거나 실험 목적일 때만 사용한다.
6. 후보가 겹치면 `overlap_with`, `risk`, `cost`, `last_verified`를 비교한다.
7. 본문의 쉬운 설명은 사람이 이해하기 위한 것이며, AI 선택 판단은 frontmatter와 "언제 쓰는가/쓰지 않는가"를 우선한다.
8. 실제 실행 파일이 필요하면 노트의 `install_path` 또는 `github`를 확인한다. 경로가 비어 있으면 임의로 설치하지 말고 사용자에게 확인한다.

## 사용자에게 보고할 형식

- 선택한 스킬/플러그인:
- 선택 이유:
- 쓰지 않은 대안과 이유:
- 필요한 설치/설정:
