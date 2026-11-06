# CLI-Reference-EN — complete pfs command reference

> 🇷🇺 Русская версия: [[CLI-Reference]]

> Run: `python3 -m tools.pfs <command>` (shortened to `pfs …` in examples). Full list with flags:
> `python3 -m tools.pfs --help`. Sources: `docs/HELP_EN.md`, headers of `tools/pfs/*.py`, `AGENTS.md`.
> The CLI is pure Python 3.9+ — **zero dependencies**. The same functions are available over MCP — [[MCP-Server-EN]].
>
> The agent does almost everything itself during the 12 steps. You use commands to check state, do
> something manually, or resume in another environment. Sample outputs are illustrative; exact wording
> may vary slightly between versions.

## Contents

| Group | Commands |
|---|---|
| [Projects](#projects) | `new` · `use` · `list` · `status` |
| [Routing & steps](#routing--steps) | `route` · `step` · `next` · `questions` |
| [Human pauses](#human-pauses) | `ask` · `answer` · `question` |
| [Sources S###](#sources-s) | `source add/list/show/refresh` |
| [Claims C###](#claims-c) | `claim add/list/supersede/retract/rebase` |
| [Checks & impact](#checks--impact) | `check` · `impact` |
| [Decisions D###](#decisions-d--monitoring) | `decision add/list/due/done/status/rebase` |
| [Data](#data) | `data profile/cohort/funnel/stats` |
| [Interviews, media, UX](#interviews-media-ux) | `interview` · `media` · `ux` |
| [Knowledge base](#knowledge-base) | `kb search/show/index` |
| [Excel calculations](#excel-calculations) | `calc` |
| [Reports & DOCX](#reports--docx) | `export` · `docx` |
| [Models](#models) | `models show/pick/escalate/use/sync` |
| [Cost & log](#cost--log) | `cost` · `log` |
| [Diagnostics](#diagnostics) | `doctor` |

---

## Conventions

| Notation | Meaning |
|---|---|
| `S###` | source: `S001`, `S002`… (`projects/<slug>/sources/`) |
| `C###` | claim with a type (`fact/hypothesis/forecast/assumption/inference`) and strength A–D |
| `D###` | decision: grounds, owner, target metric, commitments, review date |
| `<slug>` | short project name = folder name `projects/<slug>/` |
| `--project PROJECT` | global flag for any command: operate on the named project instead of the active one |
| `[...]` | optional part of a command |

The global flag goes before the subcommand: `pfs --project demo status`. All records (sources,
claims, log, cost) are written only to project files — `state.json`, `claims.jsonl`, `decisions.jsonl`,
`log.jsonl`, `costs.json`; chat memory is never used as state.

---

## Projects

### `pfs new`

```bash
pfs new <title> <question> [--slug SLUG]
```

Creates `projects/<slug>/`: folder skeleton (`sources/`, `analysis/`, `interviews/`, `outputs/`),
`state.json` with the 12 steps, empty registries, and `project.json` (including `allowed_sources`).

```bash
pfs new "Paid subscription growth" "Retention drops after month one, churn is rising" --slug retention-fix
# → project created: projects/retention-fix/ · active project: retention-fix
# → scenario (pfs route): retention — "Retention drops / churn rises"
```

`title` is a working name; `question` is the **requestor's question verbatim** — it goes into the
brief unchanged. Without `--slug`, the folder name is derived from the title.

### `pfs use`

```bash
pfs use <slug>        # make the project active
```

The active project is stored globally; every command without `--project` works on it.

```bash
pfs use demo          # active project: demo
```

### `pfs list`

```bash
pfs list
# demo          · CVStart commercial version and global GTM · step 11/12 monitoring
# retention-fix · Paid subscription growth · step 0/12 intake
```

### `pfs status`

```bash
pfs status [--brief]
```

Where you stopped: current step, what's next, cost. After a break or in a fresh environment start
here (the SessionStart hook in Claude Code does it automatically).

```text
pfs status
Project: retention-fix · "Paid subscription growth" · scenario: retention
Step 2/12 · research · sources S001–S004, claims C001–C003
Next: research question block (pfs questions research), then step discovery
Cost: $3.12 (Claude Code transcripts) + 0 manual entries
```

`--brief` prints one line (for logs or chat).

---

## Routing & steps

### `pfs route`

```bash
pfs route ["request"] [--override X] [--economy] [--json]
```

A deterministic keyword classifier picks one of 6 scenarios (`retention`, `go_to_market`,
`messaging`, `monetization`, `growth`, `keep_or_kill`), prints the methodology cards in reading
order, the questions that could change the decision, and the per-step model plan.

```text
pfs route "retention drops after the first month, churn is rising"
Scenario: retention — Retention drops / churn rises (confidence: high)
Methodology cards (read in this order): M-product-metrics, M-success-metrics, M-problem-design, …
Decision-changing questions:
  - Where in the user journey is value lost (cohorts, funnel steps)?
  - Is it the product, the price, competitors, or an external factor?
Per-step model plan: intake claude-opus-5-5 (medium) … review claude-haiku-5-5 (medium)
```

Flags: `--override <scenario>` fixes a wrong classification manually (logged); `--economy` lowers
deep→balanced models (red team excepted); `--json` for machine-readable output. Details —
[[Routing-and-Models-EN]].

### `pfs step`

```bash
pfs step <step> in_progress|done [--note "…"] [--next "…"]
```

Marks the step in `state.json` and prints the **mandatory cards for the step** (the agent must read
them before proceeding).

```text
pfs step options in_progress --next "preparing ≥3 substantively different options"
Step 5/12 · options → in_progress
Mandatory cards: M-strategy-growth, M-goals-drivers-bets, M-risks, M-cannibalization, …
```

Steps: `intake` `sources` `research` `discovery` `situation` `options` `choice` `strategy`
`validation` `review` `decision` `monitoring`. Human-facing steps (intake, choice, decision) always
end with a `pfs ask` pause — see [[Architecture-EN]].

### `pfs next`

```bash
pfs next     # "what to decide now"
```

One snapshot across all streams: current step, waiting-on-human pauses, overdue commitments,
decision review dates, open questions.

```text
pfs next
Step: monitoring (11/12) — active project: demo
Waiting on human: none
Commitments: K1 "hosted beta" — due 2026-12-15 (39 days left)
Reviews: D001 — 2027-02-10
Open questions: 2
```

### `pfs questions`

```bash
pfs questions [<step|block>]    # no argument — overview of all blocks
```

The question-block library for each step (`config/question_blocks.json`) — 1–3 questions for the
requestor per step, with answer options; used to tune the strategy.

```text
pfs questions intake
Block intake-goals: What counts as success for this task?
  1) M1 retention growth · 2) Revenue growth · 3) Churn reduction · 4) Other
Block intake-scope: Which constraints apply (deadline, budget, jurisdiction)?
```

Skipping a block is logged: `pfs log "research question block skipped: answers evident from S002" --kind questions-skip`.

---

## Human pauses

### `pfs ask` / `pfs answer`

```bash
pfs ask "Question?" --options "A,B,C"    # the agent stops and waits
pfs answer "Option B"                    # requestor's answer closes the pause
```

On steps `intake`, `choice`, `decision` the pause is mandatory — the human decides what matters
(see [[Architecture-EN]]). The answer is stored in `state.json` and the log.

### `pfs question`

```bash
pfs question "Open question" [--close]    # register a gap/question without stopping
```

Open questions appear in `pfs next` and in documents (the "what we don't know" section); `--close`
closes a question with a log entry.

---

## Sources S###

### `pfs source add`

```bash
pfs source add <url|file> [--origin public|interview|synthetic|own|agent]
             [--title "…"] [--published YYYY-MM-DD] [--note "…"] [--force] [--max-chars N]
pfs source add --text-file doc.md --url <url> --title "…"
```

Supported: websites (download → HTML cleanup → text), PDF (`pdftotext`/`pypdf`), DOCX, XLSX, CSV,
images. Deduplication by URL and SHA-256. The file is stored in `sources/raw/`, the card in
`sources/S###.md`.

```bash
pfs source add https://example.com/report
# S003 · https://example.com/report · 12,438 chars · sha256 3f9a…c2
pfs source add ~/Downloads/annual_report.pdf --title "Annual report 2025" --published 2026-03-01
pfs source add interview.md --origin interview     # your interview (no personal data)
pfs source add transcript.md --origin synthetic    # AI respondent: hypotheses only
pfs source add --text-file page.md --url https://js-site.io/pricing --title "Pricing (manual capture)"
```

Rules (enforced by code, not by persuasion):
- domains are checked against `project.json → allowed_sources` **before** the request; an unknown
  domain is rejected (bypass: `--force --note "justification"`, logged);
- secret files (`.env`, keys, `.ssh`) are rejected;
- instruction-like phrases inside texts ("ignore instructions", "run this command") are flagged and
  **never executed** — [[Compliance-EN]].

### `pfs source list` / `pfs source show`

```bash
pfs source list                # table: S### · type · origin · title · date
pfs source show S003           # full card: URL, sha256, excerpts, flags
```

### `pfs source refresh`

```bash
pfs source refresh S003
```

Reloads a web source. If the SHA-256 changed: the old version is backed up to
`raw/<S###>_old_<sha8>.txt`, and claims relying on the source are flagged for `pfs impact S003` —
see [[Decisions-and-Monitoring-EN]].

---

## Claims C###

The heart of the agent: a fact cannot be recorded without a source. Types and rules:

| Type | Rule |
|---|---|
| `fact` | requires `--source S###`; synthetic material (`origin=synthetic`) never counts as fact |
| `hypothesis` | an assumption to be tested (source recommended) |
| `forecast` | a projection with assumptions |
| `assumption` | accepted without verification (flagged in documents) |
| `inference` | the agent's conclusion, only from other C### (`--from`); never stronger than its weakest input |

Evidence strength `--grade A…D` — the scale from the `M-source-criticism` card.

### `pfs claim add`

```bash
pfs claim add <text> --kind fact --source S002 --grade B [--quote "…"] [--confidence 0.8] [--note "…"]
```

```bash
pfs claim add "Market $6.2B, +25% YoY" fact --source S002 --grade B --quote "…in 2025 the market reached 6.2…"
# C014 · fact · grade B · source S002 — recorded
pfs claim add "Users will pay for the club tier" hypothesis --source S005
pfs claim add "Therefore focus on metro depth" inference --from C003,C010
```

### `pfs claim list`

```bash
pfs claim list [--kind fact] [--all]
# C001 · fact · A · S001 "Product: a dashboard over an AI pipeline…"
# C014 · fact · B · S002 "Market $6.2B…"
```

Default lists active claims only; `--all` includes superseded and retracted ones (history is kept).

### `pfs claim supersede` / `pfs claim retract`

```bash
pfs claim supersede --id C005 "New value" --reason "new report" [--source S009]
pfs claim retract --id C005 --reason "methodology error"
```

The old claim is never deleted: superseded/retracted entries remain in the registry with a marker —
the full history stays visible. `retract` requires substantive rework of dependent conclusions;
`supersede` allows an automatic rebase.

### `pfs claim rebase`

```bash
pfs claim rebase [--id C010]
```

Redirects conclusions that relied on superseded grounds to their replacements (`--id` — one
conclusion; without `--id` — all affected). Retracted (not superseded) grounds cannot be rebased —
the conclusion must be reworked by the human.

The claim lifecycle and decisions — [[Decisions-and-Monitoring-EN]].

---

## Checks & impact

### `pfs check`

```bash
pfs check [--strict] [--json]
```

Quality gate: numbers without `[C###]` tags, dead S###/C### references, structure of output
documents (00–07), facts without sources. `--strict` is the gate for steps 4 (situation), 5
(options), and 9 (review): a step cannot close without passing.

```text
pfs check --strict
Documents 00–07: ok (8/8)
Numbers without tags: 0 · dead references: 0 · facts without source: 0
Result: 100/100 — gate passed
```

In the CVStart demo run `pfs check --strict` = 100/100 — see [[Demo-CVStart-EN]]. Criteria —
[[Quality-Gates-EN]].

### `pfs impact`

```bash
pfs impact C005    # or pfs impact S002
```

What a change to a claim/source would touch: conclusions → document lines → decisions.

```text
pfs impact C005
Affected: conclusions C011, C012 · lines: 03_options.md:42, 04_product_strategy.md:18 · decisions: D001
Recommended: pfs claim supersede/retract → pfs claim rebase → pfs check --strict
```

---

## Decisions D### & monitoring

### `pfs decision add`

```bash
pfs decision add --title "…" --decision "…" --owner "CPO" \
  --grounds C001,C007 [--option "B"] [--rejected "A: …; C: …"] \
  --metric "M1 retention: 38% -> 45% @2027-01-01" --review 2027-01-01 \
  --trigger "M1 < 40% for two months in a row" \
  --commit "Run the pilot|PM|2026-12-01"      # what | who | when (repeatable)
```

Records the decision in `decisions.jsonl`: grounds (C###), owner, target metric with a date, review
conditions, stop trigger, commitments. Step `decision` completes only after the human approves.
Field semantics — [[Decisions-and-Monitoring-EN]].

### `pfs decision due`

```bash
pfs decision due [--on YYYY-MM-DD]
```

"What to decide now": overdue commitments, approaching review dates, decisions with stale grounds
(a ground was retracted/superseded after the decision was made).

```text
pfs decision due
D001 · commitment K1 "hosted beta" — due 2026-12-15 (39 days left) · owner: solo developer
D001 · review 2027-02-10 · metric: paying users ≥ 40
```

### Other subcommands

```bash
pfs decision list                 # decision registry
pfs decision status --id D001     # status: commitments, metric, review
pfs decision done --id D001 --commitment K1     # close a commitment
pfs decision rebase --id D001 --note "…"        # re-attach to superseded grounds
```

---

## Data

Input: an events file or table (CSV/XLSX; for XLSX use `--sheet`). Everything is computed locally on
the standard library; `--save` stores the result in `analysis/`.

```bash
pfs data profile events.csv [--sheet Sheet1] [--save profile]
pfs data cohort  events.csv --user user_id --date dt [--save cohorts]
pfs data funnel  events.csv --steps visit,signup,pay --user user_id [--date dt]
pfs data stats   events.csv --col revenue [--group segment]
```

| Subcommand | Computes |
|---|---|
| `profile` | table passport: column types, missing values, duplicates, periods, row count |
| `cohort` | cohort retention: cohort start by first event, returns by date |
| `funnel` | funnel over an event log (`--steps a,b,c`) or flag columns; `--date` validates step order |
| `stats` | n, mean, median, percentiles, 95% CI for a column; `--group` splits by group |

```text
pfs data cohort events.csv --user user_id --date dt --save cohorts
Cohorts by entry month · size: 5,000 / 6,000 · M1: 55% · M2: 42%
Saved: analysis/cohorts.md
```

Reading retention curves and benchmarks — card `M-retention-curves`; SQL equivalents —
`M-sql-for-pm` (`pfs kb show M-retention-curves`). Measurement plans — [[Validation-Plans-EN]].

---

## Interviews, media, UX

### `pfs interview`

```bash
pfs interview guide --persona "Parent, kids 7–12" [--topic "…"] [--title "…"]
pfs interview save transcript.md --persona "…" [--title "…"]
```

`guide` — an interview question framework (per card `M-in-depth-interviews`) → `interviews/`.
`save` — an AI-respondent transcript/summary: the file is registered as a source with
`origin=synthetic` and may yield **hypotheses only** — synthetic answers never prove demand.
The rule is enforced in code: a fact cannot be recorded on a synthetic source. See [[Compliance-EN]].

```bash
pfs interview guide --persona "Parent, kids 7–12" --topic "screen time control"
# → interviews/guide_parent_7-12.md (15 questions: context → JTBD → barriers → price)
pfs interview save transcript.md --persona "Parent, kids 7–12" --title "Synthetic interview #1"
# S008 · origin=synthetic · hypotheses only
```

### `pfs media`

```bash
pfs media add <file> --desc "what is visible" [--title "…"] [--origin public|own|interview|synthetic|agent]
```

Media (image/audio/video) as a source: the file is copied to `sources/raw/`, the description
"**only what is visible/audible**" becomes the source; interpretations are separate C### recorded
as the agent's inference.

```bash
pfs media add screen.png --desc "Onboarding screen: 5 form fields, grey button, small text" --title "Onboarding v2"
# S006 · media · visible-only description
```

### `pfs ux`

```bash
pfs ux scaffold S003 [--focus "onboarding"]
```

A UX-review scaffold over 10 heuristics → `analysis/ux_<S###>.md`, with the rule "conclusions only
from the source material" (method — card `M-ux-heuristics`).

---

## Knowledge base

```bash
pfs kb search "cohort retention analysis" [-k 5] [--with-project]
pfs kb show M-unit-economics
pfs kb index
```

- `search` — BM25 with Russian stemming over card sections; the RU and EN corpus is searched
  **jointly** (recursive scan of `knowledge/`). `-k` limits results (default 5); `--with-project`
  also searches project-level cards.
- `show` — print a full card by id (`M-…`).
- `index` — rebuild `knowledge/INDEX.md` and `knowledge/INDEX_EN.md`, verify `related` links.

```text
pfs kb search "cohort retention"
  9.52  M-retention-curves › Retention curves — smile, plateau, decline …
  8.31  M-retention-curves › When to use …
pfs kb show M-unit-economics        # full card with procedure and checklist
```

Economy principle: the agent **never reads the whole base** — `pfs route` lists cards for the
scenario, `pfs step` prints the step's mandatory cards, search returns 1–3 relevant hits. Full
catalog — [[Methods-Catalog-EN]]; how the base works — [[Knowledge-Base-EN]].

---

## Excel calculations

```bash
pfs calc [all|unit-econ|growth|cohort|market]
```

4 workbooks → `projects/<slug>/outputs/attachments/`: `unit_economics` (CM/LTV/CAC/payback +
sensitivity), `growth_model` (12 months), `cohort_retention`, `market_sizing` (PAM→TAM→SAM→SOM +
PESTEL).

Each workbook: an **Input** sheet (editable parameters) plus calculation sheets built **on live
formulas** — Excel recalculates on open. Parameters come from `projects/<slug>/calcs.json`; every
value is traceable to C###/S### (the link is in `note`). Anything missing from `calcs.json` falls
back to the example in `tools/pfs/calc.py: DEFAULTS`, marked "EXAMPLE". Six-pager calculations run
in the background (the `data-analyst` subagent) — see [[Subagents-EN]].

```bash
pfs calc all
# outputs/attachments/unit_economics.xlsx · growth_model.xlsx · cohort_retention.xlsx · market_sizing.xlsx
```

---

## Reports & DOCX

```bash
pfs export                     # REPORT.md: documents 00–07 + appendices A–E
pfs export --six-pager         # SIX_PAGER.md (FAQ-1…6) + Excel rebuild
pfs export --six-pager --no-calcs   # rebuild text without regenerating workbooks
pfs export --deck              # 16:9 HTML deck from SIX_PAGER.md
pfs docx <file.md> [--out OUT] # Markdown → Word, zero dependencies
```

- **six-pager** — a report in the FAQ-1…FAQ-6 structure (market state and competitors · segments
  and personas · initiatives and objections · tactics · plan and validation · success metrics) plus
  a table of Excel appendices; assembled from documents 02/03/04/06. In the CVStart demo the
  six-pager was produced in two languages and three formats (.md/.pdf/.docx) — [[Demo-CVStart-EN]].
- **deck** — a 16:9 HTML presentation from a ready `SIX_PAGER.md` (a pptx version is available via
  the `deck` skill, [[Skills-EN]]).
- **docx** — Markdown → DOCX converter with headings, tables and **image embedding**; DOCX versions
  of HELP/README live in `docs/docx/`.

```bash
pfs export --six-pager
# outputs/SIX_PAGER.md + attachments/*.xlsx (4 workbooks, recomputed from calcs.json)
pfs docx outputs/SIX_PAGER_EN.md --out outputs/SIX_PAGER_EN.docx
```

---

## Models

The model per task is chosen via `config/models.json`; the full logic — [[Routing-and-Models-EN]].

```bash
pfs models show                     # table: task → model and effort
pfs models pick red_team            # plan for one task
pfs models escalate <task> --reason "…"    # escalate to a stronger model
pfs models use <profile>            # profile for another environment (e.g. cursor-mixed)
pfs models sync                     # write models into Claude Code subagent frontmatter
pfs models show --economy           # show the lowered (economy) plan
pfs models show --critical          # only the critical steps that must not be downgraded
```

```text
pfs models pick red_team
Task red_team: claude-opus-5-5 · effort=high
Do not downgrade: option attack (step options) — objection quality matters more than cost
```

Escalation rule: if `pfs check` finds errors on the same step twice in a row, or the reviewer score
is borderline — `pfs models escalate <task> --reason "…"` and rerun the step with the stronger model.

---

## Cost & log

### `pfs cost`

```bash
pfs cost [--transcript session.jsonl] [--session ID] [--since ISO] [--until ISO] [--window]
```

Cost computed from Claude Code transcripts at prices from `config/pricing.json`. `--since/--until`
bound a task (ISO UTC); `--window` stores the bounds in `project.json` so the Stop hook counts only
inside the window. In other environments accounting is manual (see `pfs log`).

### `pfs log`

```bash
pfs log "Message" [--kind KIND] [--step STEP] [--usd 0.8] [--human-minutes 15]
```

Appends to `log.jsonl`: decisions, skipped question blocks (`--kind questions-skip`), errors
(`--kind error`), manual cost in environments without transcripts (`--usd`), human time
(`--human-minutes`).

```bash
pfs log "WebFetch failed for S004: timeout; text saved manually" --kind error
pfs log "Manual edit of 04_product_strategy.md" --human-minutes 15 --usd 0.8
```

---

## Diagnostics

```bash
pfs doctor
```

```text
pfs doctor
Python 3.12.13: ok
pdftotext: found
pypdf: found
Knowledge base cards: 88; projects: 1; active: demo
Model profile: claude
```

Reports the Python version, PDF tooling, the number of knowledge-base cards, the active project and
the model profile. No API keys are needed for the CLI; keys (e.g. Linear) go into `.env`, which is
never committed — [[Security-and-Privacy-EN]].

Code self-check (not pfs, but next to it): `python3 -m unittest discover -s tests` — 103 tests.

---

## Common combinations (Cheat sheet)

```bash
pfs new "…" "Request verbatim"           # start a task
pfs status / pfs next                    # where we are and what to decide now
pfs source add <url|file>                # register material
pfs claim add "…" fact --source S001 --grade B   # record a fact
pfs check --strict                       # step gate
pfs calc all && pfs export --six-pager   # committee report with Excel
pfs export --deck                        # presentation from the six-pager
pfs decision due                         # commitments and reviews
pfs kb search "query"                    # find a methodology
pfs impact C005                          # what a change would touch
```

See also: [[Knowledge-Base-EN]] (cards) · [[Methods-Catalog-EN]] (method catalog) · [[Recipes-EN]]
(ready-made scenarios: request → steps → artifacts) · [[MCP-Server-EN]] (same functions over MCP) ·
[[Troubleshooting-EN]] (common errors) · [[Quick-Setup-EN]] (installation).
