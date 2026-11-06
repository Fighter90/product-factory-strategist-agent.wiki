# Decisions-and-Monitoring-EN — decisions and monitoring (D###)

> Sources: AGENTS.md (steps 10–11, rule 2), `docs/HELP.md` (section 9), the `M-decision-daci` method
> card, CLI: `pfs decision add|due|list|status|done|rebase`. Russian version: [[Decisions-and-Monitoring]].

## Why decisions are records

A strategy document ends with a recommendation. But the leader's work does not end there: the decision
has to be made, its grounds recorded, an owner assigned, a metric and a review date agreed — and then
you must not forget to come back. A regular chat forgets all of it together with the context window.
In this agent, decisions are machine-readable records in `projects/<slug>/decisions.jsonl`, linked to
the claim registry, plus monitoring (`pfs decision due`) that reminds you about deadlines on its own.

## The fields of a D### record

| Field | Meaning | Example (from D001) |
|---|---|---|
| `--title` | the decision's name | "CVStart commercial version: hosted freemium SaaS, global" |
| `--decision` | the essence: what exactly was decided | "Run option B: Free BYOK / Pro $12 / Unlimited $29, opt-in cloud…" |
| `--owner` | who is accountable | `CVStart solo developer (project leader)` |
| `--grounds` | grounds — claim IDs C### | `C019,C013,C014,C016,C005,C006` |
| `--metric` | a metric "baseline → target @date" | `hosted-beta paying users: 0 -> >=40 @2027-02-10` |
| `--review` | the scheduled review date | `2027-02-10` |
| `--trigger` | the early-review trigger | "paying < 20 at week 12 with activation < 35% → shut down the commercial branch" |
| `--commit` | a commitment "what\|who\|when" → gets a K### ID | `hosted beta in 3 EN geos\|solo developer\|by 2026-12-15` |

```bash
pfs decision add --title "…" --decision "…" --owner "CPO" --grounds C001,C007 \
  --metric "Retention M1: 38% -> 45% @2027-01-01" --review 2027-01-01 \
  --trigger "M1 < 40% for two months in a row" --commit "Run a pilot|PM|2026-12-01"
```

Rules:

- Grounds are claim IDs only, not "general opinion". If a claim goes stale, the decision will see it.
- The human **approves** the decision (step 10 is a mandatory pause); the agent prepares the record
  and the guarantees.
- A metric always carries a date: "0 → ≥40 @2027-02-10", not "grow it".

## The decision lifecycle

```
accepted ──► commitments K### with due dates ──► pfs decision due ──► done / rebase
    │                                               │
    └── trigger or review date ◄────────────────────┘
```

1. **accepted** — the decision is approved by the human at step 10 and written to `decisions.jsonl`.
2. **Commitments (K###)** — concrete actions "what | who | when". In D001 it is K1 "hosted beta in
   3 EN geos by 2026-12-15", status `open`.
3. **Monitoring** — `pfs decision due` in every "what needs deciding now": overdue commitments,
   approaching review dates, decisions standing on **stale grounds**. The monitoring step gate:
   `pfs decision due` is empty.
4. **Closing** — `pfs decision done --id D001 --commitment K1` closes a commitment; the decision
   stays in history with a date and outcome.
5. **Rebase** — if the decision's grounds went stale, `pfs decision rebase --id D001 --note "…"`
   records the re-examination on new grounds (without rewriting history retroactively).

```bash
pfs decision due [--on 2027-01-01]            # a summary + hints on which conclusions to re-read
pfs decision done --id D001 --commitment K1   # close a commitment
pfs decision list | status | rebase --id D001 --note "…"
```

`pfs next` collects everything together: the current step, the human's pending input, commitments,
reviews, open questions. The SessionStart hook feeds `decision due` into every new chat — a decision
is not "lost" between sessions.

## Revising conclusions when new data arrives (revision flow)

New data changes not only the picture but also already-made decisions. The chain:

1. **A new/updated source:** `pfs source add <url|file>` or `pfs source refresh S###` (a sha256
   delta; the old version goes to backup; impact over the claims on it is computed automatically).
2. **A changed claim:** `pfs claim supersede --id C005 "new wording" --reason "…" --source S012`
   (the old one is not deleted — the history is visible: what it was, why it changed, when) or
   `pfs claim retract --id C005 --reason "…"`.
3. **Damage assessment:** `pfs impact C005` — which **conclusions → document lines → decisions**
   are affected.
4. **Rebinding conclusions:** `pfs claim rebase [--id C010]` — redirect conclusions to the replacement
   grounds; retracted grounds require a substantive re-examination.
5. **Stale decisions:** `pfs decision due` shows decisions resting on inactive claims — they must be
   re-read and `rebase`d or revisited from scratch.

`pfs check` catches document references to retracted/superseded claims — a document will not "forget"
that its ground has gone.

```mermaid
flowchart LR
  NEW["new data<br/>source add / refresh"] -->|"supersede / retract"| IMP["pfs impact<br/>claim → conclusions → lines → decisions"]
  IMP --> REV["revision<br/>claim rebase · rework conclusions"]
  REV --> DEC["D###: grounds updated<br/>decision rebase"]
  DEC --> DUE["pfs decision due<br/>commitments and dates"]
  DUE --> DONE["done / another revision"]
```

## A revision walkthrough on a demo example: "what if assumption C016 collapsed?"

The demo's unit model [C016] (ARPU $29, variable costs 25%, CAC $60, churn 8%) is an assumption the
option economics and decision D001 rest on. The typical "new data arrived" scenario looks like this:

```bash
# 1. A new source (say, a real measurement of inference costs)
pfs source add <url>                          # → S012

# 2. The old assumption is superseded (history preserved)
pfs claim supersede --id C016 \
  "ARPU $29; variable costs 40% (beta measurement, S012); CAC $75; churn 12%" \
  --reason "measured over the first beta weeks" --source S012

# 3. Who is affected?
pfs impact C016
# → conclusions built on C016 (the economics in 03/04, REPORT.md tables,
#   the thresholds in 06_validation_plan.md, decision D001)

# 4. Conclusions are rebound to the new version of the assumption
pfs claim rebase

# 5. The decision: revisit or confirm?
pfs decision due
# → D001 flagged as standing on a stale ground
pfs decision rebase --id D001 --note "recomputed: LTV ≈ $181.25, LTV/CAC ≈ 3.0 — the beta continues,
stop thresholds untouched"
```

Note what is absent here: nowhere does one need to "remember" where the assumption was mentioned.
The graph source → claim → conclusion → line → decision lives in the registries; `impact` reads it.

## FAQ

| Question | Answer |
|---|---|
| How does D### differ from C###? | C### is a claim ("the market is $1.2–2.4B"), D### is a decision made on claims ("we run option B"). A decision references claims (grounds), not the other way around. |
| What if a commitment is overdue? | `pfs decision due` shows the K### with the overdue date — the item stays until closed or rescheduled. |
| Can a decision be edited retroactively? | No. A change is a new revision: `decision rebase --note "…"` or a new record; the old one stays with its date and reason. |
| What does a new chat see? | The SessionStart hook feeds `pfs status` + `decision due` — the decision context is restored from files, not from model memory. |
| Is a D### mandatory? | Yes for step 10: the step's gate is a human-approved record with grounds, a metric and a review date. |

## Example: D001 from the CVStart demo in full

The full record from `projects/демо/decisions.jsonl`:

| Field | Value |
|---|---|
| id | D001 |
| title | CVStart commercial version: hosted freemium SaaS, global |
| decision | Run option B: hosted freemium SaaS (Free BYOK / Pro $12 / Unlimited $29) with an opt-in cloud on the local MIT core, honest pricing without auto-renewals, and language waves EN → DE/ES/PT-BR → JA/ZH; a 90-day beta with thresholds from 06_validation_plan |
| owner | CVStart solo developer (project leader) |
| grounds | C019 (the leader's choice with mitigations), C013 (the unoccupied niche), C014 (honest pricing), C016 (the unit model), C005 (the market), C006 (competitors) |
| metric | hosted-beta paying users: 0 → **≥40** by **2027-02-10** |
| review | **2027-02-10** |
| triggers | paying < 20 at week 12 with activation < 35% → shut down the commercial branch (option E); GitHub stars drop > 30% after the cloud announcement → rebuild the opt-in communication |
| commitment K1 | hosted beta in 3 EN geos (US/EU) · solo developer · by 2026-12-15 · `open` |
| created / status | 2026-11-06 · accepted |

What matters here structurally:

- **Triggers = validation thresholds.** D001 does not float in the air: its stop trigger is the same
  numbers as in `06_validation_plan.md` (paying < 20 with activation < 35%). The validation plan and
  the decision are wired together mechanically.
- **Grounds are specific C###s.** If a new competitor appears tomorrow, Jobscan changes its price,
  or the unit-model assumptions [C016] are refuted — `pfs impact C016` shows D001 is affected, and
  `pfs decision due` reminds to re-examine it.
- **A commitment with an owner and a date.** K1 is not "we should probably launch a beta" but "a
  hosted beta in 3 EN geos, solo developer, by 2026-12-15". Overruns are visible in `pfs decision due`.

How it looked in the run: step 10 — the leader approved D001 (a mandatory pause), the record was
created, `pfs step decision done --next "monitor the beta and commitments: pfs decision due"`.
The demo has lived on the monitoring step since — see [[Demo-CVStart-EN]].

## The leader's quick checklist

- [ ] Is the decision recorded with `pfs decision add`, with C### grounds, an owner, a metric and a review date?
- [ ] Does every commitment K### have "what | who | when"?
- [ ] Are the early-review triggers numeric and identical to the validation thresholds?
- [ ] Is `pfs decision due` empty (or do you know what to do with every item)?
- [ ] On new data: source refresh → claim supersede → `pfs impact` → rebase → revisit the decision?

See also: [[Validation-Plans-EN]] · [[Demo-CVStart-EN]] · [[CLI-Reference]] · [[Architecture-EN]]
