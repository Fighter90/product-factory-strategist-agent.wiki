# Recipes-EN — ready-made scenarios

> 🇷🇺 Русская версия: [[Recipes]]

> 8 recipes: "requestor's request → scenario → steps → key cards → artifacts". The frame is the same
> 12 steps ([[Architecture-EN]]); the scenario (`pfs route`), cards and calculations differ. The full
> card catalog — [[Methods-Catalog-EN]]; commands — [[CLI-Reference-EN]].

## How to read a recipe

Each recipe: a typical request wording · the `route` command · what happens per step · which cards to
open (`pfs kb search`) · which calculations to run (`pfs data` / `pfs calc`) · what you get as output.
The human decides at three points: the **brief** (step 0), **option choice** (step 6), **decision
approval** (step 10).

| # | Request | Scenario (`pfs route`) |
|---|---|---|
| [1](#1-retention-is-dropping) | "Retention is dropping, churn is rising" | `retention` |
| [2](#2-take-the-product-global) | "Take the product to the global market" | `go_to_market` |
| [3](#3-choose-a-monetization-model) | "Which monetization model to choose" | `monetization` |
| [4](#4-test-a-pricing-hypothesis) | "Test a pricing hypothesis" | `monetization` |
| [5](#5-tear-down-the-competitors) | "Analyze the competitors" | inside step situation |
| [6](#6-build-a-committee-report) | "Assemble a committee report" | `pfs export --six-pager` |
| [7](#7-run-custdev-interviews) | "Run custdev interviews" | steps research–discovery |
| [8](#8-size-the-niche--market) | "Size the niche / market" | `go_to_market` |

---

## 1. Retention is dropping

**Request:** "Retention drops after month one and churn is rising. What do we do with the product?"

```bash
pfs new "Subscription retention" "Retention drops after month one, churn is rising" --slug retention
pfs route "retention drops after the first month, churn is rising"   # → retention (confidence: high)
```

**Steps:**

| Step | What happens |
|---|---|
| 0–1 | brief (comparison axis — "M1/M3 retention"), your event exports → `pfs source add` |
| 2 | `pfs data cohort` and `pfs data funnel` on your event log; results saved to `analysis/` |
| 3 | segments of leaving vs staying users (JTBD interviews; synthetic — hypotheses only) |
| 4 | situation: where value is lost — product, price, competitors, external factor |
| 5–6 | ≥3 options (onboarding, first-month value, pricing) + red team; you choose |
| 7–8 | strategies + validation plan: M1 retention from X to Y in N weeks, counter-metrics |
| 10–11 | D001 with commitments; `pfs decision due` tracks the review |

**Cards and search:**

```bash
pfs kb search "cohort retention analysis"   # → M-retention-curves, M-product-metrics
pfs kb show M-jtbd                          # barriers and the job users come back for
pfs kb show M-unit-economics                # does better retention break the economics
```

**Calculations:**

```bash
pfs data cohort events.csv --user user_id --date dt --save cohorts
pfs data funnel events.csv --steps trial_started,activated,paid,renewed --user user_id
```

**Artifacts:** `00_brief.md`, `01_research_plan.md`, `analysis/cohorts.md`, `02_situation.md`,
`03_options.md`, `04/05_*.md`, `06_validation_plan.md`, `decisions.jsonl`.

---

## 2. Take the product global

**Request:** "Design the commercial version and a go-to-global-market strategy" — exactly the scenario
run in the CVStart demo ([[Demo-CVStart-EN]]).

```bash
pfs route "take the product to the global market, who to sell the new service to"   # → go_to_market
```

**Steps:** the full 0–11 cycle as in the demo: 10 sources (product site and README, market digests,
synthetic interviews as hypotheses, the requestor's answer) → 20 claims → 5 options A–E attacked by
red team (20 hits) → choice → product and communication strategies → a 90-day validation plan with
continue/change/stop thresholds → D001 with commitments and a review date → six-pager RU/EN.

**Cards and search:**

```bash
pfs kb search "go-to-market launch tiers channels"   # → M-gtm-launch, M-growth-frameworks
pfs kb show M-crossing-chasm                         # beachhead segment and whole product
pfs kb show M-monetization                           # tiers and value metric for the new model
pfs kb search "positioning market category"          # → M-positioning-dunford
```

**Calculations:**

```bash
pfs calc all          # unit economics, growth model, cohorts, PAM→TAM→SAM→SOM
pfs export --six-pager
```

**Artifacts:** the full `outputs/` set — as in the demo: `SIX_PAGER_RU/EN` (.md/.pdf/.docx),
`REPORT.md`, 4 Excel workbooks, `decisions.jsonl`.

---

## 3. Choose a monetization model

**Request:** "The product is free; which monetization model to choose — subscription, transaction, freemium?"

```bash
pfs route "choose a monetization model, pricing tiers"   # → monetization
```

**Steps:** brief (what we monetize and what must not break) → sources: competitor pricing pages,
industry reports → claims about willingness to pay (hypotheses if no data) → options: subscription /
transaction / freemium / hybrid, each with unit economics → cannibalization and churn as
counterarguments → after the choice: LTV/CAC and the traction model → a price validation plan.

**Cards and search:**

```bash
pfs kb search "monetization models value metric"   # → M-monetization
pfs kb show M-unit-economics                       # UE = LTV − CAC, does the model converge
pfs kb show M-cannibalization                      # flow from the free tier
pfs kb show M-traction-model                       # monetization as a layer of the growth model
```

**Calculations:**

```bash
pfs calc unit-econ      # CM/LTV/CAC/payback + sensitivity
pfs calc growth         # 12-month growth model
```

**Artifacts:** `03_options.md` (options with economics), `04_product_strategy.md` (tiers),
`calcs.json` + `attachments/unit_economics.xlsx` (every value traceable to a C###),
`06_validation_plan.md`.

---

## 4. Test a pricing hypothesis

**Request:** "Will users pay $29/month? How to test the price before a full launch?"

```bash
pfs route "pricing $29 tier, test willingness to pay"   # → monetization
```

**Steps:** situation (what we already know about willingness to pay and from where) → two testing
tools:

1. **Van Westendorp (PSM)** — a 4-question survey (cheap / expensive / too cheap / too expensive),
   the acceptable range and the optimal price point → tier hypothesis;
2. **A/B test** — price on live traffic: hypothesis, MDE, sample size, metric, duration → decision
   by thresholds.

→ Into the validation plan (step 8): expected conversion, comparison baseline, duration,
counter-metrics (churn, complaints), continue/change/stop criteria.

**Cards and search:**

```bash
pfs kb search "van westendorp pricing"    # → M-van-westendorp (+ EN mirror M-van-westendorp-en)
pfs kb search "ab test sample size mde"   # → M-ab-testing
pfs kb show M-basic-statistics-pm         # CI, type I/II errors, power
```

**Artifacts:** `02_situation.md` (what we know about price, with C###), survey and test design in
`01_research_plan.md`, `06_validation_plan.md` with thresholds.

---

## 5. Tear down the competitors

**Request:** "Who are our competitors and what do users replace us with? Need this for the strategy."

Competitive teardown is part of step situation (cards printed by `pfs step situation`); no separate
scenario needed:

```bash
pfs route "competitors, what replaces us"            # clarifies the scenario (messaging/growth)
pfs kb search "five forces strategy canvas"          # → M-competitors
pfs kb show M-competitors                            # types, Porter's five forces, Strategy Canvas, JTBD map
```

**Steps:** sources — competitor sites, pricing pages, reviews (`pfs source add`; JS-rendered pages —
via `--text-file` or the `rea` skill) → facts on pricing/features/positioning with `--grade` →
Strategy Canvas (comparison across choice factors) → five forces → an inference "what replaces us
today" (JTBD alternatives) → a section in `02_situation.md` + the foundation for step-5 options.

**Artifacts:** `sources/S###` per competitor, `02_situation.md` (Canvas + five forces with C###
tags), the alternatives table in `03_options.md`.

---

## 6. Build a committee report

**Request:** "Assemble a six-pager for the product committee."

Precondition: documents 02/03/04/06 are ready (steps situation…validation passed).

```bash
pfs export --six-pager        # SIX_PAGER.md (FAQ-1…6) + Excel appendix rebuild
pfs calc all                  # regenerate the workbooks separately if needed
pfs export --deck             # 16:9 HTML deck from SIX_PAGER.md
pfs docx outputs/SIX_PAGER_RU.md --out outputs/SIX_PAGER_RU.docx
```

What you get: FAQ-1 market state and competitors · FAQ-2 segments and personas · FAQ-3 initiatives
and red-team objections · FAQ-4 tactics · FAQ-5 plan and validation · FAQ-6 success metrics + a table
of Excel appendices (unit economics, growth, cohorts, market — formulas recalculate on open, every
value traceable to a C###). In the CVStart demo the six-pager was produced in two languages and three
formats. The report method — card `M-six-pager`; the full version with the registry — `pfs export`
(REPORT.md). The 5-step scenario — [[Help-RU]].

**Artifacts:** `outputs/SIX_PAGER.md` (+ .pdf/.docx per language), `outputs/attachments/*.xlsx`,
`outputs/deck.html`.

---

## 7. Run custdev interviews

**Request:** "Run custdev: understand the audience's motives and barriers before launch."

```bash
pfs route "custdev, interviews, audience motives"     # → steps research–discovery
pfs interview guide --persona "Parent, kids 7–12" --topic "screen time control"
pfs kb show M-in-depth-interviews                     # guide, conducting, ethics
pfs kb show M-interview-analysis                      # coding and evidence strength
```

**Steps:** a guide per the card (context → JTBD → barriers → price) → real interviews (with consent,
no personal data; transcripts → `pfs source add … --origin interview`) → analysis per
`M-interview-analysis`: codes, categories, insights → claims: facts only from real interviews with
`--grade`; **synthetic AI respondents** (`pfs interview save … --origin synthetic`, card
`M-synthetic-respondents`) yield **hypotheses only** — the tool will not record a fact on them →
segments and personas into the step-3 "Segments" section.

**Artifacts:** `interviews/guide_*.md`, `sources/S###` (origin=interview/synthetic), hypotheses in
`01_research_plan.md`, `02_situation.md` (the "Segments" section).

---

## 8. Size the niche / market

**Request:** "How much money is in this market? Size the niche for an investment decision."

```bash
pfs route "size the niche market tam som"             # → go_to_market
pfs kb show M-market-sizing                           # PAM/TAM/SAM/SOM
pfs kb show M-model-topdown-bottomup                  # the two approaches and their cross-check
pfs kb show M-external-environment                    # trend or hype, PESTEL
```

**Steps:** sources — industry reports (criticized per `M-source-criticism`, strength A–D), national
statistics → two calculations: top-down (PAM → TAM → SAM → SOM by shares) and bottom-up (conversion
and production constraints) → cross-check the approaches; discrepancies become open questions →
`pfs check` verification: every number tagged C### → an Excel appendix for the defense.

**Calculations:**

```bash
pfs calc market        # PAM→TAM→SAM→SOM + PESTEL (Input sheet traceable to C###)
```

**Artifacts:** `02_situation.md` (the market with C###), `03_options.md` (the potential conclusion),
`attachments/market_sizing.xlsx`.

---

## Universal rules (Cross-recipe rules)

- Every number in every document carries a `[C###]` tag; a fact requires a source; synthetic material
  yields hypotheses only ([[Compliance-EN]]).
- The human decides at intake / choice / decision — the agent always stops (`pfs ask`).
- After the decision: `pfs decision due` + revising affected conclusions (`pfs impact`,
  `claim rebase`) — [[Decisions-and-Monitoring-EN]].
- If `pfs check --strict` fails twice — model escalation: `pfs models escalate <task>`
  ([[Routing-and-Models-EN]]).

See also: [[Workflow-Walkthrough-EN]] (a step-by-step run) · [[Demo-CVStart-EN]] (a real example of
recipe #2) · [[Validation-Plans-EN]] · [[Quality-Gates-EN]].
