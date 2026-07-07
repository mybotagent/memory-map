# Memory Map

> **Single source of truth** for memory.md ↔ wiki lazy indexing
>
> Memory.md는 50% 이하로 유지. 모든 상세 정보는 위키(또는 이 repo)로 lazy fetch.

## Architecture

```
[memory.md:306 chars, 13.9%]
        │ 21 § facts
        ▼
[MEMORY_MAP.md — 이 파일]
        │ 위키 페이지 링크 (상세)
        ▼
[hermes-wiki repo: 75+ 페이지]
```

## 사용법

1. **memory.md는 모든 세션 시작 시 자동 로드** (1줄 = 1 fact)
2. **상세 필요 시** MEMORY_MAP.md 링크 따라가기
3. **위키 페이지**는 `gh repo view mybotagent/hermes-wiki/blob/main/<path>` 또는 로컬 `~/.hermes/wiki/<path>`

## Memory Map (21 facts)

| # | Fact | Wiki Page | Section |
|---|------|-----------|---------|
| 1 | TZ:KST+9, cron 시간 | `infra/cron-jobs.md` | Cron 시간대 |
| 2 | SYS: 경로변경X, API=.env, MEMORY=포인터 | `architecture/ssot-single-source-of-truth.md` | 단일소스 |
| 3 | API: DeepSeek, MiniMax-M3, Finnhub | `infra/environment.md` | API Keys |
| 4 | 매크로 6단계 | `analysis/methodology.md` | E.Summary → Priority |
| 5 | watchlist 단일소스 | `watchlist/README.md` | 단일소스 (2026-07-02) |
| 6 | deepseek/GCal | `code/scripts.md`, `infra/gmail-himalaya.md` | 키/timeout |
| 7 | Dashboard nginx/iptables | `architecture/how-to-use-hermes/06-messaging-platforms.md` | 6-5. 웹 대시보드 |
| 8 | Linear .env grep, MCP | `infra/environment.md` | Linear API |
| 9 | 스레드→discord-gateway, 설문 | `infra/discord-gateway.md`, `infra/daily-survey.md` | 채널 라우팅 |
| 10 | Bot IDs | `infra/bot-architecture.md` | 봇 구성 |
| 11 | Multi-bot 80% (4대역할) | `infra/bot-architecture.md` | 핵심 사실 |
| 12 | 5-stage verify | `architecture/5-stage-verify.md` | why→validate |
| 13 | 게이트웨이 fix | `infra/discord-gateway.md` | ImportError, HOME_CHANNEL |
| 14 | Speculation cascade | `architecture/speculation-cascade-rule.md` | 5번 추측 = 손상 |
| 15 | Discord-only | `infra/discord-gateway.md` | OAuth/password |
| 16 | user-style | `people/aiprofit.md` | "알아서/왜 못함?" |
| 17 | GitHub PR 자동화 정책 | `infra/github-pr-automation-policy.md` | claude-code-action 금지 |
| 18 | PR→Review 정책 | `infra/pr-review-policy.md` | mybotagent own vs 외부 repo 구분 |

## 업데이트 절차

### memory.md 변경 시
1. `~/.hermes/memories/MEMORY.md` 수정
2. wiki 페이지 우선 작성 (`~/.hermes/wiki/`)
3. 이 파일에 1줄 추가 (wiki 링크 + 1줄 설명)
4. memory.md에 § 마커로 추가
5. 두 repo push

### 압축 룰
- memory.md **목표 ≤ 50% (1,100 chars)**
- **alert 임계치 90%** — 초과 시 자동 압축 (`memory_auto_compact.py`)
- **drift 검증 0%** 필수 (`compression_drift_check.py`)

## 자동화

| Cron | 스케줄 | 용도 |
|------|--------|------|
| `cb2ee5fafc5d` memory daily auto-compact | 매일 06:30 KST | 90% 넘으면 자동 압축 |
| (보류) memory → wiki watcher | Phase 2 DESIGN 합의 후 | memory fact 승격 |

## 통계 (2026-07-07)

- memory.md: **306 chars / 2,200 (13.9%)** ✅
- § facts: **21**
- wiki pages: **75+** (lazy fetch)
- drift: **0%**
- 자동 압축 cron: 활성

## 관련 Repo

- `mybotagent/hermes-wiki` — wiki 페이지 단일소스 (graph RAG lite)
- `mybotagent/hermes-logs` — 모든 변경 로그 (submodule)
- `mybotagent/memory-map` — 이 repo