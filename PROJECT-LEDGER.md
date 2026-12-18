# Project Ledger — codegraph

> Every project running in this repo, every open item under it, and every cross-referral ask it is
> waiting on. **Canonical open-items store.**

**Protocol:** OIL v5.5.0
**Page:** (set on first publish)
**Installed:** 2026-11-15 (oil-install.py)
**Last reconciled:** never — the first /wrap performs the first reconcile
**Next IDs:** PRJ-001 · OI-0002 · XA-001

## Portfolio

| ID | Project | Status | WS | 👤 | 🤖 | 🔗 | ⚪ | Open total | Oldest open | Last touched |
|----|---------|--------|----|----|----|----|----|-----------|-------------|--------------|
| PRJ-000 | Unfiled | STANDING | W0 | 1 | 0 | 0 | 0 | 1 | — | 2026-11-15 |

**Reconciliation:** Σ project open totals = 0 · non-terminal rows in typed tables = 0 ✅

---

# PRJ-000 — Unfiled

> The mandatory residual. Items land here when their project is genuinely unclear, **with the reason
> recorded**. Never `DONE`; drained by filing its rows, not by closing them.

**Goal:** every item this repo carries is either owned by a real project, or sits here for a recorded
reason — nothing is silently lost.

| Item | Wk | Description | Type | Status | Opened | Updated |
|------|----|-------------|------|--------|--------|---------|

| OI-0001 | W1 | 👤 **NEEDS FROM YOU:** What is this fork (`petebeke/codegraph`) for? Today it holds no code of its own and is 402 commits (5 releases) behind the public `colbymchenry/codegraph`, and nothing in the estate runs it. Choose one: (a) **read-only mirror** — kept so the estate can see and plan against it, synced from upstream on demand; (b) **patch workspace** — as (a), plus fixes the estate wants (e.g. the drupal TODOs the sibling spec found) get built here and offered upstream as pull requests; (c) **retire** — stop tracking it as an estate repo. If codegraph is ever wanted as a tool, it gets installed from npm (`npx @colbymchenry/codegraph`), not built from this fork. **WHY IT IS YOURS:** this is scope. It decides whether this repo gets any work at all, and whether estate time goes into contributing to a third-party project. Nothing in the code can rule on that. **ONCE YOU ANSWER:** the spec `SPEC-codegraph-fork-upstream-relationship` is re-graded and becomes adoptable; nothing else in it waits on this. <!-- sq:7f4f4dfd20 --> | 👤 | `OPEN` | 2026-12-08 | 2026-12-08 |
## Requests this repo has sent — XREPO OUTBOX

Work this repo has filed into ANOTHER repo's ledger. `SENT` means the instruction and their row exist; it does not mean they have executed it. It closes when their answer lands back here as a row.

<!-- MANAGED BY ~/.claude/tools/xrepo-relay.py — do not hand-edit rows in this table.
     Column order is fixed because the tool reads it back; a hand-edit that shifts a column
     silently changes what `inbox`/`answer`/`--check` believe. Add context in the linked
     markdown file instead, which is unbounded and is what the executor actually reads. -->

| ID | To | Ask | Status | Instruction | Answer | Sent | Answered |
|----|----|-----|--------|-------------|--------|------|----------|
| XR-OUT-001 | estatehub | Exclude codegraph fork's 25 in-app setInterval sites (and test files) from PROCESS-REGISTER.tsv | `SENT` | `XREPO/requests/REQUEST-codegraph-XR-IN-10000508-65aa496eec4a-exclude-codegraph-fork-s-25-in-app-setinterval-s.md` (in estatehub) | — | 2026-12-08 | — |
