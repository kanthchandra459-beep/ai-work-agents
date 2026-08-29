# ai-work-agents

Claude Code subagent definitions for four applications maintained by one person:

| App | Repo | Stack |
|---|---|---|
| Utsavly | `utsavly-app` | FastAPI + SQLAlchemy/Alembic, Expo/React Native, k8s, Razorpay |
| homeOS | `ai-real-estate-app` | FastAPI + Next.js, trust/provenance engine, TG-RERA ingestion |
| Content Platform | `ai-content-platform` | Python multi-agent video pipeline, FastAPI + Next.js |
| Finance Manager | `ai-personal-financial-manager` | Next.js, Playwright |

The problem these address is not writing code. It is that four codebases in two
languages, with worktrees open in two of them, exceed what one person can hold
in their head at once — so things drift, and the drift is silent.

## What a subagent actually is

A prompt template with a tool allowlist. It has **no process, no scheduler, and
no memory between runs**. It wakes when invoked, does one scoped job, reports,
and is gone. Nothing here watches anything, and nothing here learns — run #50
knows exactly what run #1 knew.

That matters when reading the list below. These are not staff. They are
checklists that can run commands.

## The agents

| Agent | Job |
|---|---|
| `fleet-status` | Sweeps all four repos and returns one status page: branches, uncommitted and unpushed work, worktree divergence, CI presence, dependency pinning, credential hygiene, launch blockers |
| `worktree-warden` | Before a merge: divergence from the default branch, and whether a parallel worktree touched the same files — then reads both sides to say whether the changes are compatible, redundant, or contradictory |
| `migration-guard` | Alembic review: broken downgrades, `NOT NULL` added to populated tables, missing indexes, SQLite/Postgres portability, multiple heads |
| `api-contract-checker` | FastAPI routes ↔ Pydantic schemas ↔ TypeScript clients: field names, optionality, enum values the client can send but the server rejects |
| `secret-auditor` | Credentials tracked in git, and keys that leak into shipped bundles via `EXPO_PUBLIC_*` / `NEXT_PUBLIC_*` |
| `test-doctor` | Runs the real suites, then separates *the code is wrong* from *the test is wrong* from *the environment is wrong* |

Two more live in the repos they describe rather than here, because they encode
rules specific to one product and should travel with it:

- **`payments-integrity`** — `utsavly-app/.claude/agents/`. Money invariants:
  the server decides the amount, the 30% advance is non-refundable once paid,
  webhooks are verified and idempotent, amounts are paise not floats.
- **`provenance-enforcer`** — `ai-real-estate-app/.claude/agents/`. The five
  rules homeOS is built on, including that the LLM explains and never sources.

## Install

Copy or symlink into the global agent directory:

```bash
cp agents/*.md ~/.claude/agents/
```

They then work from any project. This repo is the source of truth; if you edit
one in `~/.claude/agents/` directly, copy it back or the two will drift.

## Rules every agent here follows

1. **Read-only.** They diagnose and report. Fixes get applied in the main
   session where a human can see them. An agent editing code unattended is a
   different risk from an agent saying what is wrong.
2. **Never spend money.** No deploys, no third-party API calls, no paid media
   generation. CI and agents alike must be incapable of running up a bill.
3. **Never print a secret's value.** Name the file and the variable. A report
   that quotes a key has copied that key somewhere new.
4. **Never fake confidence.** A check that was skipped is reported as unknown,
   never omitted and never rendered as passing. An empty result and an unrun
   check are different facts. (Borrowed from homeOS's own product rule, which
   applies just as well to a status report.)

## These get corrected when they are wrong

The definitions encode findings from real sweeps, not generic best practice —
and two were wrong on first writing:

- `worktree-warden` assumed worktrees live inside their repo. homeOS keeps one
  at a sibling path. It now treats `git worktree list` as the only authority.
- `secret-auditor` flagged two legitimate `*.example.*` secret templates. It now
  excludes them, because a section that cries wolf is one you stop reading.
- `fleet-status` claimed `gh` was not installed. It was — just absent from Git
  Bash's `PATH`. It now distinguishes *not installed* from *installed but not
  authenticated* from *authenticated but the call failed*.
- `worktree-warden` led with divergence and commit counts, and called a
  zero-commit worktree "dead weight". A worktree in `utsavly-app` measured 0
  ahead and 83 behind — and held two weeks of uncommitted work replacing a
  placeholder commission rate with researched per-category tiers. Checking for
  uncommitted and untracked files is now the **first** check, because it is the
  only state in git with no recovery path.

When an agent reports something wrong, fix the definition. That is the only
mechanism by which any of this improves, since none of them learn.
