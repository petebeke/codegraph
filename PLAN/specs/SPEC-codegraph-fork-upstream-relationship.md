# SPEC — this checkout is recorded as what it is: a code-free fork of a third-party tool, with its upstream named and its drift measured

**Source:** PLAN/dumps/202611151728-estate-intake-onboarding.md
**Status:** QUESTIONS-OUT    <!-- DRAFT -> QUESTIONS-OUT -> READY -> ADOPTED -->

## Goal

The dump asks what this repo is FOR. The code answers most of it. One fact changes the answer,
and the sibling pass on the same seed missed it:

**This checkout is not the codegraph project. It is the founder's fork of it, and the fork
holds no code of its own.** (Everything below was OBSERVED this session, 2026-12-08.)

- `git remote -v` → `origin https://github.com/petebeke/codegraph.git`. No `upstream` remote
  is configured. The package it builds is `@colbymchenry/codegraph` (`package.json:2`),
  published from `github.com/colbymchenry/codegraph` (`package.json:6-7`). That is a third
  party's repo. The founder does not merge there, and its 211 open issues (counted by the
  sibling spec, 2026-11-17) are not his backlog.
- **Zero code commits of its own.** I fetched upstream `main` into a temporary ref. Then
  `git log origin/main --not <upstream main> --name-only` lists only estate metadata:
  `PROJECT-LEDGER.md`, `DECISIONS.md`, `OPEN-DECISIONS.md`, and `PLAN/**` (6 commits, all
  `estate-autoland` or merges of them). Local `main` (`13f983db`, 2026-10-23) is an
  ancestor of upstream `main`. It is **0 ahead and 402 behind**.
- **5 releases behind.** The fork is at `1.6.2` (`package.json:3`). Upstream `main` is at
  `1.6.7` (its `package.json`). The upstream tags run through `v1.6.7`. Upstream `main`'s
  last commit is dated 2026-12-08 17:08 -0600, so it is actively moving.
- **Syncing would not conflict.** Upstream has none of the paths the estate added
  (`PLAN`, `PROJECT-LEDGER.md`, `DECISIONS.md`, `OPEN-DECISIONS.md`, checked one by one with
  `git cat-file -e`). Merging upstream into the fork therefore cannot touch the estate's own
  files.
- **Nothing in the estate consumes this checkout.** `which codegraph` finds nothing.
  `~/.claude.json` has no `codegraph` MCP server, either globally or in any of its projects.
  `grep -rIl codegraph ~/.claude/settings.json ~/.claude/hooks ~/.claude/tools` finds
  nothing, and there is no codegraph package under `npm ls -g`. One stray artifact does
  exist: `estatehub/.codegraph/codegraph.db`, 77 MB, modified 2026-12-04, with no
  `.mcp.json` or settings that wire it (INFERRED: a one-off `npx` run by some session).
- **The estate counts this third-party code as its own processes.** estatehub's
  `PLAN/PROCESS-REGISTER.tsv` has **25** rows keyed `codegraph:` (all `TIMER`, all
  `shadow`). They are 15 `setInterval` call sites in `src/`, 9 in `__tests__/`, and 1 in
  `scripts/agent-eval/`. Every one is an in-process timer in an upstream library, not an
  estate schedule. They inflate the register's ~1,340-row population that the WS1.1/WS2
  pruning works against. That generator belongs to estatehub, so the fix is **filed there**
  (see Wiring), not built here.

The outcome: the ledger states the fork relationship, names the upstream, and dates the
drift. A later pass then stops treating upstream's tracker as the founder's backlog, and
the one decision that is genuinely his — what the fork is for — is asked once.

The sibling spec `PLAN/specs/SPEC-internal-backlog-becomes-ledger-rows.md` is on `origin/main`,
from the identical seed `202611151930-…`. It already covers the drupal TODOs, the viewer gate
and the "do not re-import" note. **This spec does not repeat any of that.** It only corrects
the premise those rows rest on (see Conflicts).

**Out of scope:** syncing upstream in this pass, changing any `src/` file, any upstream PR,
and any version bump (`AGENTS.md` Releases: "Claude does NOT bump the version unless
explicitly asked").

## Done when

This checkout has an `upstream` remote pointing at `colbymchenry/codegraph`. `PROJECT-LEDGER.md`
carries an open row stating the fork relationship and its dated drift. The sibling spec's
"authoritative backlog" row names that backlog as upstream's, not this repo's. The estatehub
process-register exclusion sits as a filed cross-repo instruction tracked by a 🔗 row here.

## DoD check

`git remote get-url upstream` prints `https://github.com/colbymchenry/codegraph.git`
AND `python3 ~/.claude/tools/ledger-read.py --repo . --open --limit 50 | grep -c -i "upstream"`
prints `>= 2` (the fork-identity row and the amended backlog row)
AND `python3 ~/.claude/tools/ledger-read.py --repo . --open --limit 50 | grep -c "XR-"` prints `>= 1`
(the 🔗 row carrying the estatehub register instruction).

## Fits

This is a repo-hygiene and ledger spec. No application code changes. The loci are the
files that establish the facts, plus the ledger the rows land in:

- `package.json:2` — `"name": "@colbymchenry/codegraph"`. This is the identity of the code,
  and it is upstream's, not the fork's.
- `package.json:3` — `"version": "1.6.2"`, the drift baseline (upstream: `1.6.7`).
- `package.json:7` — `repository.url` = `git+https://github.com/colbymchenry/codegraph.git`.
  This is where the `upstream` remote URL comes from, read from the repo itself, not guessed.
- `.git/config` — the `[remote "origin"]` points at `petebeke/codegraph`. The `upstream`
  remote is added here. It is checkout-local and untracked by design.
- `AGENTS.md:215` — the repo's own guidance already uses `git fetch <fork-url>` for contributor
  forks. The fork-and-upstream model is native to how this project is maintained.
- `PROJECT-LEDGER.md` — OIL v5.5.0, `PRJ-000 Unfiled`, `Next IDs: PRJ-001 · OI-0001 · XA-001`,
  `Open total 0` (read this session). This is where the rows land.
- `src/bin/viewer-gate.ts:1-7` — cited only because the sibling spec's viewer row rests on it.
  Unchanged here.

Entry point: production does not reach any of this. These are ledger and git-config facts.
The "consumer" is the next planning or reconcile pass that reads `PROJECT-LEDGER.md` before it
re-derives what this repo is.

## Wiring

**Producer → consumer #1:** this spec's Items (adopted) → `PROJECT-LEDGER.md` rows. Their
reader is `~/.claude/tools/ledger-read.py` (the DoD check above). Nothing in this repo's code
reads the ledger: `grep -rl "PROJECT-LEDGER" src ui` → no hits. Positive control:
`grep -rl "schema.sql" src` → hits in `src/` (the grep works).

**Producer → consumer #2:** the `upstream` remote → whoever runs the sync Item (conditional
on Q1). `git fetch upstream` is the only reader.

**Producer → consumer #3 (other repo, FILED, not built here):** this spec → estatehub's
process-register generator (`python3 -m estatehub.loop.cli --register`, named in
`estatehub/PLAN/PROCESS-REGISTER.tsv:1`). The 25 `codegraph:` TIMER rows are filed as an
`xrepo-relay.py request --to estatehub` instruction. The ask is to exclude forks and vendored
trees, plus test and eval files, from in-app `setInterval` scanning. The `XR-OUT-…` id it
returns is tracked here as a 🔗 row.

## Conflicts

- **Sibling spec (main conflict):** `origin/main:PLAN/specs/SPEC-internal-backlog-becomes-ledger-rows.md`
  (Status `QUESTIONS-OUT`; its Q1 was ruled by DEC-0001, so its Status line is stale but
  not this spec's to change). It describes `colbymchenry/codegraph` as "its own GitHub
  repository" and its 211 issues as "this repo's real, already-functioning backlog". The
  "do not bulk-import" conclusion is right. The premise is wrong. These are upstream's
  tracker and upstream's design docs, and the founder can neither triage nor merge there.
  **Resolution:** keep its rows. Item 3 here amends the wording of its third row to say
  "upstream's" when that row is filed. Its drupal/viewer rows are upstream's TODOs too: they
  can only be acted on as upstream PRs from this fork, which is Q1's option (b).
- **Branch topology:** this branch (`stream/worker-Hannahs-MacBook-Pro/guard`) branched
  before the sibling's commits landed on `origin/main` (`git rev-list --left-right --count
  main...origin/main` → `0 6`). This spec adds a new file only, so it merges cleanly.
- **rules:** `grep -n "codegraph\|fork" ~/.claude/commands/CLAUDE.md` → 0 hits. In the user
  CLAUDE.md, the WS1.1 freeze would forbid a *scheduled* upstream sync, but
  `ls ~/.claude/state/WS1.1-PROCESS-FREEZE.flag` → No such file, so the freeze is not on
  right now. The process-loop lock still applies, so the sync Item is **on demand, never
  scheduled**, and no new recurring process is created.
- **push policy:** `~/.claude/state/repo-intake-policy.tsv` names no `codegraph` row (all 178
  lines read). This tree therefore rides `owned-default` push=yes (`:177`). That is correct
  for a personal fork with no deploy target. No change.
- **live rows:** `ledger-read.py --repo . --open` → only `PRJ-000 [STANDING]`, 0 open items.
- **decisions:** `ls DECISIONS.md OPEN-DECISIONS.md` on this branch → neither exists. On
  `origin/main`, `DECISIONS.md` holds only DEC-0001 (the sibling's viewer row). There is no
  ruling on the fork's purpose anywhere.

## Blast radius

- **`git remote add upstream`** is checkout-local `.git/config`. It is not tracked, not
  pushed, and changes no branch. It is reversible with `git remote remove upstream`.
- **Ledger rows** are metadata only. Consumers: `grep -rl "PROJECT-LEDGER" src ui` → none,
  control `grep -rl "schema.sql" src` → hits.
- **The conditional sync (Q1 = a or b)** is the only Item with real reach. It moves `main`
  402 commits, to `1.6.7`. Nothing in the estate executes this checkout (enumerated in Goal:
  no binary on PATH, no MCP entry, no hook or tool reference), so no running consumer can
  break. The risk is confined to this tree's own build and tests, which is why that Item is
  gated on `npm ci && npm run build && npm test`. Upstream's `package.json` adds a
  `devEngines.runtime` of node `>=22.12.0` with `onFail: "error"`. Its runtime `engines`
  are unchanged at `>=20.0.0 <25.0.0`. The build step must therefore run on Node ≥22.12.
- **The estatehub filing** changes nothing here. In estatehub it could drop up to 25 rows
  from the register. That is estatehub's change to make and verify.

## Blockers

None that stop Items 1–4. Swept:
- credential: `git ls-remote https://github.com/colbymchenry/codegraph.git HEAD` →
  `d720844e…` (public, no auth needed). Control: `git ls-remote origin` → lists branches.
- counterparty: none for Items 1–4. The estatehub filing is fire-and-track, not a precondition.
- capability: `xrepo-relay.py request --help` → the `--to/--title/--body-file` form exists.
  `ledger-read.py` exists.
- gate: the push policy allows this tree (`owned-default` push=yes, see Conflicts).
- founder ruling: the sync Item (5) waits on Q1 and runs only on (a) or (b). That is a
  question, not a blocker for the rest.

Not a blocker, but recorded: `gh` is not installed on this worker (`gh: command not found`).
Upstream issue counts therefore cannot be re-measured here; the sibling's 211 is dated
2026-11-17 and is cited as such.

## Questions

1. <!-- sq:7f4f4dfd20 --> **Q:** What is this fork (`petebeke/codegraph`) for? Today it holds no code of its own
   and is 402 commits (5 releases) behind the public `colbymchenry/codegraph`, and nothing
   in the estate runs it. Choose one:
   (a) **read-only mirror** — kept so the estate can see and plan against it, synced from
   upstream on demand;
   (b) **patch workspace** — as (a), plus fixes the estate wants (e.g. the drupal TODOs
   the sibling spec found) get built here and offered upstream as pull requests;
   (c) **retire** — stop tracking it as an estate repo. If codegraph is ever wanted as a
   tool, it gets installed from npm (`npx @colbymchenry/codegraph`), not built from this
   fork.
   **Why it is his:** this is scope. It decides whether this repo gets any work at all,
   and whether estate time goes into contributing to a third-party project. Nothing in the
   code can rule on that.
   **Recommendation:** (a). It costs one on-demand merge when someone actually wants the
   fork current, and no merge conflicts are possible (see Goal). Under (a), the sibling's
   drupal/viewer rows become reference-only. If wrong, the cost is small: (b) can be added
   later with no rework, and (c) would only mean the ledger rows filed here were
   unnecessary.
   **Answer:** <PARKED>

## MVP

- Add the `upstream` remote. Because: `Done when`'s first arm, and every later sync, depends on it.
- File the fork-identity row. Because: it is the one fact the sibling pass got wrong. Without it, the next pass makes the same mistake.
- Track the estatehub filing as a 🔗 row. Because: `Done when` needs the cross-repo ask to stay visible here until estatehub closes it.

Reaches the goal because: these three make every DoD arm true except the sibling-row wording. That arm lands with the sibling's own row filing.
Holds continuously because: the remote and the rows are static facts. The drift numbers are dated, not live, so a later reader sees their age instead of trusting a stale count.

## Build order

1. Add the upstream remote: `git remote add upstream https://github.com/colbymchenry/codegraph.git` — gate: `git remote get-url upstream` prints that URL and `git ls-remote upstream HEAD` returns a SHA.
2. File the fork-identity row in `PROJECT-LEDGER.md` under `PRJ-000`, dated and containing the word "upstream" — gate: `python3 ~/.claude/tools/ledger-read.py --repo . --open --limit 50 | grep -i "upstream"` lists it.
3. When the sibling spec's authoritative-backlog row is filed, word it as upstream's tracker (or amend it if already filed) — gate: the same `ledger-read.py` output's row naming "GitHub Issues" also contains "upstream".
4. Record the estatehub register instruction (already filed by this planning pass; see Items) as a 🔗 row carrying its `XR-OUT-…` id — gate: `ledger-read.py --repo . --open --limit 50 | grep -c "XR-"` ≥ 1.
5. Only if Q1 = (a) or (b), sync on demand: `git fetch upstream && git merge upstream/main` on a branch, then `npm ci && npm run build && npm test` on Node ≥22.12 — gate: `node -p "require('./package.json').version"` equals upstream's and `npm test` exits 0 (log the exit with `npm test > /tmp/cg-test.log 2>&1; echo "EXIT=$?" >> /tmp/cg-test.log`). If Q1 = (c), this step is replaced by closing the rows and marking the repo retired in the ledger. Step 4's gate stays the finish line until Q1 is answered.

## Deploy target

N/A — this is a personal fork of a third-party npm package. Nothing deploys from it:
releases ship from upstream's GitHub Actions workflow (`AGENTS.md` Releases section), and the
fork has no Railway/CI deploy (`ls railway.toml` → absent). Every change here is a git remote
or a ledger row.

## Items

- Add `upstream` → `https://github.com/colbymchenry/codegraph.git` as a git remote in this checkout (URL taken from `package.json:7`).
- File a ledger row stating the fork identity: `petebeke/codegraph` is a fork of `colbymchenry/codegraph`, with 0 code commits of its own; as of 2026-12-08 it is 402 commits behind, at 1.6.2 against upstream 1.6.7; nothing in the estate runs it.
- Make the sibling spec's "authoritative backlog" row say the 211 issues and `docs/design/*.md` are UPSTREAM's backlog, not this repo's (word it that way when filed, or amend it).
- Track the estatehub instruction to exclude this fork's 25 in-app `setInterval` sites from `PROCESS-REGISTER.tsv` as a 🔗 row (filed this pass via `xrepo-relay.py`).
- Conditional on Q1 = (a)/(b): merge upstream `main` into the fork on demand and verify with `npm ci && npm run build && npm test` on Node ≥22.12. Never on a schedule.
