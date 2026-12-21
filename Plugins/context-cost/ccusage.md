---
type: plugin
name: ccusage
status: candidate
category: context-cost
subcategory: usage-measurement
tasks: [토큰 사용량 측정, 비용 분석, 캐시 비율 확인, 절감 효과 검증]
platforms: [claude-code, codex, gemini-cli, github-copilot, generic]
tested_on: []
risk: low
cost: low
overlap_with: [rtk, caveman, context-mode, Headroom, claude-mem]
last_verified: 2026-12-21
github: https://github.com/ccusage/ccusage
source: https://github.com/ccusage/ccusage
install_path:
---

# ccusage

## 분류
**플러그인/도구(CLI)**입니다. 토큰을 직접 줄여주는 도구가 아니라, 코딩 에이전트가 토큰을 얼마나 썼고 비용이 얼마인지 **측정**해주는 사용량 분석 도구입니다.

원래 `ryoppippi/ccusage`였던 프로젝트가 `ccusage/ccusage`로 이전됐습니다. 약 2만 스타, MIT 라이선스, 2026-12-09에 v20.1.3이 나오는 등 활발히 유지보수되고 있습니다(2026-12-21 확인).

## GitHub
- https://github.com/ccusage/ccusage

## 쉽게 말하면
전기 요금 고지서처럼, AI 코딩 에이전트가 날짜별·모델별로 토큰을 얼마나 썼는지 보여주는 도구입니다.

이 카테고리의 다른 도구들(RTK, caveman, context-mode, Headroom)이 "토큰을 아끼는" 도구라면, ccusage는 "정말 아껴졌는지 확인하는" 도구입니다. 절감 도구를 설치하기 전과 후에 ccusage로 재보면, 주장하는 절감률이 내 작업에서도 실제로 나오는지 검증할 수 있습니다.

## 왜 필요한가
토큰 절감 도구들은 60~99% 절감을 주장하지만, 실제 청구액은 프롬프트 캐시 효과 때문에 다르게 나오는 경우가 많습니다. 컨텍스트를 다시 쓰면 캐시 할인 구간이 깨져서 오히려 비싸질 수도 있습니다.

그래서 절감 도구를 도입할 때는 감이 아니라 측정으로 판단해야 합니다. ccusage는 캐시 생성(cache creation)과 캐시 읽기(cache read)를 나눠서 보여주기 때문에, 캐시가 잘 타고 있는지, 입력 토큰이 어디서 새는지 확인할 수 있습니다.

## 어떻게 동작하는가
- Claude Code, Codex, Gemini CLI, Copilot CLI 등 약 20개 코딩 에이전트의 로컬 로그를 읽어 분석한다.
- 일별·주별·월별·세션별·5시간 블록별 사용량 리포트를 낸다.
- 모델별 내역, 캐시 생성 vs 캐시 읽기 분리, 프로젝트별 그룹핑을 지원한다.
- JSON 출력이 있어서 스크립트나 기록용으로 쓰기 좋다.
- statusline 연동(베타)으로 터미널에서 현재 사용량을 바로 볼 수 있다.
- `npx ccusage@latest`로 바로 실행할 수 있고, API 키나 계정이 필요 없다. 사용량 데이터는 로컬에 남는다.

## 언제 쓰면 좋은가
- RTK·caveman·context-mode·Headroom 같은 절감 도구를 설치하기 전후로 효과를 비교할 때
- 구독 한도(5시간 블록)를 얼마나 쓰고 있는지 확인할 때
- 어떤 모델·프로젝트에서 토큰이 많이 나가는지 찾을 때
- 캐시 읽기가 입력의 몇 %를 차지하는지, 캐시가 깨지고 있지 않은지 점검할 때

## 언제 조심해야 하는가
- 달러 금액은 API 가격(LiteLLM 가격 정보) 기준 **추정치**입니다. 구독제에서는 실제 청구액이 아니라 "API로 썼다면 얼마"라는 환산 금액입니다.
- 디스크에 남아 있는 로그만 셉니다. Claude Code는 기본 30일 보관이라, 그 이전 사용량은 안 보입니다.
- 가격 정보를 네트워크로 가져옵니다. 오프라인이 필요하면 `--offline` 옵션을 씁니다.
- 하루 최대 1회 텔레메트리 핑(버전/OS/아키텍처/첫 명령/무작위 설치 ID)이 있습니다. 끄는 방법을 확인해두는 게 좋습니다.
- 한 대의 컴퓨터 기준입니다. 팀 전체 사용량을 합치는 기능은 없습니다.

## 장점
- 설치 부담이 거의 없다(npx 실행, 계정 불필요).
- 여러 에이전트(Claude Code, Codex, Gemini CLI 등)를 한 도구로 같이 볼 수 있다.
- 캐시 생성/읽기 분리 덕분에 절감 도구의 실제 효과를 검증하기 좋다.
- 데이터가 로컬에 남는다.

## 단점
- 스스로 토큰을 줄여주지는 않는다. 측정만 한다.
- 금액은 추정치라 실제 청구액과 다를 수 있다.
- 로그 보관 기간 밖의 과거 사용량은 볼 수 없다.

## 다른 도구와의 관계
- RTK·caveman·context-mode·Headroom: 겹치는 게 아니라 **보완 관계**입니다. 저쪽이 절감, ccusage가 검증입니다. 절감 도구는 한 번에 하나씩 넣고 ccusage로 전후를 재는 게 좋습니다.
- claude-mem: 저쪽은 세션 간 기억, ccusage는 사용량 측정이라 역할이 다릅니다.

## 한 줄 기억법
**ccusage = 토큰을 아끼는 도구가 아니라, 아껴졌는지 재는 저울**
