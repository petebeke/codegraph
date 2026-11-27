# SPEC — codegraph's genuinely-uncaptured gaps become ledger rows; its real trackers stay authoritative

**Source:** PLAN/dumps/202611151930-estate-intake-onboarding.md
**Status:** QUESTIONS-OUT    <!-- DRAFT -> QUESTIONS-OUT -> READY -> ADOPTED -->

## Goal

codegraph is not a repo with no backlog — it is a published npm package
(`@colbymchenry/codegraph`, HEAD `package.json:3` → `1.6.2`) with its own GitHub
repository (`colbymchenry/codegraph`) that already runs **three** independent,
actively-maintained backlog systems of its own:

1. **GitHub Issues** — the external bug/feature tracker. Probed this session:
   `gh issue list --repo colbymchenry/codegraph --state open --limit 500` → **211 open
   issues**, `gh pr list ... --state open` → **30 open PRs**. Issues are opened multiple
   times a day (the 50 most recent span `2026-11-02` to `2026-11-16`, 14 days, 50 issues)
   and are referenced by number straight out of commit subjects at this repo's own HEAD
   (`git log` shown in this session's gitStatus: `77ee3484 fix(aliases): ... (#2969)`) and
   CHANGELOG entries (e.g. `CHANGELOG.md`'s `[Unreleased]` section cites `(#2586)`,
   `(#2588)`, `(#2600)`, etc. — dozens of `#NNNN` references).
2. **`docs/design/*.md` roadmap docs** — the internal engineering backlog.
   `docs/design/framework-coverage.md:94` carries a live `## What is left` section
   (Astro navigation, server-rendered redirects, native UI, ArkTS/HarmonyOS — each with
   its own subsection), and `AGENTS.md`'s own house rules say to "Update it in the same
   change that moves a row" — i.e. it is a maintained row-tracker, not a stale doc.
   `docs/design/dispatch-synthesizer-backlog.md` is explicitly titled a "Backlog" with a
   formal status legend (`✅ done+validated · 🟡 shipped but under-validated · 🔬 hole
   identified · ⬜ not started · ⛔ deliberately not built`). Eleven more
   `docs/design/*-kernel-port-checklist.md` files (Rust, C#, Dart, Kotlin, Lua/Luau, PHP,
   R, Ruby, Scala, Swift, C/C++) track per-language migration work the same way.
3. **`CHANGELOG.md`'s `[Unreleased]` section** — work already done, awaiting a version
   bump that is explicitly **not Claude's call** (`AGENTS.md`'s own Releases section:
   "Claude does NOT bump the version unless explicitly asked").

Mechanically importing any of the above into `PROJECT-LEDGER.md` would build a fourth,
inferior, immediately-stale copy of backlogs that already work — the exact failure this
spec's own precedent elsewhere in the estate warned about (a live external tracker moving
faster than a ledger any planning pass re-scans only occasionally). So the goal here is
narrower and honest about that: **only the handful of gaps that are self-documented in
this repo's own text but sit in NONE of the three systems above** become `OI-####` rows,
and the fact that the three systems above are authoritative — and must not be
re-imported — is itself recorded so a future estate-intake/reconcile pass does not
rediscover 211 GitHub issues and try to duplicate them.

Two such uncaptured gaps were found by direct probe this session:

- `src/resolution/frameworks/drupal.ts:42-46` carries a 4-item `## TODOs for future
  iterations` comment block (extract `*.services.yml` service definitions; extract
  `@Block`/`@FormElement`/`@Field` plugin annotations; Twig symbol extraction pending a
  tree-sitter Twig grammar; virtual `hook_*` nodes for hook resolution). Checked against
  GitHub: `gh issue list --search "drupal" --state all` returns only `#300`/`#268`
  ("Feat: Cover more patterns in Drupal framework" / "Feat: Framework support for
  Drupal"), both **CLOSED**, and neither names these four specific follow-ups. Checked
  against `docs/design/framework-coverage.md`: `drupal` appears once, in a list of
  frameworks with routers (`:114`), not in `## What is left`. These four TODOs exist
  nowhere else.
- `AGENTS.md:92` — the viewer (`codegraph ui`/`web`) is deliberately gated behind
  `CODEGRAPH_UI=1` (`src/bin/viewer-gate.ts`) because, per that file's own comment, "it
  has been exercised on Expo apps, not on API, Laravel, Spring, Angular or Swift
  projects." `AGENTS.md:92` states the exact at-launch checklist ("delete the gate, move
  those entries back, drop the 'not released yet' notes from `site/`") but this checklist
  lives only in that one prose line — it is not a GitHub issue, not in
  `docs/design/framework-coverage.md`'s "What is left", and not in any kernel-port
  checklist. Confirmed live user confusion already exists because of the gate: `gh issue
  list --search "viewer OR \"codegraph ui\""` returns open issues `#1900` ("codegraph ui -
  does not work"), `#1816` ("unknown command 'ui'") and `#1666` ("Add UI commands as soon
  as possible") — all three are users hitting the intentional refusal message in
  `src/bin/codegraph.ts:40` ("is not in this release yet"), not bugs to fix; they are
  evidence the launch decision is a live, waiting cost, not a hypothetical one.

**Explicitly out of scope:** fixing the drupal TODOs, flipping the viewer gate, or
touching any of the 211 GitHub issues / `docs/design/*.md` roadmap docs / CHANGELOG
content. This spec only files what is missing a home and records why everything else is
deliberately left where it already lives.

## Done when

`PROJECT-LEDGER.md` carries `>= 3` `OI-####` rows: one (or more, split per sub-TODO) for
the drupal.ts follow-ups, one for the viewer-launch readiness checklist, and one
reference/note row recording that GitHub Issues and `docs/design/*.md` are this repo's
authoritative backlog and must not be re-imported wholesale by a future pass.

## DoD check

`python3 ~/.claude/tools/ledger-read.py --repo . --open --limit 30` returns `>= 3` rows
AND each of the three subjects above (drupal, viewer, "GitHub Issues/docs-design are
authoritative") appears in at least one returned row's description text.

## Fits

- `src/resolution/frameworks/drupal.ts:42` — TODO: extract `*.services.yml` service
  definitions (class → service-id edges).
- `src/resolution/frameworks/drupal.ts:43-44` — TODO: extract plugin annotations
  (`@Block`, `@FormElement`, `@Field`) from PHP.
- `src/resolution/frameworks/drupal.ts:45` — TODO: Twig symbol extraction, blocked on a
  tree-sitter Twig grammar becoming available (not actionable today; still worth a row so
  it is not lost the day one does appear).
- `src/resolution/frameworks/drupal.ts:46` — TODO: improve hook resolution via virtual
  `hook_*` nodes so `codegraph_callers` finds a hook's implementers.
- `src/bin/viewer-gate.ts:1-7` — the viewer's own gating comment, naming exactly which
  framework classes it has NOT been exercised on (API, Laravel, Spring, Angular, Swift).
- `AGENTS.md:92` — the one-line at-launch checklist ("delete the gate, move those entries
  back, drop the 'not released yet' notes from `site/`").
- `docs/viewer-launch-changelog.md:1-3` — confirms the held-back CHANGELOG entries this
  checklist moves back on launch.
- `src/bin/codegraph.ts:33-41` — the refusal path users in GitHub issues `#1900`/`#1816`/
  `#1666` are hitting.
- `docs/design/framework-coverage.md:94-163` — the live `## What is left` section proving
  this doc, not the ledger, is where framework-coverage gaps already live.
- `docs/design/dispatch-synthesizer-backlog.md:1-14` — the formal status-legend backlog
  doc proving dispatch-synthesis gaps already have a home too.
- `PROJECT-LEDGER.md` — OIL v5.5.0, `PRJ-000 Unfiled`, `Next IDs: PRJ-001 · OI-0001 ·
  XA-001` (checked this session), the table these rows land in.

Entry point: there is none to probe for a cataloguing spec — as with the precedent this
spec follows, the "production path" is a human reading `PROJECT-LEDGER.md` before
re-grepping this repo from scratch, which is exactly the gap this spec closes.

## Wiring

**Producer → consumer #1:** this spec's `Items` (adopted) → `PROJECT-LEDGER.md`'s OI-row
table, via the same estate adoption tooling already used estate-wide (`python3
~/.claude/tools/ledger-read.py --repo . --open` is the read side of that mechanism; this
repo has no application code that reads `PROJECT-LEDGER.md` — checked:
`grep -rl "PROJECT-LEDGER" src ui --include="*.ts" --include="*.svelte"` → no hits,
control `grep -rl "schema.sql" src --include="*.ts"` → real hits in
`src/installer/*.ts`, proving the grep itself works).

**Producer → consumer #2:** the "GitHub Issues + docs/design are authoritative" note row
→ whoever (human or automated reconcile pass) next runs estate-intake or a backlog sweep
against this repo, so that pass reads the note before attempting to mirror 211 open
issues into the ledger.

## Conflicts

- rules: `grep -c -i "codegraph\b" ~/.claude/commands/CLAUDE.md` → `0`. No standing rule
  mentions this repo.
- repo rules: `grep -n -i "drupal\|viewer launch\|backlog" CLAUDE.md AGENTS.md` → `0`
  hits for a rule that would forbid filing these as ledger rows (AGENTS.md's own mentions
  of drupal/viewer are the source material being catalogued, not a rule against doing so).
- live rows: `PROJECT-LEDGER.md` — `Open total 0` (checked this session). Nothing to
  collide with; `Next IDs` starts at `OI-0001`.
- decisions: `ls DECISIONS.md OPEN-DECISIONS.md` → both "No such file or directory" —
  neither exists in this repo yet.

## Blast radius

**Ledger rows:** metadata only, zero code/runtime impact by construction — same as the
precedent this spec follows.

**No code or doc file is edited by this spec.** Unlike the precedent (which corrected one
stale Status line), every subject here — the drupal TODOs, the viewer gate, the
framework-coverage/dispatch-synthesizer docs — is cited but left exactly as-is; this spec
only adds rows to a ledger nothing in `src/` or `ui/` reads (enumerated above in Wiring).

## Blockers

**BLOCKER:** whether the viewer-launch item should record itself as blocked on a founder
go/no-go, or simply as an informational tracking row with no decision attached, depends
on whether he wants to be asked at all before the next framework-breadth test pass — see
Q1. **Answer:** <PARKED — see Questions Q1>.

No other blocker found. Checked: a missing credential (none needed — nothing here reads
GitHub or AWS state beyond the read-only `gh` calls already run this session, which
succeeded); an absent upstream field (none — every citation above was read directly from
this repo's own tracked files); a counterparty who must ship first (none — filing a
ledger row depends on nothing external); a gate that would refuse this (none — ledger
writes are additive-only per `PROJECT-LEDGER.md`'s own `OIL v5.5.0` protocol). Control for
"no blockers" not being a blind sweep: the same style of check on the precedent spec
(THC/backend's `SPEC-self-flagged-gaps-become-ledger-rows.md`) DID surface two real
blockers (an AWS credential gap, a ClickUp access gap) using an identical sweep, proving
the sweep is capable of finding one when one exists.

## Questions

1. <!-- sq:9b983e78cd --> <!-- sq:PENDING --> **Q:** The viewer (`codegraph ui`/`web`) has been exercised on Expo
   apps only — `src/bin/viewer-gate.ts`'s own comment says it has NOT been exercised on
   API, Laravel, Spring, Angular or Swift projects — and three open GitHub issues
   (`#1900`, `#1816`, `#1666`) already show users hitting the intentional refusal and
   asking for it. Should the viewer-launch readiness row this spec files be recorded as
   **blocked on a founder decision** (don't flip `CODEGRAPH_UI=1` / run the at-launch
   checklist until he says the framework-breadth bar is met), or as a plain **informational
   tracking row** with no decision gate, left for whoever is doing framework-breadth
   validation to close on their own judgment once it's done?
   **Why it is his:** "is Expo-only validation enough to ship" is a product/launch
   trade-off — a go/no-go call on a feature already causing user confusion while withheld
   — not something any file in this repo states or that code can resolve.
   **Recommendation:** record it as blocked-on-him (the stricter option) rather than
   informational — the cost of being wrong is one extra question on his page before a
   public-facing CLI command un-hides itself; the cost of the informational alternative
   being wrong is the viewer launching across API/Laravel/Spring/Angular/Swift projects
   with the same breadth gap `#1900`-style issues already flag, multiplied across five
   more framework communities.
   **Answer:** <PARKED>

## MVP

- File the drupal.ts 4-TODO follow-up list (`drupal.ts:42-46`) as one `OI-####` row — because: `Done when` requires `>= 3` rows naming this subject, and this is one of the only two genuinely-uncaptured gaps found.
- File the viewer-launch readiness checklist (`AGENTS.md:92`, `viewer-gate.ts`, issues `#1900`/`#1816`/`#1666`) as one `OI-####` row — because: this is the second of the two genuinely-uncaptured gaps; without it `Done when`'s row count and subject-coverage requirement are both false.
- File the "GitHub Issues (211 open) + `docs/design/*.md` are authoritative, not duplicated here" note as one `OI-####` row — because: `Done when` explicitly requires this third subject, and without it a future reconcile pass has no record of why 211 issues were deliberately left out.

Reaches the goal because: these three rows are exactly `Done when`'s three required
subjects — the two uncaptured gaps and the authoritative-elsewhere note — with nothing
else asserted.

Holds continuously because: once filed, each row is a static ledger fact, not a
recurring check. The only way this regresses is a NEW self-flagged gap appearing
uncatalogued (a future onboarding pass's job, not a decay of this one) or someone later
ignoring the authoritative-elsewhere note and re-importing GitHub issues anyway — which
the note itself, sitting in the ledger a reconcile pass reads, is what guards against.

## Build order

1. File the drupal.ts TODO row under `PRJ-000` — gate: `python3 ~/.claude/tools/ledger-read.py --repo . --open --limit 30` lists a row citing `drupal.ts`.
2. File the viewer-launch readiness row, framed per Q1's answer (default: blocked-on-him, per the Recommendation, if adopted before Q1 is answered) — gate: the same ledger-read command lists a second row citing `viewer-gate.ts` or `CODEGRAPH_UI`.
3. File the authoritative-backlog note row — gate: the same command lists a third row whose text names both "GitHub Issues" and "docs/design".
4. If Q1 is later answered "informational": re-file step 2's row with the blocking framing removed — gate: the same ledger-read command's row for this subject no longer reads "blocked"; not built in this pass and fires only on that specific answer, so step 3's gate remains this spec's last verifiable finish line until then.

## Deploy target

N/A — every change here is a ledger-metadata row; no code is touched, nothing is built,
nothing deploys (enumerated in Blast radius: no file in `src/` or `ui/` reads
`PROJECT-LEDGER.md`).

## Items

- File `src/resolution/frameworks/drupal.ts:42-46`'s 4-item TODO list (service-definition
  extraction, plugin-annotation extraction, Twig symbol extraction pending a grammar,
  virtual `hook_*` nodes for hook resolution) as one `OI-####` row, or split per-TODO if
  whoever adopts this prefers finer tracking.
- File the viewer-launch readiness checklist (`AGENTS.md:92`'s "At launch: delete the
  gate, move those entries back, drop the 'not released yet' notes from `site/`",
  `src/bin/viewer-gate.ts`'s untested-framework-classes list, and the three live GitHub
  issues already caused by the gate — `#1900`, `#1816`, `#1666`) as one `OI-####` row,
  framed per Q1's eventual answer.
- File a note row recording that `colbymchenry/codegraph`'s GitHub Issues (211 open, 30
  open PRs as of 2026-11-17) and `docs/design/*.md` (`framework-coverage.md`,
  `dispatch-synthesizer-backlog.md`, 11 `*-kernel-port-checklist.md` files) are this
  repo's real, already-functioning backlog systems, and must not be bulk-imported into
  `PROJECT-LEDGER.md` by a future estate-intake or reconcile pass.
