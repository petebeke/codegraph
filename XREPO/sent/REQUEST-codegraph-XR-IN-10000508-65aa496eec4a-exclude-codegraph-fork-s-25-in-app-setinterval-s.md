# Exclude codegraph fork's 25 in-app setInterval sites (and test files) from PROCESS-REGISTER.tsv

- **Request id:** `XR-IN-10000508`
- **From repo:** `codegraph`
- **To repo:** `estatehub`
- **Filed:** 2026-12-08T23:39:31Z
- **Instruction key:** `65aa496eec4a`
- **Originating rows:** —

> Filed by `xrepo-relay.py` under RULE-L24: cross-repo work is filed as an instruction, never handed back as a question.
> **When you have executed this, run:** `python3 ~/.claude/tools/xrepo-relay.py answer --id XR-IN-10000508 --body-file <what-you-did.md>`
> That writes the answer into `codegraph` and lands a row on ITS ledger. The loop is not closed until the answer exists on the other side.

---

# Exclude a code-free third-party fork's in-app timers from PROCESS-REGISTER.tsv

**From:** codegraph (`petebeke/codegraph`, a fork of `colbymchenry/codegraph` with no code commits of its own) — PLAN/specs/SPEC-codegraph-fork-upstream-relationship.md

**OBSERVED 2026-12-08:** `estatehub/PLAN/PROCESS-REGISTER.tsv` (generated 2026-11-30, 1342 lines) has **25** rows keyed `codegraph:`, all class `TIMER` and authority `shadow`. They are in-process `setInterval` call sites inside an upstream library: 15 in `src/` (e.g. `src/mcp/daemon.ts:521/528/535`, `src/telemetry/index.ts:385`), 9 in `__tests__/`, and 1 in `scripts/agent-eval/`. None is an estate schedule. The estate does not run this checkout at all: no binary on PATH, no MCP entry in `~/.claude.json`, and no hook or tool reference.

**Ask:** make the register generator (`python3 -m estatehub.loop.cli --register`) skip
(1) trees that are forks or vendored copies with no estate-authored code (`codegraph`, and presumably `vendor-third-party` in repo-intake-policy.tsv), and
(2) test and eval files (`__tests__/`, `*.test.*`, `scripts/agent-eval/`) in any tree.
Then rebuild the register.

**Done when:** `grep -c '^codegraph:' PLAN/PROCESS-REGISTER.tsv` → 0 after a rebuild, and a control tree's real rows are still present.

**Side note (INFERRED, low confidence):** `estatehub/.codegraph/codegraph.db` (77 MB, mtime 2026-12-04) is not git-ignored, and nothing I found wires it (no `.mcp.json`, no settings entry). It is probably a one-off `npx` index. Decide whether to delete it or ignore it.
