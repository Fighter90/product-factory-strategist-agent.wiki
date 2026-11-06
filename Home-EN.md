# Product Factory Strategist — Wiki

> 🇷🇺 Русская версия: [[Home]]

An AI agent for a digital product leader: from a vague request (“why is retention dropping,” “who do we sell
the new service to,” “what do we tell our audience”) to a **verifiable** picture of the situation, meaningfully
different options, and aligned product and communication strategies. After a decision is made, the agent keeps
its grounds, tracks commitments, and revisits conclusions when new data arrives.

This is not a program or a bot — it is a **repository folder** you open in an LLM environment (Claude Code,
Cursor, Codex, OpenCode, Windsurf, Copilot). The environment reads `AGENTS.md` (rules and process),
`knowledge/` (method cards), while the `pfs` tool (CLI and MCP server) keeps the research “bookkeeping”:
sources, claims, checks, decisions, and cost.

## The model in numbers

| What | How many | Where to look |
|---|---|---|
| Process steps | **12** (intake → monitoring) | [[Architecture-EN]] · [[Workflow-Walkthrough-EN]] |
| Knowledge cards | **88** (RU) + **16** EN mirrors + `INDEX_EN.md` | [[Knowledge-Base-EN]] · [[Methods-Catalog-EN]] |
| Skills | **120** | [[Skills-EN]] |
| Subagents | **8** | [[Subagents-EN]] |
| Hooks | **5** (scripts in `.claude/hooks/`) | [[Hooks-EN]] |
| MCP tools | **18** | [[MCP-Server-EN]] |
| Tests | **103** (`python3 -m unittest discover -s tests`) | [[Verification]] |
| External dependencies | **0** — Python 3.9+ stdlib only | [[Quick-Setup-EN]] |

The evidence chain: **S###** (sources) → **C###** (claims with a type and strength grade A–D) → **D###**
(decisions with commitments and review dates). A fact without a source cannot be recorded — the code enforces
this, not polite requests. Terminology — in [[Glossary-EN]].

## The 12-step cycle

```
 0. intake ──── brief, ≤3 questions ──── ✋ HUMAN: approves the brief
 1. sources ── S###, allowed_sources
 2. research ─ plan from questions, C###
 3. discovery   personas, JTBD, segments
 4. situation   known / unknown / contradictions
 5. options ─── ≥3 options + red team
 6. choice ──── comparison and a pick   ✋ HUMAN: chooses the option
 7. strategy ── product + comms strategy
 8. validation  metric, baseline, window, counter-metrics
 9. review ──── pfs check + rubric, six-pager
10. decision ── D###, commitments ───── ✋ HUMAN: approves the decision
11. monitoring  deadlines, new data, revision
```

Double Diamond phases: steps 0–4 — Discover/Define, 5–9 — Develop, 10–11 — Deliver.
A full walkthrough with commands — [[Workflow-Walkthrough-EN]].

## Who this is for

| Role | What you get |
|---|---|
| Product leader | an evidence-backed strategy with a validation plan and decision follow-through, not a “growth essay” |
| Product team | a shared language: claims with sources instead of “I feel”, six documents as step artifacts |
| Analyst | `pfs data profile/cohort/funnel/stats` — reproducible calculations tied to C### |
| Community/content lead | a communication strategy with an “promise → proof” table |
| Repo contributor | clear gates: `pfs check --strict`, 103 tests, knowledge cards via PR |

## Demo project: a snapshot

| Parameter | Value |
|---|---|
| Task | a commercial version of cvstart.org and a go-to-market strategy |
| Sources | 10 (S001–S011): product, resume-builder market, competitor pricing, ATS, synthetic data |
| Claims | 20 (C001–C020): 12 facts, 4 hypotheses, 4 assumptions, grades A–D |
| Options | 5 (A–E), including “leave as is” and “shut down” |
| Red team | 20 hits: 15 objections + 5 hidden assumptions |
| Choice | B — hosted freemium SaaS: Free BYOK / Pro $12 / Unlimited $29 |
| Validation plan | 90 days: ≥40 paying continue / 20–40 change / <20 stop |
| Decision | D001: beta in 3 EN geos, review 2027-02-10 |
| Artifacts | six-pager RU+EN (MD/PDF/DOCX), 4 Excel workbooks, `check --strict` 100/100 |

Full walkthrough — [[Demo-CVStart-EN]]; replay the scenario — [[Workflow-Walkthrough-EN]].

## Quick start

```bash
git clone https://github.com/Fighter90/product-factory-strategist.git
cd product-factory-strategist
python3 -m tools.pfs doctor                     # environment: Python, PDF tools, knowledge base
python3 -m unittest discover -s tests           # 103 tests
# open the folder in Claude Code / Cursor / OpenCode and write a task:
# “Paid spam protection is losing subscribers. What do we do, and what do we tell them?”
```

The agent creates the project and drives the process itself; progress shows as `Step N/12 · …`.
You decide at three points: the **brief** (step 0), the **option choice** (step 6), and the **decision
approval** (step 10). After a break, open a new chat — the SessionStart hook feeds the state back;
`pfs next` shows what needs a decision right now. Step by step — [[Quick-Setup-EN]].

---

## Wiki map (EN)

### Getting started
- [[Quick-Setup-EN]] — set up in 5 minutes: clone → doctor → tests → first task → resuming after a break
- [[FAQ-EN]] — 15+ common questions with answers and a troubleshooting table
- [[Troubleshooting-EN]] — 18 cases: symptom → cause → fix
- [[Roadmap-EN]] — development plans: EN knowledge mirrors, integrations
- [[Glossary-EN]] — terms: cycle step, C###/S###/D###, claim types, evidence grades, red team, six-pager
- [[Comparison-with-chat-EN]] — how this differs from a plain LLM chat

### How the agent works
- [[Architecture-EN]] — layers, 12 steps, guarantees enforced in code
- [[Workflow-Walkthrough-EN]] — end-to-end scenario: commands and artifacts per step
- [[Routing-and-Models-EN]] — task routing, model profiles, escalation
- [[Knowledge-Base-EN]] — 88 method cards, BM25 search, EN mirrors and `INDEX_EN.md`
- [[Methods-Catalog-EN]] — card catalog by category with `M-…` IDs
- [[Skills-EN]] — 120 skills: structure, invocation, groups
- [[Quality-Gates-EN]] — what `pfs check --strict` checks and how to reach 100/100

### Components
- [[Subagents-EN]] — 8 subagents: roles and models
- [[Hooks-EN]] — SessionStart / PreToolUse / PostToolUse / Stop
- [[MCP-Server-EN]] — 18 pfs-strategist tools + Linear/Lovable/Rea

### Reference
- [[CLI-Reference-EN]] — full `pfs` reference by command group with examples
- [[Recipes-EN]] — ready-made recipes for typical tasks
- [[Validation-Plans-EN]] — validation plan: metric, baseline, window, counter-metrics, criteria
- [[Decisions-and-Monitoring-EN]] — D###, commitments, `pfs decision due`, revision

### Demo & transparency
- [[Demo-CVStart-EN]] — full walkthrough of the CVStart demo project (six-pager RU/EN, 100/100)
- [[Verification]] — how the build was verified (103 tests)
- [[Changelog]] — version history
- [[Submission]] — v1.0.0 release materials

### Help & safety
- [[Help-RU]] / [[Help-EN]] — full user guides
- [[Compliance-EN]] — safety, data, anti-injection
- [[Security-and-Privacy-EN]] — allowed_sources, `.env`, personal data, synthetic data

---

## Русский раздел

Все ключевые страницы имеют русские версии:

| Раздел | Страницы |
|---|---|
| Начало работы | [[Home]] · [[Quick-Setup]] · [[FAQ]] · [[Troubleshooting]] · [[Roadmap]] · [[Glossary]] |
| Устройство | [[Architecture]] · [[Workflow-Walkthrough]] · [[Routing-and-Models]] · [[Knowledge-Base]] · [[Methods-Catalog]] · [[Skills]] · [[Quality-Gates]] · [[Comparison-with-chat]] |
| Компоненты | [[Subagents]] · [[Hooks]] · [[MCP-Server]] · [[CLI-Reference]] · [[Recipes]] |
| Процесс и результаты | [[Validation-Plans]] · [[Decisions-and-Monitoring]] · [[Demo-CVStart]] · [[Demos]] |
| Безопасность и справка | [[Compliance]] · [[Security-and-Privacy]] · [[Verification]] · [[Help-RU]] · [[Help-EN]] · [[Lovable]] · [[Submission]] |

---

## Links

- Repository: https://github.com/Fighter90/product-factory-strategist
- Documentation site: https://strategyproduct.ru · Interactive demo walkthrough: strategyproduct.ru/demo.html
- Release v1.0.0: https://github.com/Fighter90/product-factory-strategist/releases/tag/v1.0.0

## Where to start

| Your situation | Page |
|---|---|
| “I want it running in 5 minutes” | [[Quick-Setup-EN]] |
| “Explain the terminology” | [[Glossary-EN]] |
| “Something broke” | [[Troubleshooting-EN]] · [[FAQ-EN]] |
| “How is this better than chat?” | [[Comparison-with-chat-EN]] |
| “I want to replay the demo” | [[Demo-CVStart-EN]] · [[Workflow-Walkthrough-EN]] |
| “Show me every `pfs` command” | [[CLI-Reference-EN]] |
