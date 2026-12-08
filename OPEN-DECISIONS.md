
## DEC-0001 — What is this fork (petebeke/codegraph) for?

**Row:** `OI-0001` · raised from `PLAN/specs/SPEC-codegraph-fork-upstream-relationship.md` <!-- sq:7f4f4dfd20 -->

**Clock:** the spec grades QUESTIONS-OUT until this is answered, so the work it describes cannot be adopted as a project. Everything in that spec NOT waiting on this is still buildable.

**What is true right now:** What is this fork (`petebeke/codegraph`) for? Today it holds no code of its own and is 402 commits (5 releases) behind the public `colbymchenry/codegraph`, and nothing in the estate runs it. Choose one: (a) **read-only mirror** — kept so the estate can see and plan against it, synced from upstream on demand; (b) **patch workspace** — as (a), plus fixes the estate wants (e.g. the drupal TODOs the sibling spec found) get built here and offered upstream as pull requests; (c) **retire** — stop tracking it as an estate repo. If codegraph is ever wanted as a tool, it gets installed from npm (`npx @colbymchenry/codegraph`), not built from this fork.

**Your options:** (a). It costs one on-demand merge when someone actually wants the fork current, and no merge conflicts are possible (see Goal). Under (a), the sibling's drupal/viewer rows become reference-only. If wrong, the cost is small: (b) can be added later with no rework, and (c) would only mean the ledger rows filed here were unnecessary.

**The moment you answer:** the ruling is recorded on `OI-0001`, that row is queued automatically (an answer is an instruction), and the spec is re-graded so it can be adopted.
