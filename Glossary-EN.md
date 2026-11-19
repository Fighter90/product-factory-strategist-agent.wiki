# Glossary — agent terminology

> Languages: [[Glossary-EN]] (EN) · [[Glossary]] (RU). Terms grouped: process → identifiers → types and
> grades → artifacts → methods → tools.

## Process

**Cycle step** — one of the 12 process stages: `intake`, `sources`, `research`, `discovery`, `situation`,
`options`, `choice`, `strategy`, `validation`, `review`, `decision`, `monitoring`. Step state lives in
`state.json`; recorded via `pfs step <step> in_progress|done --next "…"`. Each step prints its mandatory
knowledge cards (`pfs step`) and question block (`pfs questions <step>`).

**Question block** — a set of 1–3 questions to the product leader, mandatory at a step. Stored in
`config/question_blocks.json`, invoked by `pfs questions <step>`. Skipping is journaled:
`pfs log --kind questions-skip`. That is how strategies avoid silent assumptions.

**Quality gate** — automatic document check before closing a step: `pfs check` and `pfs check --strict`
(numbers without C### tags, dead links, document structure, “synthetic as fact”). In the demo project
`check --strict` = 100/100. Details — [[Quality-Gates-EN]].

**Human pause** — a mandatory stop where the decision belongs to the product leader: the **brief** (step 0),
the **option choice** (step 6), the **decision approval** (step 10). Mechanically — `pfs ask` (the agent
waits) / `pfs answer` (the leader responds).

## Identifiers

**S### — source** — a registered material: URL, file, interview, synthetic transcript, media description.
Stored as `projects/<slug>/sources/S###.md` + a raw copy. Rules: the domain must be in the project's
`allowed_sources`; dedup by URL and SHA-256; secret files are rejected. Commands:
`pfs source add|list|show|refresh`.

**C### — claim** — a unit of the evidence base in `projects/<slug>/claims.jsonl`: text + type + grade +
links to sources/claims. Referenced in documents as `[C###]`. Commands:
`pfs claim add|list|supersede|retract|rebase`.

**D### — decision** — an entry in `projects/<slug>/decisions.jsonl`: what was decided, on which C###,
the owner, a metric with a threshold and date, a review date, a trigger, commitments. Commands:
`pfs decision add|due|list|status|done|rebase`. Details — [[Decisions-and-Monitoring-EN]].

**M-… — knowledge card** — a method document in `knowledge/methods/` (111 RU cards + 111 EN mirrors —
the full bilingual base).
IDs like `M-jtbd`, `M-unit-economics`. BM25 search: `pfs kb search "…"`, view: `pfs kb show <ID>`.
Catalog — [[Methods-Catalog-EN]].

**K1, K2 — commitment** — a concrete action from a D### decision: what, who, by when. Closed via
`pfs decision done --id D### --commitment K1`. Overdue ones show up in `pfs decision due`.

## Claim types

Every C### has exactly one type:

| Type | Meaning | Recording rule |
|---|---|---|
| **fact** | has a source; verifiable | only with `--source S###`; synthetic data (`origin=synthetic`) never counts as fact |
| **hypothesis** | an assumption being tested | source optional; tested in the validation plan |
| **forecast** | a prediction with assumptions | assumptions are listed; observation window goes into `06_validation_plan.md` |
| **assumption** | accepted without verification | must be labeled; in the demo, assumptions later received grounds (supersede + rebase) |
| **inference** | the agent's conclusion from other claims | only via `--from C###,C###`; a conclusion is no stronger than its weakest input |

## Evidence grades (A–D)

The `--grade A…D` scale for claims with a source (methodology — `knowledge/methods/source-criticism.md`):

| Grade | What it is | Example |
|---|---|---|
| **A** | primary source, official, verifiable | regulator report, vendor documentation, your production dataset |
| **B** | reliable secondary source | industry report with a stated methodology |
| **C** | expert estimate, press without methodology | media review, company blog |
| **D** | weak source, hearsay | forum, anonymous comment |

Rule: an `inference` is no stronger than its weakest critical input.

## Artifacts

**Brief** — `00_brief.md`: the question, the decision, the goal, the audience, constraints, data.
Approved by the product leader at step 0.

**Documents 00–07** — step outputs in `projects/<slug>/outputs/`: `01_research_plan.md`, `02_situation.md`,
`03_options.md`, `04_product_strategy.md`, `05_comms_strategy.md`, `06_validation_plan.md`,
`07_quality_review.md`. Numbers in them must carry `[C###]` tags.

**REPORT.md** — the full report: all documents + appendices A–E. Built with `pfs export`.

**Deck** — a 16:9 HTML presentation from the six-pager: `pfs export --deck`.

**calcs.json** — the project's Excel model parameters: `unit_econ`, `growth`, `cohort`, `market`. Every
value carries a C### in `note`; anything missing falls back to an example marked “EXAMPLE”.

**log.jsonl** — the project's action journal: who did what and when. The agent reads it to know what is
already done and never repeats steps after a break.

**Document template** — a stub from `knowledge/templates/` the agent uses to build step documents;
grading rubrics live in `knowledge/rubrics/`.

**Six-pager** — a committee report structured as FAQ-1…FAQ-6: market state and competitors · segments and
personas · initiatives and objections · tactics · plan and validation · success metrics. Built with
`pfs export --six-pager` + 4 Excel workbooks (`pfs calc all`). In the demo — RU and EN, each in MD/PDF/DOCX.

**Red team** — an attack on the options by a dedicated subagent: objections and hidden assumptions for
every option. In the demo — 20 hits (15 objections + 5 hidden assumptions) across 5 options, embedded in
the validation plan thresholds.

**Validation plan** — `06_validation_plan.md`: the expected metric change, comparison baseline, observation
window, counter-metrics, and continue / change / stop criteria.

**Revision** — re-examining a decision when new data arrives: `pfs impact` → supersede/retract →
`pfs claim rebase` → `pfs decision due`. A decision is not “rewritten” — history stays visible:
what changed and why.

**Traction model** — a product growth model: market → baseline → drivers → monetization. Lives in the
Excel attachments (workbooks `growth_model`, `unit_economics`, `cohort_retention`, `market_sizing`).

## Methods

**JTBD (Jobs to be Done)** — a framework: users “hire” a product to do a job. Card `M-jtbd`; the discovery
step builds personas and jobs from it.

**Double Diamond** — the process frame: Discover → Define → Develop → Deliver. Agent steps 0–4 are the
first half, 5–9 the second, 10–11 Deliver.

**Synthetic respondent** — an AI-simulated interview: `pfs interview save` with `origin=synthetic`,
transcript in `interviews/synthetic/` marked “SYNTHETIC ANSWER”. Produces **only hypotheses** — the
validator will not allow a fact. In the demo — 2 personas and a funnel.

**Counter-metric** — a metric that catches a strategy's undesired side effect (e.g., GitHub stars or NPS
during monetization). A mandatory section of the validation plan.

## Tools and components

**CLI `pfs`** — `python3 -m tools.pfs <command>`; 29 commands, pure stdlib Python 3.9+. Full reference —
[[CLI-Reference-EN]].

**MCP server pfs-strategist** — the same capabilities as 18 MCP tools for MCP-capable environments.
Details — [[MCP-Server-EN]].

**Subagent** — a background role in Claude Code (8 of them): researcher, red-team, evidence-auditor,
data-analyst, synthetic-respondent, comms-strategist, ux-analyst, router. Details — [[Subagents-EN]].

**Hook** — a script on an environment event (5 scripts in `.claude/hooks/`): SessionStart,
PreToolUse (WebFetch), PostToolUse, Stop + the shared `_common.py`. Hooks never crash the session.
Details — [[Hooks-EN]].

**Skill** — a technique library in `.claude/skills/` (120 of them): attached automatically by trigger or
explicitly (“use skill `<name>`”). It does not replace the process or `pfs`. Details — [[Skills-EN]].

**Route** — the choice of a work scenario (`pfs route`): retention, go-to-market, communication,
monetization, growth, “shut down / keep as is”. The route determines which cards, steps, and models apply.

**Model profile** — a “task → model” mapping set from `config/models.json`; switched via
`pfs models use <profile>`, synced into subagents via `pfs models sync`.

**INDEX_EN.md** — the English index of the knowledge base: which cards have EN mirrors. Rebuilt by
`pfs kb index` together with link validation.

## Related pages

[[FAQ-EN]] · [[Troubleshooting-EN]] · [[Quality-Gates-EN]] · [[Workflow-Walkthrough-EN]] · [[Home-EN]]
