# Compliance — assignment coverage (EN)

> 🇷🇺 Русская версия: [[Compliance]] · Synced with [docs/COMPLIANCE.md](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/COMPLIANCE.md).
> Verified: 2026-11-06. **Rule:** every row is a checkable proof (a file or a command), not a claim.
> Repository counters were verified with the commands in "How to verify".

## Exact repository counters (verified 2026-11-06)

| Counter | Value | Check |
|---|---|---|
| Tests | **103** (`OK`) | `python3 -m unittest discover -s tests` |
| Knowledge cards | **88 RU** (`knowledge/methods/`) + **16 EN mirrors** (`knowledge/methods_en/`) + `knowledge/INDEX_EN.md` | `ls knowledge/methods \| wc -l` → 88; `ls knowledge/methods_en \| wc -l` → 16 |
| Skills | **120** | `ls .claude/skills \| wc -l` → 120 |
| Subagents | **8** | `ls .claude/agents \| wc -l` → 8 |
| Hooks | **5** (`session_start`, `pre_web`, `post_tool`, `stop`, `_common`) | `ls .claude/hooks \| wc -l` → 5 |
| MCP tools | **18** | `tools/pfs/mcp_server.py` |
| External dependencies | **0** (Python stdlib) | `pyproject.toml`; no `pip` needed |

Summary: **12 steps · 88 RU cards + 16 EN mirrors · 120 skills · 8 subagents · 4 hook events (+ `_common.py`) · 18 MCP tools · 103 tests · 0 dependencies.**

---

## 1. Mandatory minimum of the assignment

| Requirement | Status | Proof (file/command) |
|---|---|---|
| Set the task with ≤3 questions | ✓ | `.claude/skills/intake/`, `pfs ask`/`pfs answer`; demo: `projects/демо/outputs/00_brief.md` |
| Collect materials; every material statement has a source | ✓ | `tools/pfs/sources.py` + `tools/pfs/extract.py`: URL/PDF/DOCX/XLSX/CSV/media, dedup by URL/SHA-256, SSRF protection; demo: 10 sources (S001–S011; S003 deduped into S006) (`pfs source list`) |
| Conduct research (plan built from decision-changing questions) | ✓ | `projects/демо/outputs/01_research_plan.md`; registry `projects/демо/claims.jsonl` — 20 claims C001–C020 with types (fact/hypothesis/forecast/assumption/inference) and grades A–D (`tools/pfs/claims.py`) |
| ≥3 substantively different options, incl. "status quo" and "shut down" | ✓ | `projects/демо/outputs/03_options.md` — options A–E; `config/quality_gate.json` → `min_options: 3`, `status_quo_keywords`, `exit_keywords` |
| Objections against every option | ✓ | subagent `.claude/agents/red-team.md`; demo: 20 hits (15 objections + 5 hidden assumptions), built in as thresholds in `06_validation_plan.md` |
| Facts ≠ hypotheses (≠ synthetic answers) | ✓ | `tools/pfs/claims.py` — a fact without a source cannot be stored; synthetic answers never count as facts; test: `python3 -m unittest tests.test_claims` |
| Product strategy | ✓ | `projects/демо/outputs/04_product_strategy.md`; required sections enforced via `config/quality_gate.json` |
| Communication strategy | ✓ | `projects/демо/outputs/05_comms_strategy.md`; "promise → proof" table (`promise_table_section` in quality_gate.json) |
| Validation plan | ✓ | `projects/демо/outputs/06_validation_plan.md` — 5 required sections, checked by `pfs check` |
| Workflow with human pauses | ✓ | 12 steps in `tools/pfs/core.py` + AGENTS.md (step table with gates); pauses at steps 0/6/10 |
| Order in knowledge (instructions ≠ knowledge ≠ materials ≠ state) | ✓ | `AGENTS.md`, `knowledge/`, `projects/<slug>/`, `state.json` — separated; `docs/ARCHITECTURE.md` §3 |
| Continue after a break | ✓ | `.claude/hooks/session_start.py` feeds `pfs status` into every new chat; state lives in `projects/демо/state.json` |
| Transparency | ✓ | `projects/демо/log.jsonl` (what was done), `claims.jsonl` (what it is based on), `decisions.jsonl`, `pfs impact C###`, `pfs cost` |

Each row is not "the feature exists" but "here is the file implementing it and the command/artifact demonstrating it".
For demo rows the proof is the files under `projects/демо/`, reproducible with the commands from [[Verification]].

---

## 2. Extra level

| Capability | Implementation | Proof |
|---|---|---|
| Interviews & synthetic respondents | `tools/pfs/participate.py` (`guide`, `save`), skill `interviews`, subagent `synthetic-respondent`; `--origin synthetic` → hypothesis only | demo: 2 AI personas — `projects/демо/interviews/synthetic/` (Sarah, Markus) → S009–S010 |
| Media sources (images/audio/video) | `pfs media add` — a description of "only what is visible/audible" becomes a source | `tools/pfs/participate.py` (`media`); test: `python3 -m unittest tests.test_participate` |
| UX analysis | skill `ux-review`, `pfs ux scaffold` — a 10-heuristic scaffold | demo: RU/EN screenshots — `projects/демо/outputs/img/` |
| Data analysis | `pfs data profile/cohort/funnel/stats`, `--save` for reproducibility | demo: `projects/демо/analysis/gen_synthetic.py` → `synthetic_funnel.csv` (source S008) |
| Decision support | `pfs decision add/due/done/status/rebase`: grounds C###, owner, metric "X→Y @date", commitments | demo: D001 — `projects/демо/decisions.jsonl`, `pfs decision due` |
| Re-examination on new data | `pfs claim supersede/retract/rebase` + `pfs impact` (source → claim → conclusion → line → decision); `check` catches links to retracted items | `python3 -m tools.pfs --project демо impact C016` |
| Scenario & model routing | `pfs route` (scenario → cards → model plan), `config/models.json` (fast/balanced/deep, escalation, `--economy`) | `python3 -m tools.pfs route "query"` |
| Skills / hooks / subagents | `.claude/skills/` (120), `.claude/hooks/` (5), `.claude/agents/` (8) | the `ls` commands at the top of this page |
| MCP + CLI | CLI `python3 -m tools.pfs` (25+ subcommands); MCP `tools/pfs/mcp_server.py` — 18 tools (stdio JSON-RPC) | `python3 -m tools.pfs --help`; `.mcp.json` → pfs-strategist |
| Searchable knowledge base | 88 RU cards + 16 EN mirrors + `INDEX_EN.md`; BM25 with Russian stemming (`pfs kb search`), `related` links checked by `pfs kb index` | `python3 -m tools.pfs doctor` — card count |
| Formula-driven Excel attachments | `pfs calc all` → 4 workbooks (an "Input" sheet + formulas, recalculated on open) | `projects/демо/outputs/attachments/` — 4 xlsx files |
| Committee six-pager | `pfs export --six-pager` (FAQ-1…6) | demo: SIX_PAGER_RU and SIX_PAGER_EN, each in three formats (MD/PDF/DOCX) |
| Reports & conversion | `pfs export` (REPORT.md), `pfs export --deck`, `pfs docx` (Markdown → Word, no dependencies; images supported) | `projects/демо/outputs/REPORT.md`, `docs/SUBMISSION.docx` |
| Crash resilience | atomic writes (`tools/pfs/core.py`), idempotent commands, `--text-file` for JS-heavy sites | `python3 -m unittest discover -s tests` → OK |
| Portability | state is files (JSON/JSONL/MD); AGENTS.md + CLAUDE.md + `.cursor/rules/` + `.mcp.json` | `git ls-files .cursor .claude .mcp.json` |

---

## 3. Demo: CVStart

The `projects/демо` project is a full 12-step run: **the commercial version & global go-to-market for
[cvstart.org](https://cvstart.org/) ([github.com/Fighter90/career-ops-ui](https://github.com/Fighter90/career-ops-ui))** —
an open-source (MIT) AI resume builder and job-search dashboard: ~129 job boards scanned, AI fit-scoring 0.0–5.0,
CV Studio, PDF/DOCX export, cover letters, tracker, job map; 100% local; 18 BYOK LLM providers; 19 languages;
~7,602 automated tests; no monetization yet.

- **Task:** "Design the commercial version of cvstart.org and a go-to-market strategy for the whole world";
  the axis is paying subscribers and ARR; constraints: MIT core, solo developer, preserving the trust of the local mode.
- **Market** [S004–S007]: resume builders $1.2–2.4B (a range — aggregators diverge ×2); AI segment CAGR 13.1%;
  online recruitment $37.97B (2025); ATS at 98% of the Fortune 500; 7 competitors at $8–40/mo with auto-renewals
  (Zety, resume.io, Novoresume, Kickresume, Enhancv, Teal, Rezi), EN+5 language coverage.
- **Options A–E** (`03_options.md`); selected **B — hosted freemium SaaS**: Free BYOK / Pro $12 / Unlimited $29;
  opt-in cloud on top of the local MIT core; honest no-auto-renewal pricing; language waves EN → DE/ES/PT-BR → JA/ZH.
  Red team: 15 objections + 5 hidden assumptions (20 hits), integrated.
- **Unit economics** [C016]: ARPU $29, CM $21.75, LTV ≈ $271.88, LTV/CAC ≈ 4.5, break-even ≈ 69 paying users;
  synthetic funnel [S008]: by week 12 — 53 paying, $1,537 MRR (a method illustration, not a forecast).
- **Validation** (`06_validation_plan.md`): 90 days; continue ≥ 40 paying / change 20–40 / stop < 20 with activation < 35%;
  counter-metrics: GitHub stars, GDPR complaints, NPS ≥ 30, free-tier inference ≤ $200/mo.
- **Decision D001** (`decisions.jsonl`): beta in 3 EN geos by 2026-12-15; review on 2027-02-10; grounds
  C019/C013/C014/C016/C005/C006.
- **Run counters:** 12 steps · 10 sources S001–S011 · 20 claims C001–C020 (12 facts, 4 hypotheses, 4 assumptions) ·
  5 options · 20 red-team hits · 4 Excel workbooks · `check --strict` 100/100 · decision D001.
- **Synthetic data is flagged** `origin=synthetic` (S008–S010) — hypotheses and method, not facts; the tool refuses
  to store a fact on top of them.
- **Artifacts:** `outputs/00…07_*.md`, `REPORT.md`, `SIX_PAGER_RU.md/.pdf/.docx` + `SIX_PAGER_EN.md/.pdf/.docx`
  (each with its language's screenshots), `outputs/attachments/` (4 xlsx), `outputs/img/` (RU/EN screenshots),
  `interviews/synthetic/` (2 AI interviews), `analysis/` (gen_synthetic.py, synthetic_funnel.csv, md_to_pdf.py).

The full walkthrough — [[Demo-CVStart-EN]].

---

## 3а. Operating requirements

| Requirement | Where implemented | Proof |
|---|---|---|
| Environments | Claude Code (full), Cursor (`.cursor/rules` + MCP), Codex/OpenCode/Copilot/Windsurf (AGENTS.md), Lovable as an integration | the environments table in `docs/HELP.md`; `ls .cursor/rules` → strategist.mdc |
| Run per instructions | `git clone` → `python3 -m tools.pfs doctor` → `python3 -m unittest discover -s tests`; Python 3.9+, no `pip install` | a live run: doctor ok, unittest → 103 tests `OK` |
| Economy | `config/models.json`: fast/balanced/deep per task; `pfs route --economy`; long sources get a fast-model extract first; `pfs kb search` instead of reading the whole base; background subagents | `python3 -m tools.pfs models` → table; escalation_rules in models.json |
| Convenience | `pfs status --brief`, `pfs next` ("what to decide now"), `pfs ask/answer`, hook automation, HELP RU/EN + troubleshooting | `python3 -m tools.pfs next --help`; `docs/HELP.md`, `docs/HELP_EN.md` |
| Data & safety | `allowed_sources` + domain blocking before the request (`.claude/hooks/pre_web.py`), SSRF protection, refusal of `.ssh`/secrets/XML bombs, instruction-phrase detector, `.env` outside git | `git check-ignore .env` → ignored; negative tests in [[Verification]] |

---

## 3б. Known limitations (not defects)

From `docs/VERIFICATION.md` and `docs/SUBMISSION.md` — recorded honestly; they affect the interpretation of
results, not the tooling's operability:

- Reasoning quality depends on the host model; only the `pfs` tools are deterministic.
- Some sites block automated fetching — text is added manually via `--text-file`.
- Synthetic interviews yield hypotheses, not proof of demand (the rule is enforced in code).
- Automatic cost accounting only reads Claude Code transcripts; in other environments use `pfs log --usd`.
- `numbers_need_tags` is a heuristic with possible false warnings; errors come only from hard rules.
- The scenario router is keyword-based; at low confidence it asks a clarifying question.

---

## 5. What the matrix does not claim (honestly)

| Item | Status | Comment |
|---|---|---|
| Video demonstration | not recorded | the script is ready: `docs/VIDEO_SCRIPT.md` (≤10 minutes, step by step with commands) — a task for the project team |
| External human evaluation of the CVStart demo | not performed | the step-9 review was performed by the evidence-auditor subagent against a rubric; no external review is claimed |
| LLM reasoning quality | not deterministic | only the `pfs` tools are deterministic; models per task — `config/models.json` |
| Real costs of the demo's hosted version | do not exist | the demo economics are a model on assumptions [C016]; validation is designed as a 90-day beta |

## 6. Map: "requirement → wiki page"

| To verify… | Page |
|---|---|
| the demo in full, with numbers and honest mistakes | [[Demo-CVStart-EN]] |
| which commands to run and what to expect | [[Verification]] |
| validation plans: 5 sections, thresholds, counter-metrics | [[Validation-Plans-EN]] |
| decisions D###, commitments, re-examination | [[Decisions-and-Monitoring-EN]] |
| how the agent differs from a plain chat | [[Comparison-with-chat-EN]] |
| inside one step (options) | [[Workflow-Walkthrough-EN]] |
| security, domains, secrets | [[Security-and-Privacy-EN]] |
| quality gates (`config/quality_gate.json`) | [[Quality-Gates-EN]] |

---

## 4. How to verify

```bash
# 1. Tool tests (103, no package installation)
python3 -m unittest discover -s tests

# 2. Quality gate of the demo project (100/100)
python3 -m tools.pfs --project демо check --strict

# 3. Demo state (step 12 — monitoring) and counters
python3 -m tools.pfs --project демо status

# 4. Repository counters
ls .claude/skills | wc -l          # 120
ls .claude/agents | wc -l          # 8
ls .claude/hooks | wc -l           # 5
ls knowledge/methods | wc -l       # 88
ls knowledge/methods_en | wc -l    # 16
```

The expected output of each command and what it means — [[Verification]]. The methodology for verifying the
repository with a fresh clone is described there too.

See also: [[Verification]] · [[Demo-CVStart-EN]] · [[Quality-Gates-EN]] · [[Security-and-Privacy-EN]]
