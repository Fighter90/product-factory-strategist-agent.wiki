# Skills-EN — 120 skills

> 🇷🇺 Русская версия: [[Skills]]

> Source: `.claude/skills/` (120 folders, verified by count), `docs/SKILLS.md`, README.md. Skills do
> not replace the process or `pfs` — they are a library of techniques plugged in where needed.

## What a skill is

A skill is a folder `.claude/skills/<name>/` containing a **`SKILL.md`** file: YAML frontmatter
(`name`, `description`) plus instructions. The `description` field holds the **triggers** — task
wordings that make the environment attach the skill automatically ("size this niche", "run a
premortem", "check the unit economics"). The body is the method: procedure, templates, checklists,
rules for stopping and citing sources.

```markdown
---
name: market-sizing
description: |
  Market sizing (PAM/TAM/SAM/SOM) — a skill for researching and calculating market size.
  Use ALWAYS when the user wants to: estimate market volume, calculate TAM/SAM/SOM,
  understand investment potential… Also triggers on: "how big is this market",
  "how do I compute SOM", "market units".
---
# Market sizing: PAM/TAM/SAM/SOM
## Introduction … ## Procedure … ## Checklist …
```

## Invocation

1. **Automatic** — the environment reads `description` and attaches the skill when the task wording
   matches a trigger ("run a premortem", "audit the landing page against web guidelines").
2. **Explicit** — "use skill `<name>`: `<task>`". Examples: "run a premortem on D001",
   "use skill hallmark: assemble the landing page".
3. **By process step** — `pfs step` prints the step's mandatory cards, and skills attach at steps:
   options → `options` + red-team (+ `board-of-directors` for expensive decisions); decision →
   `decision-support` + `premortem` — AFTER the D### draft and BEFORE approval; research →
   `deep-research` / `rea` for JS-rendered pages.

The full registry with descriptions and triggers — `docs/SKILLS.md`.

---

## Four groups: 13 + 27 + 74 + 6 = 120 (Groups)

```mermaid
flowchart TB
  SK["120 skills"] --> B["Core 13 — process steps"]
  SK --> P["Product-skills 27 — method procedures"]
  SK --> L["Personal library 74 — design · marketing · science · docs · thinking · meta"]
  SK --> INT["Integrations 6"]
```

### 1. Core (13) — one per process step

| Skill | Step / role |
|---|---|
| `strategist` | entry point: routes the request through the whole cycle |
| `intake` | step 0: the brief (question, decision, goal, constraints, data) |
| `research` | steps 1–2: plan from decision-changing questions, sources, extracts |
| `situation` | step 4: a testable picture of the situation |
| `options` | step 5: ≥3 substantively different options + objections |
| `strategy` | step 7: product and communication strategies |
| `validation-plan` | step 8: expected change, baseline, horizon, counter-metrics |
| `decision-support` | steps 9–10 and monitoring: fixing the decision, tracking commitments |
| `data-analysis` | table profiling, cohorts, funnels, reproducible calculations |
| `interviews` | guides, transcript analysis, synthetic respondents (hypotheses only) |
| `ux-review` | interface review via heuristics and CJM — only from what is visible |
| `six-pager` | committee report from `outputs/SIX_PAGER.md` |
| `deep-research` | deep research (Feynman) with provenance: primary sources → S### |

### 2. Product-skills (27) — operationalizing the knowledge-base cards

`market-sizing` · `unit-economics` · `traction-modeling` · `solution-design` · `problem-design` ·
`mvp-pilot-launch` · `roadmap-okr` · `growth-drivers` · `growth-effects` · `growth-frameworks` ·
`business-models` · `competitor-analysis` · `product-bets` · `product-context-strategy` ·
`product-metrics` · `monetization-models` · `auction-monetization` · `cannibalization` ·
`risk-management` · `model-validation` · `trend-analysis` · `pestle-analysis` · `team-org-structure` ·
`scaling-communication` · `benchmarking` · `analytical-reports` · `product-navigator` (navigator for
the whole skill system)

Each skill = the "how to do it" procedure for a card's "how to think about it" ([[Knowledge-Base-EN]]).
Mapping examples: card `M-unit-economics` ↔ skill `unit-economics`; card `M-ab-testing` ↔ validation
step + skill `model-validation`.

### 3. Personal library (74)

- **Design (6):** `design-ui`, `refero-design`, `frontend-design`, `make-interfaces-feel-better`,
  `emil-design-eng`, `web-design-guidelines`
- **Marketing & growth (29):** `ad-creative`, `ads`, `ai-seo`, `analytics`, `churn-prevention`,
  `co-marketing`, `cold-email`, `company-research`, `competitors`, `content-strategy`, `copywriting`,
  `cro`, `customer-research`, `directory-submissions`, `emails`, `event-prospecting`, `launch`,
  `marketing-psychology`, `offers`, `onboarding`, `paywalls`, `pricing`, `programmatic-seo`,
  `prospecting`, `revops`, `sales-enablement`, `seo-audit`, `signup`, `site-architecture`
- **Science & data (16):** `biopython`, `citation-management`, `exploratory-data-analysis`,
  `hypothesis-generation`, `literature-review`, `paper-lookup`, `peer-review`, `pydeseq2`, `rdkit`,
  `research-lookup`, `scikit-learn`, `scientific-critical-thinking`, `seaborn`, `shap`,
  `statistical-analysis`, `statsmodels`
- **Documents & media (18):** `defuddle`, `docx`, `generate-image`, `infographics`, `latex-posters`,
  `markitdown`, `matplotlib`, `officecli`, `pdf`, `pptx`, `scientific-schematics`,
  `scientific-slides`, `scientific-visualization`, `scientific-writing`, `transcribe`, `video`,
  `watch`, `xlsx`
- **Thinking modes (4):** `balanced`, `consciousness-council`, `dhdna-profiler`, `what-if-oracle`
- **Meta (1):** `find-skills` — discovering and installing new skills for a task

### 4. Integrations (6)

| Skill | What it does |
|---|---|
| `hallmark` | anti-slop gates for websites and new pages (design that doesn't read "generated") |
| `board-of-directors` | an AI council of 5 perspectives + Red Team: a verdict YES/NO/YES,IF/… |
| `premortem` | failure premortem: scenarios, early signals, countermeasures (decision step) |
| `rea` | reverse engineering: JS-rendered pages, closed file formats, APKs, binaries |
| `sdd` | spec-driven development discipline for the agent's own code (spec + test before code) |
| `deck` | presentation from the six-pager: officecli → PPTX, HTML fallback `pfs export --deck`, visuals |

---

## Skill pipeline by process step

| Step | Skills | What gets attached |
|---|---|---|
| 0 intake | `strategist`, `intake` | the brief, `pfs questions intake`, the `pfs ask` pause |
| 1–2 sources/research | `research`, `deep-research`, `rea`, `data-analysis` | question-driven plan, sources, `pfs source add` |
| 3 discovery | `interviews`, `customer-research` | `pfs interview` guides, synthetic respondents (hypotheses) |
| 4 situation | `situation`, `ux-review`, `analytical-reports` | `02_situation.md`, the UX scaffold `pfs ux scaffold` |
| 5 options | `options`, `market-sizing`, `unit-economics`, `board-of-directors` | ≥3 options, red team, `pfs calc` |
| 6 choice | — | the `pfs ask` pause, option comparison |
| 7 strategy | `strategy`, `pricing`, `sales-enablement` | `04/05_*.md` |
| 8 validation | `validation-plan`, `model-validation`, `statistical-analysis` | `06_validation_plan.md` |
| 9 review | `six-pager`, `peer-review` | `pfs check --strict`, rubric score, `pfs export --six-pager` |
| 10 decision | `decision-support`, `premortem`, `board-of-directors` | D001 — AFTER the draft and BEFORE approval |
| 11 monitoring | `decision-support`, `analytics` | `pfs decision due`, revisions |

The table is a guide, not a hard pipeline: skills attach by task relevance, while the step's mandatory
cards are determined by `pfs step`.

## Trigger examples from descriptions

The environment attaches a skill via its `description` — which lists task wordings:

- `unit-economics`: "compute unit economics", "does the economy converge", "how to compute LTV";
- `market-sizing`: "how big is this market", "how do I compute SOM", "market units";
- `premortem`: "what if the plan fails", "stress-test the chosen option";
- `board-of-directors`: "convene the council", "evaluate the decision", "should we";
- `benchmarking`: "what is a normal retention", "industry average metrics", "check the benchmark";
- `ux-review`: "review this interface", "I have screenshots / a screen recording", heuristics and CJM.

## Adding a skill

Changes to `.claude/skills/` are made by the owner via PR:

1. A folder `<name>/` with a `SKILL.md`; frontmatter — `name` (matches the folder name) and a
   `description` with triggers (task wordings, both English and Russian phrases).
2. The body is the method: procedure, templates, a checklist, "when NOT to apply". The technique must
   not conflict with the `knowledge/` cards (cards win on priority) or with the `pfs` guarantees
   (fact without source, pauses, number tags).
3. The registry `docs/SKILLS.md` gains a row; if the skill changes subagent behavior — `pfs models sync`.
4. Verification: restart the environment session (skills load at startup), `python3 -m unittest
   discover -s tests` — 103 tests.

## Worked example: skill + step + card

Task: "size the niche for a new service":

1. `pfs route "size the niche"` → scenario `go_to_market`, cards `M-market-sizing`, `M-competitors`, …
2. Step options → skill `market-sizing`: the PAM→TAM→SAM→SOM procedure, top-down and bottom-up.
3. Numbers and assumptions only via `pfs`: `pfs claim add "…" fact --source S### --grade B`;
   calculations — `pfs calc market` (Excel traceable to C###).
4. Result — a section in `02_situation.md` / `03_options.md`, verified by `pfs check --strict`.

The skill provides the **technique**, the knowledge card the **methodology**, `pfs` the **guarantees
and registries**, the subagent the **execution with scoped access and its own model** ([[Subagents-EN]],
[[Routing-and-Models-EN]]).

## Priority rule

**On conflict, the methodology from `knowledge/` (cards) outranks the skill's procedure.** Any
divergence is logged (`pfs log`). A skill cannot: record a fact without a source, bypass the
intake/choice/decision pauses, or add numbers without `[C###]` tags — hooks and `pfs check`
intercept that ([[Hooks-EN]], [[Quality-Gates-EN]]).

## Boundaries

- Skills are a **library**, not the process: steps, pauses and registries are managed by `pfs`.
- Synthetic data (the `interviews` skill, AI respondents) yields hypotheses only — never facts
  ([[Compliance-EN]]).
- The personal library is attached by task relevance and is not required in every run.

## FAQ

**A skill "didn't appear" in the environment.** Components load at session start — restart Claude Code
(and check the skill folder exists in `.claude/skills/`).

**Skill vs subagent?** A skill is an instruction (a technique) for the current dialogue; a subagent is
a separate background session with its own model and scoped access ([[Subagents-EN]]). The same
technique can run in either mode: red team is a subagent, while `board-of-directors` is a skill.

**A skill contradicts a knowledge card.** The priority rule above applies: the card wins. Log the
divergence via `pfs log` and apply the skill only where it doesn't contradict the methodology.

**How many skills does a single run actually use?** Usually 5–10: the core per-step ones + 2–3 subject
(product-skills) + an integration when needed (e.g. `premortem` at decision).

See also: [[Knowledge-Base-EN]] · [[Methods-Catalog-EN]] · [[Subagents-EN]] · [[Routing-and-Models-EN]] ·
[[Recipes-EN]] (which skills on which scenario) · [[Demo-CVStart-EN]] (a 12-step run with skills).
