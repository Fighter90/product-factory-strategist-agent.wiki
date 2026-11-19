# Demo-CVStart-EN — Full run: the CVStart strategy

> 🇷🇺 Русская версия: [[Demo-CVStart]]

> **Note:** this is the previous demo (archive). The current demo project — the customer brief
> "Connection for loved ones": [[Demo-Connection-Loved-Ones]].

> Source of facts: `projects/демо/` in the repository — `outputs/` (REPORT.md, SIX_PAGER_RU/EN, 00…07),
> `claims.jsonl`, `decisions.jsonl`, `log.jsonl`, `state.json`. Everything below is reproducible with the
> commands in "Verify it yourself" — this is a snapshot of the demo project files, not a retelling from memory.

## The assignment

The founder's request (verbatim, from the six-pager): **"Design a commercial version of cvstart.org
(an open-source AI resume builder and job search) and a strategy to take it to market worldwide."**
Product: https://cvstart.org, repository: https://github.com/Fighter90/career-ops-ui.

The leader's answers to the intake questions (recorded in `state.json` and `00_brief.md`):

| Intake question | Answer |
|---|---|
| What decision are we making? | Choice of a commercialization strategy and global GTM (compare meaningfully different options: hosted SaaS / B2B licenses / open-core / status quo / shut down) |
| What counts as success (comparison axis)? | Growth of paying subscribers and ARR of the hosted version |
| Hard constraints? | The open-source core stays MIT and free; solo developer; do not break the trust of the local/private mode |

**The product** [C001][C004]: a dashboard over an AI job-search pipeline — scanning ~129 job boards,
AI fit-scoring of every vacancy 0.0–5.0 against the user's resume, CV Studio (JD-targeted tuning,
humanize, ATS bullets), PDF/DOCX export, cover letters, an auto pipeline, an application tracker with
follow-up cadence, a job map, mock interviews. 100% local (data stays with the user), 18 BYOK LLM
providers + keyless mode, 19 UI languages, ~7,602 automated tests, MIT license. No monetization:
"$0 forever", no public hosting [C002][C003].

## The run in numbers

| Parameter | Value |
|---|---|
| Steps completed | 12 (0 → 11), progress marker `Step N/12`; step 11 (monitoring) is open |
| Sources | **10 (S001–S011)**: product site and README [S001][S002], market digests [S004–S007], synthetic data [S008–S010], the leader's decision [S011] |
| Claims | **20 (C001–C020)**: 12 facts, 4 hypotheses, 4 assumptions — with evidence grade A–D |
| Synthetic data | 2 AI interviews + a funnel model — `origin=synthetic`, **hypotheses only, not facts** [S008–S010] |
| Red team | **20 hits: 15 objections + 5 hidden assumptions** — built into mitigations and validation thresholds |
| Options | 5 meaningfully different (A–E), including "keep as is" and "shut down the commercial branch" |
| Review | `pfs check --strict` = **100/100**, 0 errors, 0 warnings |
| Decision | **D001**: commitment "hosted beta by 2026-12-15", review on 2027-02-10 |
| Artifacts | SIX_PAGER_RU/EN (.md/.pdf/.docx), REPORT.md, 4 Excel workbooks, `00…07_*.md` |

## The 12 steps: what happened and which artifacts remain

| # | Step | What was done | Artifact |
|---|---|---|---|
| 0 | intake | 3 questions to the leader: decision, comparison axis, constraints; the human confirmed the brief | `outputs/00_brief.md` |
| 1 | sources | Registration of 10 sources: site, README, market digests, synthetic data, leader's answer | `sources/S###.md`, `sources.jsonl` |
| 2 | research | A plan of 6 solution-changing questions; 20 claims with types and grades | `outputs/01_research_plan.md`, `claims.jsonl` |
| 3 | discovery | 2 synthetic AI interviews (Sarah 32, Austin; Markus 35, Berlin) → **hypotheses** [C017][C018] | `interviews/synthetic/`, "Segments" section in 02 |
| 4 | situation | Known/gaps/contradictions: "100% local" [C001] vs a commercial cloud; the hosted version does not exist — no metrics for it | `outputs/02_situation.md` |
| 5 | options | 5 options A–E + red team (20 hits) + a comparison table along the ARR axis | `outputs/03_options.md` |
| 6 | choice | The leader chose **B — hosted freemium SaaS** [C019][S011] | answer in `state.json` |
| 7 | strategy | Product strategy (three tiers, opt-in cloud, language waves) + comms strategy ("Open source. Local-first. Honest pricing.") | `outputs/04_…`, `outputs/05_…` |
| 8 | validation | 90 days of beta: continue / change / stop with numeric thresholds and counter-metrics | `outputs/06_validation_plan.md` |
| 9 | review | `check --strict` 100/100; independent assessment by evidence-auditor; six-pager RU/EN + 4 Excel workbooks | `outputs/07_quality_review.md`, `SIX_PAGER_*.md/pdf/docx`, `attachments/` |
| 10 | decision | D001 recorded (grounds C019, C013, C014, C016, C005, C006); the human approved it | `decisions.jsonl` |
| 11 | monitoring | Open: `pfs decision due` watches commitment K1 and the review date | `state.json` |

A step-by-step teardown of the internals of step 5 (options) is on [[Workflow-Walkthrough-EN]].

## Market evidence (what the research found)

| Fact | Number | Basis |
|---|---|---|
| Resume builders market | a **$1.2–2.4B** estimate range (2024–2025) — aggregators disagree by up to 2×, hence the range | [S006][C005] |
| AI resume segment | **CAGR 13.1%** ($1.3B → 1.47B) | [S006][C005] |
| Online recruitment | **$37.97B** (2025), 7.1% CAGR to 2033 | [S007][C011] |
| ATS | $2.5–3.3B, +12.3%; **98% of Fortune 500** use ATS | [S007][C008] |
| Competitors | **7 direct players** (Zety, resume.io, Novoresume, Kickresume, Enhancv, Teal, Rezi): freemium, **$8–40/mo**, aggressive auto-renewals | [S004][C006] |
| Competitor languages | narrow coverage: **EN+5** (Kickresume — 6 UI languages; Enhancv/Teal/Rezi — EN only) | [S004][C007] |
| Trend | **31–74%** of job seekers already use AI in their search (2025–2026 surveys); 1.2M+ Kickresume AI users | [S005][C009][C010] |
| Price anchor | LinkedIn Premium Career $39.99/mo (US, 2026); Jobscan $49.95/mo | [S007][C002] |

Honest gaps recorded in 02_situation.md: hosted-funnel conversions are unknown (the hosted version
does not exist; the synthetic model [S008] is a method illustration); real per-user LLM inference costs
are unmeasured; willingness to pay in non-EN segments is a hypothesis; the solo-developer workload
estimate was not performed.

## Options A–E and the red-team hits

| Option | Essence | ARR in 12 months (model) | Sharpest red-team hit |
|---|---|---|---|
| A. Status quo | free local OSS without a commercial version | $0 | Zero on the goal axis; MIT lets a fork monetize your work (the WordPress/WP Engine precedent); the asset stagnates within 12–24 months [C005] |
| **B. Hosted freemium SaaS** | cloud, global: **Free BYOK / Pro $12 / Unlimited $29** | **$35–105K** [C016][S008] | PII/GDPR and scraping liability shifts to the developer; "$0 forever" is a public promise; freemium conversion 2–5% [C020]. **Chosen, with mitigations** |
| C. B2B white-label | licenses to universities and career centers | $24–60K [C020] | A sales motion mismatched to a solo founder: RFPs, SOC2, 6–18-month cycles; the niche is owned by vertical vendors (Handshake, Symplicity, VMock) |
| D. Dual-license | enterprise self-host + ATS integrations | $10–50K [C020] | Legally impossible on top of MIT: rights already granted to everyone, forever; ATS vendors are employer tools, not candidate tools |
| E. Shut down commerce | stays a non-commercial OSS | $0 | Abandoning the asset at the market's widest window; a "non-commercial forever" pledge blocks future monetization (the Audacity case) |

Hidden assumptions the red team extracted per option (5 total): locality is not necessarily the choice
driver for a mass user; the OSS-enthusiast audience is unlikely to buy subscriptions en masse; there is
no unserved demand for white-label in B2B (BYOK in enterprise is a usability failure); enterprises do
not pay for what is already free under MIT; communities do not "self-sustain" — fewer than 1% of OSS
users ever contribute.

Mitigations built into the chosen option B (not "noted and forgotten"):

1. **BYOK free tier** — the user brings their own LLM key: zero inference cost on free (removes the "money is against us" hit).
2. **Opt-in cloud on top of the local MIT core** — the cloud is a choice, not a requirement (removes the "trust collapse" hit).
3. **Honest pricing without auto-renewals** as positioning [C014] (against the competitors' pattern [C006]).
4. **Stop-loss thresholds from the validation plan** — the stop-loss is wired into decision D001.

## Unit economics (a model on assumptions [C016])

| Metric | Value | How derived |
|---|---|---|
| ARPU | **$29** | the paid Unlimited tier |
| Variable costs | 25% (inference + infra) | demo assumption |
| Contribution margin | **CM $21.75** | $29 × 75% |
| Paying churn | 8%/mo | demo assumption |
| LTV | **≈ $271.88** | CM / churn |
| CAC | $60 | SEO / Product Hunt / communities |
| LTV/CAC | **≈ 4.5** | CAC payback ≈ 2.8 months |
| Break-even | **≈ 69 paying users** | fixed costs ≈ $1.5K/mo |

This is a model on declared assumptions, not a fact about the future: the hosted version has no real
costs — it does not exist yet. Sensitivity to the assumptions is computed in the `unit_economics.xlsx`
workbook (the "Sensitivity" sheet) — the same place that shows at which ARPU/churn/CAC the economics
stop converging.

### The synthetic funnel — a method, not a forecast

Source S008 is a CSV generated by `projects/демо/analysis/gen_synthetic.py` (seed=7, reproducible),
registered with `origin=synthetic`. By week 12 the model shows **53 paying users and $1,537 MRR**.
The tool refuses to record a fact on synthetic data — it yields hypotheses and serves as the comparison
base for the validation plan ("model vs fact", week by week). This demonstrates **how** the comparison
will happen, not a prediction of the outcome.

## The validation plan: thresholds and counter-metrics (90 days)

| Criterion | Week-12 threshold | Action |
|---|---|---|
| **Continue** | **paying ≥ 40**, activation ≥ 50%, churn ≤ 10% | scale channels, open the DE/ES/PT-BR language wave, prioritize Unlimited for non-EN waves |
| **Change** | **paying 20–40** | rebuild tiers/pricing ($19?), strengthen activation onboarding |
| **Stop** | **paying < 20 with activation < 35%** | the commercial branch closes; the project stays OSS (option E); resources go to the community |

Week-12 expectation: 50–60 paying (model: 53), MRR ≥ $1,500, activation ≥ 50% of signups [S008].

Counter-metrics (what must NOT happen while the goal grows):

| Counter-metric | Stop signal | Origin |
|---|---|---|
| GitHub stars/forks | a drop > 30% after the cloud announcement | red team B2 ("trust collapse") |
| Privacy/GDPR complaints | > 5 requests | red team B1 ("PII on the developer") |
| Free-tier inference cost | > $200/mo | the free-tier economics break |
| Beta NPS | < 30 while signups grow | "growing garbage" |

The design of these thresholds — [[Validation-Plans-EN]].

## Decision D001 (from `decisions.jsonl`)

```json
{
  "id": "D001",
  "title": "CVStart commercial version: hosted freemium SaaS, global",
  "decision": "Run option B: hosted freemium SaaS (Free BYOK / Pro $12 / Unlimited $29)
              with an opt-in cloud on the local MIT core, honest pricing without auto-renewals,
              and language waves EN → DE/ES/PT-BR → JA/ZH; a 90-day beta with thresholds from 06",
  "owner": "CVStart solo developer (project leader)",
  "grounds": ["C019", "C013", "C014", "C016", "C005", "C006"],
  "metrics": [{"name": "hosted-beta paying users", "baseline": "0", "target": ">=40", "by": "2027-02-10"}],
  "review": {"date": "2027-02-10", "triggers": ["paying < 20 at week 12 with activation < 35% ->
              shut down the commercial branch (option E); GitHub stars drop > 30% after the cloud
              announcement -> rebuild the opt-in communication"]},
  "commitments": [{"id": "K1", "what": "hosted beta in 3 EN geos (US/EU)",
                   "owner": "solo developer", "due": "by 2026-12-15", "status": "open"}]
}
```

How a D### record is structured and what happens to the decision afterwards — [[Decisions-and-Monitoring-EN]].

## The strategies (step 7) — in brief

Product (04): three tiers (Free BYOK — 3 resumes/mo; Pro $12 — cloud AI; Unlimited $29 — 129-board
scan + auto pipeline + tracker) · opt-in cloud on the local core · honest pricing · language waves
EN → DE/ES/PT-BR → JA/ZH (each after the previous wave's conversion is confirmed) · an open ATS-scoring
methodology (98% of F500 use ATS [C008] → transparency as trust). Conscious rejections: no B2B
white-label (C), no dual-license (D), no "guaranteed ATS pass" promise, no disabling the local mode.

Comms (05): the key message **"Open source. Local-first. Honest pricing."**
The "promise → proof" table — every promise is backed by a product mechanic:

| Promise | Proof in the product | Basis |
|---|---|---|
| Open source | MIT, public repository, ~7,602 automated tests | [S002] |
| Private by default | local mode, data stays with the user | [C001] |
| Honest pricing | tiers without auto-renewals, one-click cancel | [C019] |
| ATS-ready resumes | an open methodology of ATS checks | [C008] |
| Your AI, your rules | 18 BYOK providers + keyless mode | [C001] |

## Review: quality control (step 9)

- `pfs check --strict`: **100/100**, 0 errors, 0 warnings — numbers are tagged, 5 options present,
  "keep as is" present, links alive, all 5 sections of the validation plan in place.
- Independent assessment (the evidence-auditor subagent): facts ≠ hypotheses maintained (synthetic
  data flagged, market estimates given as ranges), the red team integrated (20 hits), the promise
  table closed, the RU/EN six-pagers consistent (a detailed committee text: data → reasoning → calculation → conclusion; no screenshots; method — knowledge/templates/SIX_PAGER_PROMPT.md).
- Limitations stated honestly (07): the hosted version does not exist — the model rests on
  assumptions; market figures are aggregators that disagree by 2×; synthetic data — hypotheses/method;
  the assessment was performed by the agent; no external human review was done.

## Mistakes along the way (honestly)

The run is not a seam-free showcase. What went wrong and how it showed up in the artifacts:

| What happened | How it was caught | What changed |
|---|---|---|
| Resume-market estimates from different aggregators disagreed **by up to 2×** ($1.2B vs $2.4B) | cross-checking sources [S006] at the sources/research steps | the report carries a **range** explicitly labeled "estimates disagree by 2×" instead of one "convenient" number |
| **Source numbering shifted** during registration (an extra source landed between S003 and S004) | `pfs source list` showed the mismatch against the draft order | claim tags were **rebound** to the actual IDs — the source→claim registry stayed correct |
| Some **[C###] links in the documents drifted** after claim wording was refined | the `pfs check` auto-gate and a line-by-line diff of REPORT.md against `claims.jsonl` | mismatches fixed before the review step; the final `check --strict` is 100/100 |

Lesson: the registries (S###/C###) and `pfs check` exist precisely so that such drift is caught
mechanically rather than by vigilance.

## The registry: sources and claims

Sources (the full table is Appendix B in REPORT.md):

| ID | What it is | Origin |
|---|---|---|
| S001–S002 | the cvstart.org site and the career-ops-ui README | own |
| S004–S007 | market digests: competitor pricing, AI usage, the resume market, job boards/ATS | public |
| S008–S010 | the synthetic funnel + 2 AI personas (Sarah, Markus) | **synthetic — hypotheses only** |
| S011 | the leader's answer: option B with mitigations | own |

Claims C001–C020 by type: **12 facts** (product, languages, market, competitors, trends), **4 hypotheses**
(the unoccupied niche C013, honest pricing C014, willingness to pay C017/C018 — from synthetic data),
**4 assumptions** (the assignment frame C015, the unit model C016, the committee's choice C019, model
forks C020). Every fact has a source and an A–D evidence grade; the agent's own conclusions are recorded
as `inference` with links to their grounds.

## Artifacts

`projects/демо/outputs/`:

| File | What it is |
|---|---|
| `00_brief.md` … `07_quality_review.md` | the eight step documents |
| `REPORT.md` | the full report: brief → plan → situation → options → strategies → validation → review + the C/S/D registries |
| `SIX_PAGER_RU.md/.pdf/.docx`, `SIX_PAGER_EN.md/.pdf/.docx` | the committee six-pager (FAQ-1…6), two languages, detailed reasoning and calculations (no screenshots) |
| `attachments/*.xlsx` | 4 formula-driven workbooks: unit_economics, growth_model, cohort_retention, market_sizing — recalculate on open |
| `img/` | product screenshots RU/EN |

Registries: `claims.jsonl` (20 claims), `decisions.jsonl` (D001), `log.jsonl` (the action log),
`state.json` (step monitoring). Synthetic data: `interviews/synthetic/`, `analysis/gen_synthetic.py`,
`analysis/synthetic_funnel.csv`.

## Verify it yourself

```bash
git clone https://github.com/Fighter90/product-factory-strategist
cd product-factory-strategist

python3 -m tools.pfs use демо          # switch to the demo project
python3 -m tools.pfs status            # step monitoring, the step log
python3 -m tools.pfs next              # what needs deciding now: commitment K1, review 2027-02-10
python3 -m tools.pfs decision due      # commitments and review dates
python3 -m tools.pfs source list       # 10 sources S001–S011
python3 -m tools.pfs claim list        # 20 claims C001–C020 with types
python3 -m tools.pfs --project демо check --strict   # 100/100

open projects/демо/outputs/REPORT.md          # the full report with registries
open projects/демо/outputs/SIX_PAGER_EN.md    # the committee six-pager
```

See also: [[Demo-CVStart]] · [[Validation-Plans-EN]] · [[Decisions-and-Monitoring-EN]] ·
[[Workflow-Walkthrough-EN]] · [[Comparison-with-chat-EN]] · [[Compliance-EN]]
