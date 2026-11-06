# Validation-Plans-EN — validation plans (step 8)

> Sources: AGENTS.md (step 8), the `validation-plan` skill, the `M-ab-testing` / `M-success-metrics`
> method cards, the `knowledge/templates/` template. Step gate: **all 5 sections** present (`pfs check`).
> Russian version: [[Validation-Plans]].

## Why a validation plan

A strategy is a promise ("option B will yield $35–105K ARR"). A promise without a way to verify it is
just text. A validation plan is the leader's contract with themselves: which change we expect, what we
compare against, how long we wait, what must NOT happen along the way, and what we do at every outcome.
In this agent the contract is mandatory: without the 5 sections step 8 does not close
(`config/quality_gate.json`), and the thresholds are then mechanically carried into decision D###.

## The five mandatory sections

The plan answers five questions — with any one missing, the step does not count as done:

1. **Expected change** — which metric, from which value to which (numbers tagged with C###),
   which hypotheses are under test.
2. **Comparison base** — before/after, a control group, your own history, a model or an external
   benchmark (+ why no other base exists).
3. **Observation window** — days/weeks, tied to the decision cycle.
4. **Undesired consequences** — counter-metrics and stop signals: what can go wrong while the target
   metric grows.
5. **Decision criteria** — "continue / change / stop" with **numeric thresholds**, not "by feel".

## The fill-in template

```markdown
# 06 · Validation plan — <project>
## Expected change
- Metric: X → Y over the observation window [C###]
- Hypotheses under test: <C###>, <C###>
## Comparison base
- Base: <before/after · control · history · model/benchmark> (+ why no other base)
## Observation window
- <N days> from launch (<M "launch → review → fix" cycles>)
## Undesired consequences (counter-metrics)
- <counter-metric> — stop signal [red-team objection / C###]
## Decision criteria
- Continue: <threshold> → <next step>
- Change: <threshold> → <what to rebuild>
- Stop: <threshold> → <back to options / shut down>
```

## Threshold design: continue / change / stop

Good thresholds are designed before launch, not after "let's see how it goes":

| Principle | How it looks in the CVStart demo |
|---|---|
| Thresholds are numbers with a date, not "grow it" | "paying ≥ 40 by week 12", "MRR ≥ $1,500", "activation ≥ 50%" |
| Three outcomes, not two | continue (≥ 40) / change (20–40) / stop (< 20 with activation < 35%) |
| "Change" comes with a plan, not "we'll think" | rebuild tiers/pricing ($19?), strengthen activation onboarding |
| "Stop" states in advance what happens next | the commercial branch closes, the project stays OSS (option E) |
| Thresholds match the decision's triggers | the same numbers sit in D001's `--trigger` — no double bookkeeping |
| The stop condition can be compound | few paying users **and** low activation — two independent causes can't be excused as one |

## Counter-metrics: protection against "we hit the goal by breaking everything"

A target metric can almost always be squeezed at someone else's expense. Counter-metrics are
measurable stop signals, one per each red-team "what if":

| Red-team objection | Counter-metric | Demo stop signal |
|---|---|---|
| "The cloud announcement will collapse OSS trust" (B2) | GitHub stars/forks | a drop > 30% after the announcement |
| "PII and GDPR shift onto the developer" (B1) | privacy/GDPR complaints | > 5 requests |
| "The free tier will burn money on inference" | free-tier inference cost | > $200/mo |
| "We are growing garbage" | beta NPS | < 30 while signups grow |

The rule: every counter-metric has an objection source and a number — "we monitor quality" does not count.

## Verified by example: the CVStart demo (90 days)

The full document — `projects/демо/outputs/06_validation_plan.md`.

| Section | Facts from the demo |
|---|---|
| Expected change | hosted-beta launch: by week 12 — **50–60 paying (model: 53), MRR ≥ $1,500** [S008]; activation (first resume) ≥ 50% of signups; hypotheses under test: willingness to pay [C017], honest pricing [C014], the opt-in cloud does not break trust [C001] |
| Comparison base | the synthetic funnel model [S008] + public freemium-conversion benchmarks 2–5%; there is no real history — the product is new, a "model vs fact" comparison week by week |
| Window | **90 days** (12 weeks) of the hosted beta; a weekly funnel review |
| Counter-metrics | a drop in GitHub stars/forks after the cloud announcement; privacy/GDPR complaints > 5; free-tier inference cost > $200/mo; beta NPS < 30 while signups grow |
| Criteria | **Continue:** paying ≥ 40, activation ≥ 50%, churn ≤ 10% → scale channels, the DE/ES/PT-BR wave, prioritize Unlimited for non-EN waves. **Change:** paying 20–40 → rebuild tiers/pricing ($19?), strengthen onboarding. **Stop:** paying < 20 with activation < 35% → the commercial branch closes, the project stays OSS (option E) |

Note the comparison base: the hosted version does not exist, there is no internal history — so the base
is a model curve (flagged `origin=synthetic`, a method illustration) and an external benchmark. That is
an honest substitute for "before/after", not a pretense that a base exists.

## Typical mistakes

| Mistake | Why it is bad | How the demo handles it |
|---|---|---|
| **No comparison base** — "will grow 30%" without "relative to what" | the metric is unverifiable; any outcome can be declared a success | the base is declared explicitly: the funnel model + the 2–5% benchmark, with the no-history caveat |
| **A metric without a deadline** — "paying users will grow" | the check can be postponed forever | "paying ≥ 40 **by week 12**", the date duplicated in D001's `--metric` (@2027-02-10) |
| **No counter-metrics** | the goal achieved at any cost; harm noticed after the fact | 4 counter-metrics, each with a number and the originating objection |
| Two outcomes instead of three | "success/failure" with no middle → arguing over every borderline case | an explicit "change" corridor of 20–40 with a rebuild plan |
| Thresholds invented after launch | thresholds get fitted to the already-known result | thresholds fixed at step 8, before the beta, and wired into D001 |
| A compound stop replaced by a single metric | "few paying users but high activation" would read as success | stop = paying < 20 **and** activation < 35% |

## How to pick the metric and the base

The order that works in practice:

1. **The metric comes from the brief's axis.** In the demo the axis is "growth of paying users and
   ARR", so the main validation metric is paying subscribers (an NSM proxy) and MRR is the companion
   revenue metric. A metric unrelated to the axis is decoration.
2. **The base is the most honest one available.** Priority: your own history (before/after) → a
   controlled experiment → an external benchmark → a model. If only a model is available, it is
   explicitly flagged (in the demo, the synthetic funnel [S008] with `origin=synthetic` and the caveat
   "a method, not a forecast"), not passed off as "market expectations".
3. **The window follows the decision cycle.** The demo's 90 days are 12 weekly funnel reviews: enough
   for churn and conversion to show themselves, short enough not to miss the market window.
4. **Thresholds derive from the base, not from ambition.** The "50–60 paying" target is derived from
   the model curve, and the thresholds (≥ 40 / 20–40 / < 20) from the target zone with a margin for
   model error.

## The link to the model and sensitivity

The validation plan does not live apart from the economics: the continue/change/stop thresholds are
consistent with the unit model [C016], and the plan's robustness with the sensitivity analysis in the
`unit_economics.xlsx` workbook (the "Sensitivity" sheet). Questions the workbook answers:

| Question | Where in the workbook |
|---|---|
| At what paying churn does LTV/CAC fall below 3? | Unit economics · Sensitivity |
| How many paying users cover the ~$1.5K/mo fixed costs? | Unit economics (break-even ≈ 69) |
| What happens to MRR by week 12 if conversion is below the model's? | Input (ARPU, conversion, growth) |

The formulas recalculate on open (Excel / Numbers / LibreOffice) — the leader can run "what if
conversion is 1.5%?" without the agent.

## The checklist before closing step 8

- [ ] Is the main metric tied to the brief's comparison axis (paying, in the demo)?
- [ ] Is the comparison base named and honest (or is its absence explained)?
- [ ] Is the observation window tied to the decision cycle and split into checkpoints (weekly, in the demo)?
- [ ] Does every counter-metric have a number and a red-team objection as its source?
- [ ] Three outcomes (continue/change/stop) with numeric thresholds, with "stop" saying what happens next?
- [ ] Do the thresholds match the future `--metric`/`--trigger` of decision D###?
- [ ] Does `pfs check` pass (all 5 sections in place)?

## The validation metric ≠ the success metric

The success metric (the brief's axis) and the validation metric often coincide, but their roles differ:

| | Success metric | Validation metric |
|---|---|---|
| Question | "what do we want the strategy to achieve?" | "how will we know we got the promised thing?" |
| Horizon | quarters/years | the experiment window (12 weeks, in the demo) |
| Changes | when the strategy changes | fixed before launch |
| In the demo | growth of paying users and ARR [C019] | paying ≥ 40 by week 12 + activation ≥ 50% + churn ≤ 10% |

In the demo the axis is "growth of paying users and ARR", while the validation metric is broken into
three concrete numbers with a date: not different things — the goal translated into measurement language.

## What to do when the observation window ends

The 90-day window closes — what the process says next:

1. Reconcile fact with model: paying/activation/churn by week against the [S008] curve and the 2–5% benchmark.
2. Apply the criteria: ≥ 40 → scale and the DE/ES/PT-BR wave; 20–40 → rebuild tiers/pricing;
   < 20 with activation < 35% → shut down the commercial branch (option E).
3. Check the counter-metrics: even with "continue", a GitHub-stars drop > 30% or GDPR complaints > 5
   require a communication revision of the opt-in story.
4. Record the decision's revision: `pfs decision rebase --id D001 --note "fact: …"` — the 2027-02-10
   date is either confirmed or replaced by a new decision; both versions' history is preserved.

There are no empty outcomes: every result falls into a pre-described branch — that is the point of
criteria written before launch.

## How it connects to the rest of the process

- **Strategy (04/05)** promises an effect → **the validation plan (06)** says how and when to verify it.
- **Red team (step 5)** produces objections → they become counter-metrics and falsifiers.
- **The decision (D###)** carries the `--metric` and `--trigger` from 06 → monitoring watches the dates
  (see [[Decisions-and-Monitoring-EN]]).
- **Model per task:** `validation_plan` — balanced, effort high (see [[Routing-and-Models-EN]]).

## Method cards

The step's mandatory cards: `M-ab-testing` (the full A/B cycle, MDE, sample size; alternatives when the
classic test is impossible), `M-success-metrics` (NSM, the metrics tree, AARRR, OKR). Search:
`pfs kb search "A/B testing"`, `pfs kb search "counter metrics"`.

See also: [[Demo-CVStart-EN]] · [[Decisions-and-Monitoring-EN]] · [[Knowledge-Base-EN]] ·
[[Workflow-Walkthrough-EN]]
