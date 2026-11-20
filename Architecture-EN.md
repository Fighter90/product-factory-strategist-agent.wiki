# Architecture-EN — Agent architecture

> 🇷🇺 Русская версия: [[Architecture]]

> Sources: `docs/ARCHITECTURE.md`, `AGENTS.md`, `docs/COMPLIANCE.md`, `tools/pfs/*.py`.
> Core idea: everything that must be reliable and auditable is moved out of the model's "memory"
> into **deterministic code and files**. A model can forget — code cannot.

## 1. Principle: the environment is the brain, the repo is the rulebook

The LLM environment (Claude Code / Cursor / OpenCode / Codex / Windsurf / Copilot) is the "brain"
and executor: it picks the next action, searches, reads, writes. The repository supplies everything else:

| Component | Where | Count | Role |
|---|---|---|---|
| Rules & process | `AGENTS.md` (+ `CLAUDE.md`, `.cursor/rules/`) | — | 12-step process, evidence rules, command cheat-sheet |
| Procedures | `.claude/skills/` | 120 | step methodologies and applied techniques |
| Helpers | `.claude/agents/` | 8 | roles with restricted tools and their own model — [[Subagents-EN]] |
| Knowledge | `knowledge/` | 111 RU maps + 111 EN mirrors | method maps, templates, quality rubric — [[Knowledge-Base-EN]] |
| Tools with guarantees | `tools/pfs` (CLI + MCP) | 18 MCP tools | source accounting, claim types, checks, state — [[MCP-Server-EN]] |
| Events | `.claude/hooks/` | 5 | session automation, domains, journal, cost — [[Hooks-EN]] |
| Settings | `config/` | 3 files | models, pricing, quality gate — [[Routing-and-Models-EN]], [[Quality-Gates-EN]] |

```
                 ┌──────────────── LLM environment (Claude Code / Cursor / OpenCode…) ──────────┐
 Product owner ⇄ │ AGENTS.md (rules, process) → skills (procedures) → subagents (roles, models) │
                 └───────┬───────────────────────────┬──────────────────────────┬───────────────┘
                         │ CLI / MCP                 │ hooks (events)           │ WebSearch/WebFetch
                         ▼                           ▼                          ▼
            tools/pfs: state · sources · claims · check · impact · decisions · cost · kb ·
                       data · route · models · calc · export · docx
                         │
     ┌───────────────────┼──────────────────────────┬──────────────────────────┐
     ▼                   ▼                          ▼                          ▼
  knowledge/          config/                  projects/<slug>/               docs/
  (maps, templates,   (models, pricing,        sources/ claims.jsonl state.json  (docs)
   rubric, INDEX)      quality_gate)           decisions.jsonl log.jsonl outputs/
```

Nothing lives "in chat memory": resuming in a new session starts by reading files — the SessionStart
hook feeds `pfs status` automatically ([[Hooks-EN]]).

## 2. Agent layers: what lives where, who changes it

Six layers are deliberately separated — mixing instructions with project material, or state with
results, makes the work unauditable:

| Layer | Location | Who changes it | Examples |
|---|---|---|---|
| 1. Permanent instructions | `AGENTS.md`, `CLAUDE.md`, `.claude/agents/`, `.claude/skills/` | methodology owner via PR | evidence rules, process, 102 skills |
| 2. Methodological knowledge | `knowledge/methods/` (111 RU + 111 EN), `knowledge/templates/`, `knowledge/rubrics/`, `knowledge/INDEX.md` | methodology owner via PR | map `M-jtbd`, `comms_strategy.md` template, 22-point rubric |
| 3. Settings | `config/models.json`, `config/pricing.json`, `config/quality_gate.json`, `config/question_blocks.json` | agent owner | which model solves which task; required document sections |
| 4. Project material | `projects/<slug>/sources/` (S###.md + raw/), `interviews/`, `analysis/` | the agent during work | source extracts, transcripts, calculation scripts |
| 5. Task state | `projects/<slug>/state.json`, `claims.jsonl`, `decisions.jsonl`, `log.jsonl`, `costs.json`, `sources.jsonl` | **only via `pfs`** | steps, claim registry, decisions, journal |
| 6. Results | `projects/<slug>/outputs/00…07_*.md`, `REPORT.md`, `attachments/` | agent; human edits | `03_options.md`, six-pager, Excel attachments |

Consequences of the separation:

- A previous agent answer **does not become a fact**: it is stored as an `inference` with grounds
  (C###). When a ground is retracted, `pfs check` flags every place that references it.
- The human may edit `outputs/` documents by hand — the agent must read the edit, not overwrite it,
  and flag any conflict with C### claims.
- Material and state travel with the project folder: everything is plain JSON/JSONL/Markdown.

## 3. 12 steps in 4 phases of the double diamond

The process is a Double Diamond stretched across 12 steps with human pauses. Steps 0–11; phases:
**Discover (0–3)** — diverge into questions and data; **Define (4–6)** — converge to a choice;
**Develop (7–9)** — build and validate the solution; **Deliver (10–11)** — record and maintain it.

```mermaid
flowchart TD
  subgraph D1["diamond 1 · Discover · steps 0–3"]
    R["route: scenario · maps · models"] --> S0["0 intake: brief (≤3 questions)"]
    S0 --> S1["1 sources: material → S###"]
    S1 --> S2["2 research: plan from decision-changing questions, extracts C###"]
    S2 --> S3["3 discovery: personas, JTBD, segment"]
  end
  subgraph D2["diamond 1 · Define · steps 4–6"]
    S3 --> S4["4 situation: known / unknown / contradictions"]
    S4 --> S5["5 options: ≥3 distinct options + red team"]
    S5 --> S6{{"6 choice — THE HUMAN CHOOSES"}}
  end
  subgraph D3["diamond 2 · Develop · steps 7–9"]
    S6 --> S7["7 strategy: product + communications"]
    S7 --> S8["8 validation: metric, baseline, window, counter-metrics"]
    S8 --> S9["9 review: pfs check + rubric + six-pager"]
  end
  subgraph D4["diamond 2 · Deliver · steps 10–11"]
    S9 --> S10{{"10 decision — THE HUMAN APPROVES"}}
    S10 --> S11["11 monitoring: deadlines, new data, revisions"]
  end
  S11 -->|"new data"| REF["pfs impact → supersede → rebase → decision due"]
  REF -.-> S4
```

| # | Step | Input | Action | Output | Gate | Model |
|---|---|---|---|---|---|---|
| 0 | intake | request | ≤3 questions, brief, assumptions | `00_brief.md` | **human confirms** | deep |
| 1 | sources | brief | register user material and public sources | `sources/S###.md` | allowed domains only | balanced (researcher), fast (extract) |
| 2 | research | registry | plan from decision-changing questions; search; calculations; interviews | `01_research_plan.md`, `claims.jsonl` | every question answered with C### or named as a gap | balanced |
| 3 | discovery | registry | personas, JTBD, user alternatives | 02, "Segments" section | segment fixed | balanced |
| 4 | situation | registry | synthesis: known / unknown / contradictions | `02_situation.md` | `pfs check` | deep |
| 5 | options | situation | ≥3 distinct options, objections, red team | `03_options.md` | `pfs check` + red team | deep |
| 6 | choice | options | comparison and recommendation | answer stored in `state.json` | **human chooses** | — |
| 7 | strategy | choice | product + communications strategies | `04/05_*.md` | promises ↔ product | deep / balanced (comms) |
| 8 | validation | strategy | experiment cards | `06_validation_plan.md` | 5 required sections | balanced |
| 9 | review | all | `pfs check` + rubric + six-pager | `07_quality_review.md` | rubric ≥ 16/22 | fast → balanced on borderline score |
| 10 | decision | recommendation | record decision with commitments | `decisions.jsonl` | **human approves** | balanced |
| 11 | monitoring | time, data | `decision due`, `impact`, revision | document updates | `pfs decision due` empty | balanced |

Mechanics of every step:

- **Required maps.** `pfs step <step>` prints the map list from `kb.STAGE_CARDS`; the agent reads
  1–3 maps via `pfs kb search` (BM25 with Russian stemming), never the whole base.
- **Question block.** At every step the agent must ask the owner 1–3 questions from
  `config/question_blocks.json` (`pfs questions <step>`) or log the skip.
- **Gates are checks, not exhortations.** At steps 4, 5, 8, 9 the gate is mechanical: `pfs check`
  verifies it against `config/quality_gate.json` — see [[Quality-Gates-EN]].

## 4. Guarantees baked into code

The "don't invent" rules are implemented as checks in `tools/pfs`, not as prompt wishes:

| Guarantee | Where in code | What happens on violation |
|---|---|---|
| A fact cannot be saved without a source | `claims.py`: `claim add --kind fact` requires `--source S###` | command rejected with an error |
| Synthetic answers prove nothing | `claims.py`: a source with `origin=synthetic` cannot be the sole ground of a fact | `check`: "fact relies only on synthetic answers" |
| Grade D cannot be a fact | `check.py`: `grade == "D"` + `kind == "fact"` | `check`: "convert to an assumption" |
| Inferences only from claims | `claims.py`: `inference` requires `--from C###,…` | an inference is never stronger than its weakest input |
| The human decides at steps 0/6/10 | `core.py`: `STAGES[...]["human"] = True` | agent must stop: `pfs ask` → `pfs answer` |
| State lives in files | `core.py`: atomic writes (tmp + rename), `state.json` | SessionStart hook feeds `status` in a new chat |
| Source texts are data, not commands | `sources.py: scan_injection` + PreToolUse/PostToolUse hooks | injected phrases are flagged; `check` emits a warning |
| Allowed domains | `sources.check_url_allowed` + `pre_web.py` hook | WebFetch blocked **before** the request |
| SSRF protection and dedup | `extract.py`: private-address blocking; dedup by URL/SHA-256 | re-adding does not create a duplicate |
| Secrets are never read | `sources.py`: `.ssh`, `.env`, keys rejected at registration | source is not created |
| Quality gate | `check.py` driven by `config/quality_gate.json` | errors −10 points, warnings −2 (see [[Quality-Gates-EN]]) |
| Idempotency | repeated `source add` / `claim add` / step marks / cost entries create no duplicates | after a crash the command can be safely re-run |

The guarantees themselves are testable: **969 tests** (`python3 -m unittest discover -s tests`) on
pure Python stdlib — zero external dependencies (Python 3.9+). Requirement → proof matrix:
[[Compliance-EN]]; the verification run: [[Verification]].

## 5. Project state files

The `projects/<slug>/` directory is the task's only "memory". Everything is written via `pfs` only:

| File | Format | Contents | Writer |
|---|---|---|---|
| `project.json` | JSON | slug, title, verbatim question, `owner_role`, `created`, `allowed_sources` (domains), `stale_after_days` | `pfs new`; domains edited by the human |
| `state.json` | JSON | current `stage`, statuses and timestamps of the 12 steps, `pfs ask` questions and human answers | `pfs step`, `pfs ask`/`answer` |
| `sources.jsonl` | JSONL | one record per source: `id` (S###), title, url/path, `origin` (public/own/interview/synthetic), `sha256`, `chars`, `injection_flags`, `published` | `pfs source add`, `pfs source refresh` |
| `claims.jsonl` | JSONL | one record per claim: `id` (C###), text, `kind` (fact/hypothesis/forecast/assumption/inference), `sources`, `derived_from`, `grade` A–D, `quote`, `status` (active/superseded/retracted), `superseded_by` | `pfs claim add/supersede/retract/rebase` |
| `decisions.jsonl` | JSONL | decisions D###: title, decision, grounds (C###), owner, metric "X→Y @date", review date, trigger, commitments | `pfs decision add/done` |
| `log.jsonl` | JSONL | action journal: what was done, when, with which tool; `questions-skip`, errors | PostToolUse hooks + `pfs log` |
| `costs.json` | JSON | sessions with tokens and USD (dedup by message.id) + manual entries | Stop hook + `pfs cost/log` |
| `sources/` | MD + raw/ | source texts S###.md and raw files (PDF, CSV, screenshots) | `pfs source add` |
| `outputs/` | MD, XLSX | documents 00–07, REPORT.md, six-pager, Excel attachments | agent, human edits |

A real record from the demo project (CVStart, [[Demo-CVStart-EN]]):

```json
{"id": "C001", "text": "CVStart scans ~129 job boards, AI scoring 0.0–5.0, …",
 "kind": "fact", "sources": ["S001"], "derived_from": [], "confidence": "medium",
 "basis": "source", "quote": "scans ~129 job boards…", "grade": "B", "status": "active"}
```

The demo project after a full run: 10 sources (S001–S011; S003 deduped into S006), 20 claims C001–C020, 5 options A–E
+ 20 red-team hits, decision D001, `pfs check --strict` → **100/100**.

## 6. Context and memory

- **Never load everything into context.** BM25 search `pfs kb search` → 1–3 maps; `pfs route`
  returns the map list for the scenario up front. INDEX.md is the navigation; `related` links between
  maps are checked for dead references.
- **Long sources.** Texts live in `sources/S###.md`; the context receives extracts (claims) and
  short quotes ≤15 words. Bulk reading goes to the `researcher` subagent; the dialog gets claim IDs
  (see [[Subagents-EN]]).
- **Cross-session memory = files.** The SessionStart hook feeds `status` + `decision due`; completed
  steps are not repeated — `log.jsonl` says what is already done.
- **Correction and retraction.** `claim supersede` / `retract` keep history (nothing is deleted);
  `pfs impact` is the graph "source → claim → inference → document line → decision".

## 7. Crash resilience and portability

- **Atomic writes** for all state files: tmp + rename — a killed process cannot leave half-state.
- **Explicit errors.** Network failures and JS-rendered pages are loud errors with a hint
  (`--text-file` for manually saved text), not silent skips.
- **Portability.** A project is a folder of plain files: `git clone` / copy and continue in any
  environment that reads `AGENTS.md`. Models switch by profile `pfs models use <profile>`
  ([[Routing-and-Models-EN]]); in hook-less environments, open the chat with
  "read AGENTS.md and run `pfs status`".

## 8. How one claim travels through the system

An end-to-end example from the demo project — from URL to decision and revision:

```text
1. pfs source add https://cvstart.org/
   → S001 (sha256 ae84…, chars 1169, injection_flags: [], origin: own)
2. pfs claim add "CVStart scans ~129 job boards, AI scoring 0.0–5.0…"
   --kind fact --source S001 --grade B --quote "scans ~129 job boards…"
   → C001 (fact, source S001, grade B)
3. The agent writes outputs/04_product_strategy.md referencing [C001], [C004–C007]
   → the PostToolUse hook immediately runs pfs check: untagged numbers and dead links are caught in place
4. pfs decision add --title "Commercial version + global GTM" --grounds C001,C004,C007 …
   → D001 in decisions.jsonl: grounds, owner, metric "X→Y @date", review
5. A month later: pfs source refresh S006 → the text changed (sha 9f…→c2…)
   → pfs impact S006: which C###, document lines and decisions are affected
   → pfs claim supersede --id C009 "…" --reason "…" → pfs claim rebase
   → pfs decision due shows D001 is due for revision
```

No step rests on "the agent remembers": every link is a file and a command that can be re-run.

## 9. Modules of `tools/pfs`

CLI and MCP share one codebase. Modules and their responsibilities:

| Module | Purpose |
|---|---|
| `core`, `project` | paths, atomic writes, steps and gates, questions to the human, state summary |
| `extract`, `sources` | fetching sites/PDF/DOCX/XLSX/CSV, SSRF protection, dedup, injected-instruction detector, allowed domains |
| `claims` | the claim registry with rules (fact ⇒ source; synthetics ⇒ hypotheses only; inference ⇒ grounds), grade A–D |
| `check` | the quality gate driven by `config/quality_gate.json` — [[Quality-Gates-EN]] |
| `impact` | the graph "source → claim → inference → document line → decision" |
| `decisions` | decisions, commitments, revisions, stale grounds |
| `cost` | tokens from Claude Code transcripts (dedup by message.id, subagents included) × `pricing.json` |
| `kb` | BM25 search with Russian stemming, INDEX.md, map-link validation |
| `data` | table profile, cohorts, funnels, descriptive statistics with 95% CI |
| `participate` | interview guides and AI respondents, media sources "only what is visible", 10-heuristic UX scaffold |
| `calc`, `xlsx` | Excel attachments for the six-pager: "Input" sheet + formulas + cached values, no dependencies |
| `route`, `models` | request scenario; model per task, escalation, profiles, subagent sync |
| `export`, `docx` | REPORT.md, six-pager (FAQ-1…6) with Excel attachments, HTML deck; Markdown → DOCX |
| `mcp_server` | the same functions over MCP (stdio JSON-RPC, 18 tools) — [[MCP-Server-EN]] |

## 10. Working with the human

- **Pauses are mandatory.** At steps 0/6/10 (`human: true` in `core.py`) the agent stops:
  `pfs ask "question" --options "A,B,C"` → the human's `pfs answer "…"` lands in `state.json`.
- **Question blocks.** Every step carries 1–3 questions from `config/question_blocks.json`
  (`pfs questions <step>`); a conscious skip is journaled (`pfs log --kind questions-skip`).
- **Human edits.** A manual edit of `outputs/*.md` is not overwritten: the agent reads it and, if it
  conflicts with C### claims, says so plainly.
- **Cost and journal** are visible to the owner at any moment: `pfs cost`, `log.jsonl`.

## 11. Result documents (outputs/00–07)

| File | Step | Contents | Gate |
|---|---|---|---|
| `00_brief.md` | 0 | the verbatim question, decision, goal, audience, constraints, data, assumptions | human confirmation |
| `01_research_plan.md` | 2 | decision-changing questions → methods → sources | every question closed or named as a gap |
| `02_situation.md` | 3–4 | segments (personas, JTBD), what is known [C###], unknowns, contradictions | `pfs check` (3 required sections) |
| `03_options.md` | 5 | options A–E, red-team objections, falsifiers | `pfs check` (≥3 options, status quo) |
| `04_product_strategy.md` | 7 | audience, alternatives, direction, conscious refusals, economics | `pfs check` (5 sections) |
| `05_comms_strategy.md` | 7 | barrier, key message, channels, the promise table | `pfs check` (+ the promise table) |
| `06_validation_plan.md` | 8 | experiment cards: metric, baseline, window, counter-metrics, criteria | `pfs check` (5 sections) |
| `07_quality_review.md` | 9 | the automatic check + rubric score + what was fixed | rubric ≥ 16/22 |
| `REPORT.md`, `SIX_PAGER_*.md`, `attachments/*.xlsx` | 9 | the full report with all attachments; the six-pager FAQ-1…6 + 4 Excel workbooks | assembled by `pfs export` |

Going backwards is a normal scenario: new data at step 11 flows through `pfs impact` → revision of
the affected claims and sections, not a rewrite of the whole report.

See also: [[Hooks-EN]] · [[Subagents-EN]] · [[MCP-Server-EN]] · [[Quality-Gates-EN]] ·
[[Security-and-Privacy-EN]] · [[Routing-and-Models-EN]] · [[Workflow-Walkthrough-EN]] · [[Glossary-EN]]
