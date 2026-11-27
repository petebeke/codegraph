


## Settled decisions (history)

🤖 **RETIRED 2026-11-27 — ruled — see DECISIONS.md DEC-0001 (decision-pipeline, confidence HIGH)**

## DEC-0001 — The viewer (codegraph ui/web) has been exercised on Expo apps only — src/bin/viewer-gate.ts's own comment says it has…

**Row:** `OI-0001` · raised from `PLAN/specs/SPEC-internal-backlog-becomes-ledger-rows.md` <!-- sq:9b983e78cd -->

**Clock:** the spec grades QUESTIONS-OUT until this is answered, so the work it describes cannot be adopted as a project. Everything in that spec NOT waiting on this is still buildable.

**What is true right now:** The viewer (`codegraph ui`/`web`) has been exercised on Expo apps only — `src/bin/viewer-gate.ts`'s own comment says it has NOT been exercised on API, Laravel, Spring, Angular or Swift projects — and three open GitHub issues (`#1900`, `#1816`, `#1666`) already show users hitting the intentional refusal and asking for it. Should the viewer-launch readiness row this spec files be recorded as

**Your options:** record it as blocked-on-him (the stricter option) rather than informational — the cost of being wrong is one extra question on his page before a public-facing CLI command un-hides itself; the cost of the informational alternative being wrong is the viewer launching across API/Laravel/Spring/Angular/Swift projects with the same breadth gap `#1900`-style issues already flag, multiplied across five more framework communities.

**The moment you answer:** the ruling is recorded on `OI-0001`, that row is queued automatically (an answer is an instruction), and the spec is re-graded so it can be adopted.
