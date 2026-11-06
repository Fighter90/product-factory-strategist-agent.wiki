# Routing-and-Models-EN — Routing and models

> 🇷🇺 Русская версия: [[Routing-and-Models]]

> Source: `config/models.json`, `AGENTS.md` §4, `docs/HELP.md` §10. The "model per task" principle:
> cheap models for template operations, strong ones for synthesis and attack. The code and the
> agent's instructions read **only** `config/models.json` — switching a profile requires no code edits.

## 1. Request routing scenarios (pfs route)

Before work starts, `pfs route ["request"]` classifies the request into one of **6 scenarios**:

| Scenario | What the request is about |
|---|---|
| `retention` | retention: "why is retention dropping", churn |
| `go_to_market` | market entry: launch, GTM, channels |
| `messaging` | communications: "what do we tell the audience" |
| `monetization` | monetization: pricing, plans, payment models |
| `growth` | growth: drivers, funnel, scaling |
| `keep_or_kill` | shut down or keep the direction |

Output: scenario → required maps per step → per-step model plan.
Gate: confidence **≥ medium**, otherwise a clarifying question to the owner. Ways to correct:

```bash
pfs route "why is premium-plan retention dropping"
pfs route "request" --override go_to_market   # force a scenario
pfs route --economy                           # economy mode (below, §4)
```

When `route` returns low confidence, the `router` subagent (haiku) classifies cheaply: the answer is
strictly `scenario: …; confidence: …; why: …; ask: …` ([[Subagents-EN]]).

## 2. Model profiles (profiles)

| Profile | For which environment | fast | balanced | deep | frontier |
|---|---|---|---|---|---|
| `claude` (active) | Claude Code / Agent SDK | claude-haiku-5-5 | claude-sonnet-5-5 | claude-opus-5-5 | claude-fable-5-1 |
| `cursor-mixed` | Cursor / Windsurf / Copilot — fill in your plan's models | haiku | sonnet | opus | opus |
| `ru-local` | Russian providers (GigaCode/Kodik) — fill in your provider's models, add prices to `pricing.json` | GigaChat-2-Lite | GigaChat-2-Pro | GigaChat-2-Max | GigaChat-2-Max |

```bash
pfs models              # table: which model solves which task
pfs models pick options # the concrete model for a task
pfs models use ru-local # switch profile
pfs models sync         # write the models into Claude Code subagent frontmatter
```

`pfs models sync` rewrites `model:` in `.claude/agents/*.md` from the active profile: haiku tasks —
`router`/`evidence-auditor`/`synthetic-respondent`; sonnet tasks — `researcher`/`data-analyst`/
`ux-analyst`/`comms-strategist`; opus — `red-team`. Profiles can be switched freely; project state
does not depend on the models.

## 3. Matrix "task → tier → why" (tasks)

| Tier | Task | Effort | Why (from `config/models.json`) |
|---|---|---|---|
| **fast** | `route` | low | classifying the request into 6 scenarios — template selection among options |
| **fast** | `extract` | low | extract claims and numbers with quotes; cheap bulk pass |
| **fast** | `classify_claim` | low | fact/hypothesis/forecast — classification by given features |
| **fast** | `judge` | medium | rubric scoring; escalates to balanced on a contested score |
| **fast** | `synthetic_respondent` | low | role-played answers for hypothesis search; no evidentiary weight, so no expensive model |
| **balanced** | `desk_research` | medium | searching and reading public sources, many tool calls |
| **balanced** | `data_analysis` | high | the script computes (reproducibly), the model plans and interprets |
| **balanced** | `ux_analysis` | medium | screenshot/journey teardown by heuristics, multimodal |
| **balanced** | `interview_analysis` | medium | coding and grouping answers, finding patterns |
| **balanced** | `comms_copy` | medium | message wording against an approved strategy |
| **balanced** | `validation_plan` | high | experiment design by template: metric, baseline, window, counter-metrics |
| **balanced** | `revisit` | medium | revising affected inferences from the `pfs impact` list |
| **deep** | `intake` | medium | understanding a vague request and asking only the important questions; rare |
| **deep** | `situation` | high | synthesizing the picture: what is known, from where, what is unknown |
| **deep** | `options` | high | genuinely distinct options with strong objections — the core of the value |
| **deep** | `red_team` | high | attacking with a different "character"; cheaper to fail here than after the decision |
| **deep** | `strategy` | high | coherent product and communications strategies |
| **frontier** | `final_review` | high | only for decisions with a high cost of error; enabled by the `--critical` flag |

Mapping to process steps: intake — deep; sources/research — balanced (+fast for extract); discovery —
balanced; situation/options — deep; strategy — deep (+balanced for comms); validation — balanced;
review — fast (judge) with escalation; decision/monitoring — balanced. Full table: [[Architecture-EN]] §3.

## Real output of `pfs route` and `pfs models`

```text
$ pfs route "why is premium retention dropping"
Сценарий: retention — Падает удержание / растёт отток (уверенность: medium)
Методические карты (читать в этом порядке): M-product-metrics, M-success-metrics, M-problem-design,
  M-jtbd, M-cjm, M-in-depth-interviews, M-quant-methods, M-unit-economics, M-goals-drivers-bets
Вопросы, которые могут изменить решение:
  - Где в пути пользователя теряется ценность (когорты, шаги воронки)?
  - Это продукт, цена, конкуренты или внешний фактор?
  - Какие сегменты уходят, а какие остаются, и чем они отличаются?
План моделей по шагам:
  intake               claude-opus-5-5      effort=medium
  sources              claude-sonnet-5-5    effort=medium
  research             claude-sonnet-5-5    effort=medium
  situation            claude-opus-5-5      effort=high
  options              claude-opus-5-5      effort=high
  options (red team)   claude-opus-5-5      effort=high
  strategy             claude-opus-5-5      effort=high
```

```text
$ pfs models pick options
{
  "task": "options",
  "tier": "deep",
  "model": "claude-opus-5-5",
  …
}
```

Note that `route` returns not only models but also the **questions that could change the decision** —
that is the input of step 2 (`research`): the research plan is built from them
([[Architecture-EN]] §3).

## 4. Escalation rules (escalation_rules)

Four rules live right in `config/models.json` — the agent does not have to memorize them:

1. **Two consecutive failures.** If `pfs check` reports errors after a step twice in a row — re-run
   the step with a stronger model and record it: `pfs models escalate <task> --reason "…"`.
2. **Borderline judge score.** If `judge` scores within ±1 of the threshold — re-check at balanced.
3. **Long source.** If a source exceeds 150k tokens — run `extract` on fast first, then synthesize
   on deep **from the extracts**, not the full text.
4. **Economy mode.** If the owner asks to save — `pfs route --economy` downgrades deep→balanced for
   situation/options, **except** `red_team`: the attack is cheaper done well the first time.

An escalation is journaled and visible in `pfs cost` — the step's price growth is justified.

What an escalation trail looks like:

```text
step 5 · options: pfs check → 2 errors (option #4 has no "Objections" section, …)
step 5 · options: fix → pfs check → 1 error (repeat)
→ rule 1 fired: the step is re-run with a stronger model
→ pfs models escalate options --reason "check: 2 consecutive errors at deep"
```

Mode boundaries:

- **`--economy` never touches `red_team`** — a deliberate exception in `escalation_rules`: an attack
  done "cheaply" costs more after the decision.
- **`final_review` (frontier) is an optional task** (`"optional": true`): it runs only with the
  `--critical` flag, for decisions with a high cost of error (a market launch, shutting down a
  direction, large investments). Regular runs never spend frontier.
- **Effort (`effort`)** is a hint to the environment on how much to "think": low for template tasks
  (route, extract), high for synthesis (situation, options, strategy, red_team).

## 5. Environments: what works where

| Environment | Process and commands | Skills/subagents | Hooks | MCP |
|---|---|---|---|---|
| Claude Code | fully | yes | yes | pfs + Linear |
| Cursor | `.cursor/rules` | no | no | pfs from `.mcp.json` |
| Codex / OpenCode / Copilot | via `AGENTS.md` | no | no | pfs |
| Lovable | web deck/landing per `docs/lovable-brief.md` | — | — | https://mcp.lovable.dev ([[Lovable]]) |
| Any environment | `pfs status` manually after a break | — | — | — |

In hook-less, subagent-less environments the guarantees do not disappear — `pfs` holds them
([[Architecture-EN]] §4); open the chat with "read AGENTS.md and run `pfs status`"
([[Comparison-with-chat-EN]]).

## 6. Cost (cost)

```bash
pfs cost                                   # project summary: sessions, tokens, USD and ₽
pfs cost --transcript session.jsonl        # a specific Claude Code transcript
pfs cost --since 2026-11-01 --window       # a period
pfs log "Manual deck edit" --human-minutes 15 --usd 0.4    # manual entries for other environments
```

Dedup by `message.id` (subagents included): recounting never doubles the amount; the Stop hook does
it automatically at session end ([[Hooks-EN]]). Prices live in `config/pricing.json`.

## FAQ

| Question | Answer |
|---|---|
| I want a different model for a task | edit the line in `config/models.json → tasks` (or `profiles.tiers`); the code reads nothing else — that is the contract |
| Will switching a profile break projects? | no: project state is files, models are settings. `pfs models use <profile>` only affects subsequent steps and `pfs models sync` |
| When to summon the `router` subagent | only when `pfs route` returned `confidence: low`; otherwise it is an extra call |
| Why is `judge` fast, not a strong model | the rubric is formalized (11 criteria × 0–2); a borderline score escalates per rule 2 — the strong model is spent surgically |
| Does economy mode hurt quality? | deep→balanced on situation/options — yes, it is a risk; that is why `red_team` stays deep and escalations act as the safety net |

## How tasks map onto steps and subagents

| Step ([[Architecture-EN]] §3) | Task from `tasks` | Tier | Who executes |
|---|---|---|---|
| route | `route` | fast | CLI code + the `router` subagent on low |
| 0 intake | `intake` | deep | the main agent |
| 1–2 sources/research | `desk_research`, `extract`, `classify_claim` | balanced / fast | the `researcher` subagent (+fast extracts) |
| 2–3 data | `data_analysis` | balanced | the `data-analyst` subagent |
| 2–4 UX | `ux_analysis` | balanced | the `ux-analyst` subagent |
| 3 interviews | `synthetic_respondent`, `interview_analysis` | fast / balanced | the `synthetic-respondent` subagent + the main agent |
| 4 situation | `situation` | deep | the main agent |
| 5 options | `options` | deep | the main agent |
| 5 options | `red_team` | deep | the `red-team` subagent |
| 7 strategy | `strategy`, `comms_copy` | deep / balanced | the main agent + the `comms-strategist` subagent |
| 8 validation | `validation_plan` | balanced | the main agent |
| 9 review | `judge`, `final_review` (--critical) | fast / frontier | the `evidence-auditor` subagent + the main agent |
| 10–11 decision/monitoring | `revisit` | balanced | the main agent |

The subagents' frontmatter models follow this table and are rewritten by `pfs models sync`.

See also: [[Architecture-EN]] · [[Subagents-EN]] · [[Hooks-EN]] · [[MCP-Server-EN]] · [[Quality-Gates-EN]]
