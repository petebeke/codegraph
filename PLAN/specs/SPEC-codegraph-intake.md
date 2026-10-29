# SPEC-codegraph-intake — sync the vendored CodeGraph fork, decide whether the estate adopts it

**Source:** PLAN/dumps/202610291117-estate-intake-onboarding.md
**Status:** QUESTIONS-OUT            <!-- DRAFT -> QUESTIONS-OUT -> READY -> ADOPTED -->

## Goal
This tree is correctly understood and ledgered as what it actually is — a personal **fork of a
third-party open-source project** (`colbymchenry/codegraph`), not a from-scratch product of his —
kept in sync with its upstream, with the one real product question (does the estate actually use
it) raised to him instead of left implicit.

## Done when
`origin/main` (his fork, `petebeke/codegraph`) matches `upstream/main` (`colbymchenry/codegraph`)
commit-for-commit, and PRJ-000/the portfolio carries one filed row for the sync plus one filed row
for the adoption decision — no silent "it's just sitting there" state.

## DoD check
`git -C "/Users/peterbeke/Developer/VS Code/codegraph" fetch upstream --quiet && test "$(git -C "/Users/peterbeke/Developer/VS Code/codegraph" rev-list --count main..upstream/main)" = "0"` exits 0 (fork is current) AND the Questions section below carries his answer (not `<PARKED>`).

## Fits
This is repo-hygiene on the tree itself, not an application-code change — the "fit" is the tree's
own identity, probed directly:
- `.git/config` — `origin` = `https://github.com/petebeke/codegraph.git`, `upstream` =
  `https://github.com/colbymchenry/codegraph.git` (both remotes confirmed via `git remote -v`).
  This is a fork, not an independent repo.
- `package.json:1-4` — `"name": "@colbymchenry/codegraph"`, repo URL
  `git+https://github.com/colbymchenry/codegraph.git`. The package identity is upstream's, not his.
- `git log --format='%an' -50 | sort | uniq -c`: 50/50 of the last 50 commits are authored by
  `danusha2345`, `Colby Mchenry`, `Aaron Queen`, `luojiyin`, `bompus`, `Eric Minish`, `Dshuishui` —
  **zero** by any identity tied to him. He has not authored a single recent commit here.
- `git rev-list --count main..upstream/main` = 2, `git rev-list --count upstream/main..main` = 0 —
  his `main` is a strict, unmodified prefix of upstream's; it is purely 2 commits stale, not
  diverged. A plain fast-forward closes the gap; there is no merge-conflict risk to plan around.
- `AGENTS.md` / `CLAUDE.md` at repo root are upstream's own exhaustive engineering docs (build/test/
  architecture/release process for CodeGraph itself) — not instructions he wrote for this estate.

## Wiring
Nothing in this estate currently calls or depends on this tree:
- `grep -n "codegraph" ~/.claude/DECISIONS.md` → no matches (not referenced in any recorded
  decision).
- `python3 -c "import json; print(list(json.load(open('/Users/peterbeke/.claude.json')).get('mcpServers',{}).keys()))"` → `[]` — no MCP server is configured globally, so no Claude Code
  session anywhere on this machine currently talks to CodeGraph as a tool.
- `ls .mcp.json .claude/settings.json .claude/settings.local.json` inside this repo → none exist —
  this tree does not even wire itself in for its own dogfood use.
So the fork-sync item (Build order #1) is genuinely self-contained: nothing reads this tree's state
today, so fast-forwarding it can only ever be a no-op from every other consumer's point of view.
The adoption item (Build order #2, gated on Q1) is the one that WOULD create wiring — into whichever
project's MCP config he chooses — and is correctly left unspecified until he answers.

## Conflicts
- rules: `grep -n "codegraph" ~/.claude/commands/CLAUDE.md` → no matches. No standing rule
  mentions this repo by name.
- live rows: none — this is the first spec filed against this tree (`PROJECT-LEDGER.md` was
  installed fresh today, `PRJ-000` portfolio total is 0).
- decisions: `grep -n "codegraph" ~/.claude/DECISIONS.md` → no matches. No prior ruling exists to
  conflict with.
- intake policy: `~/.claude/state/repo-intake-policy.tsv` names no specific row for this tree, so
  it rides the `owned-default` catch-all (`onboard=yes clone=no push=yes`). That `push=yes` is safe
  here specifically because `origin` is his own fork (`petebeke/codegraph`) — pushing to his own
  GitHub fork is not a production or shared-system action the way pushing to any of the named
  Railway-backed production rows would be, and he has no push access to `upstream` regardless (a
  contribution there could only ever go through a PR). No narrowing of the TSV is needed.

## Blast radius
- The fork-sync (fast-forward `main` to `upstream/main`, then push to `origin`) can only add the 2
  commits upstream already shipped; `upstream/main..main` = 0 means there is no local-only commit
  that a fast-forward could discard. Nothing reads this tree today (see Wiring), so there is no
  consumer to regress.
- The one action with real blast radius is the adoption item (Q1): wiring CodeGraph's MCP server
  into any project's `.mcp.json`/`.claude/settings.json` would change what an agent session in that
  project can do (read-only graph queries over the indexed code — `src/mcp/tools.ts` exposes
  `codegraph_explore`/`codegraph_node`, both read-only per the upstream docs). That blast radius is
  intentionally not pre-approved here; it is scoped once he names which project(s), if any.

## Blockers
No blocker found for the fork-sync item — it is a plain fast-forward with zero local-only commits.
No credential, grant, or counterparty dependency: `git fetch upstream` already worked read-only
during planning (no auth prompt), and pushing to `origin` is his own fork under his own GitHub
account. The adoption item has no execution blocker either; it is gated on his answer, not on a
missing capability.

## Questions
1. <!-- sq:c96dfc6f8c --> **Q:** Does the estate actually want CodeGraph wired in anywhere — e.g. as an MCP server for
   Claude Code sessions in this repo or others — or should this fork stay a dormant, periodically-
   synced reference clone?
   **Why it is his:** this is a product-adoption trade-off (which projects get a new MCP tool, the
   time cost of installing/wiring it per project, and trusting an unaudited third-party tool to
   read project code) — not something the code itself can answer. The repo has no local commits of
   his and no existing wiring anywhere on this machine, so there is no behavior to infer his intent
   from.
   **Recommendation:** leave it dormant for now (sync only, Build order #1) and revisit adoption
   the next time a session on a large repo would benefit from CodeGraph's stated value prop (fewer
   Read/Grep calls on structural questions) — cost of being wrong either way is low, since adopting
   later is just wiring one project's MCP config, and un-adopting is deleting that same entry.
   **Answer:** <PARKED as OI-0003 — filed in this repo's OPEN-DECISIONS.md, status OPEN, not yet answered>.

## Build order
1. Fast-forward `origin/main` to `upstream/main` (`git fetch upstream && git merge --ff-only upstream/main && git push origin main`) — gate: `git rev-list --count main..upstream/main` reports `0`.
2. Only if Q1 is answered yes, for the project(s) he names: add CodeGraph's MCP server entry via `src/installer/targets/claude.ts` — gate: `codegraph status` reports an active index there.

## Deploy target
N/A — this is a local developer tool / vendored fork with no live service of its own; `main` here
only ever ships as the published `@colbymchenry/codegraph` npm package, which is upstream's release
process (`.github/workflows/release.yml` in the upstream repo), not something this fork triggers.

## Items
- Fast-forward this fork's `main` to `upstream/main` (2 commits behind, zero local divergence, safe
  no-question-asked maintenance).
- Decide whether to adopt CodeGraph as an installed MCP tool anywhere in the estate (Q1) — filed as
  its own item so the decision doesn't get lost once the sync item is closed.
