# Roadmap — development plans

> Statuses reflect the repository state (see [[Changelog]] for what's already done). Languages:
> [[Roadmap]] (RU) · [[Roadmap-EN]] (EN). “Plan” items are maintainer directions, not promises.

## Direction summary

| Direction | Done | Next | Status |
|---|---|---|---|
| **EN knowledge mirrors** | 16 EN mirrors of PM methods in `knowledge/methods_en/` + `INDEX_EN.md` (rebuilt by `pfs kb index`); EN guides `docs/HELP_EN.md`, `README_EN.md`; demo six-pager in EN (MD/PDF/DOCX); the EN section of this wiki | progressive coverage of the remaining cards out of 88; priority — cards most often hit by step routes | in progress (16 of 88) |
| **Integrations expansion** | working connectors: Linear (MCP, backlog), Lovable (MCP, web deck/landing from the six-pager), Higgsfield (MCP, visuals/video), officecli (PPTX/XLSX/DOCX), Feynman (CLI, deep research) | deepening existing ones: Linear — tasks from D### commitments; candidate for new — direct analytics exports | in progress |
| **Megafon brief** | direction opened; the rule is fixed: no confidential company data — only open sources and materials provided by the product leader | a pilot of the agent on a real operator task (a corporate brief) | plan |
| **Workflow v2 (done)** | discovery step, question-block library (`pfs questions`), mandatory step cards (`pfs step`), `pfs next`, `pfs source refresh`, `pfs data funnel/stats`, `pfs interview/media/ux`, `pfs export --deck`, 8 new MCP tools (18 total) | — | released |
| **Knowledge base (done)** | 88 RU cards (Double Diamond, Lean Canvas, RICE/ICE/WSJF, HADI, AARRR/HEART/Kano, Feynman deep-research, etc.) | EN mirrors (see above), rubrics and templates as needed | released, evolving |

## EN knowledge mirrors — details

`knowledge/methods_en/` currently holds 16 mirrors, for example:

- `continuous-discovery-en.md`, `crossing-chasm-en.md`, `dual-track-agile-en.md`, `lean-startup-en.md`
- `M-event-taxonomy-en.md`, `M-genai-evals-en.md`, `M-genai-feature-patterns-en.md`, `M-gtm-launch-en.md`
- `M-positioning-dunford-en.md`, `M-prioritization-ricews-en.md`, `M-retention-curves-en.md`,
  `M-van-westendorp-en.md`, `north-star-playbook-en.md`, `pmf-survey-en.md`,
  `product-lifecycle-strategy-en.md`, `wardley-mapping-en.md`

The index is `knowledge/INDEX_EN.md`, rebuilt by `pfs kb index` (which also validates card links).
Approach: a mirror is created for a card when it actually appears in an EN run; a full “just in case”
translation is not planned — coverage follows demand. Card catalog — [[Methods-Catalog-EN]] ·
knowledge base internals — [[Knowledge-Base-EN]].

## Integrations — details

| Integration | How it connects | What it gives now | Where it's heading |
|---|---|---|---|
| Linear | MCP server (`npx mcp-server-linear`), key `LINEAR_API_KEY` in `.env` | reading/creating tasks from dialogue | tasks from D### commitments automatically (`pfs decision due` → Linear) |
| Lovable | MCP (`https://mcp.lovable.dev`, OAuth `/mcp`) | web deck and landing per `docs/lovable-brief.md` | publishing to a custom domain; case — [[Lovable]] |
| Higgsfield | MCP server | visual generation for the communication strategy | 05_comms_strategy cases |
| officecli | external CLI | PPTX/XLSX/DOCX from reports (deck from the six-pager) | skill deck |
| Feynman | CLI (feynman.is) | deep research: deepresearch/lit/compare with provenance | transfer rules: provenance → S###, figures are facts only from primary sources |

Integration keys — only in `.env` (not committed). Without integrations the agent is fully functional:
the pfs-strategist MCP server (18 tools) runs locally with no external services.

## Recent (Unreleased → 1.0.1)

- Landing `site/index.html` — “Aurora Ink” redesign; help moved to `site/help.html` (sticky sidebar,
  search filter). See: strategyproduct.ru.
- demo-antispam: assumptions got grounds (supersede + rebase) — `check --strict` 100/100.
- Workflow v2: discovery step, `pfs questions`, `pfs step`, `pfs next`, `pfs source refresh`,
  `pfs data funnel/stats`, `pfs interview/media/ux`, `pfs export --deck` + 8 new MCP tools
  (18 total).
- Knowledge base grew to 88 cards; skills — 120 (13 core + 27 product-skills + ~60 personal library +
  6 integrations); tests — 103.
- Demo project CVStart: a full 12-step run — [[Demo-CVStart-EN]].

## Principles that do not change

- **Evidence enforced in code**: a fact requires a source; synthetic data yields only hypotheses;
  conclusions come from claims.
- **The human decides what matters**: brief, option choice, decision approval.
- **State in files**: portability across environments without “chat memory”.
- **Zero dependencies** for CLI/MCP: pure stdlib Python 3.9+.
- **Methods without brands**: knowledge cards describe methods, not vendors.

## Next-cycle priorities

| # | Task | Why | Definition of done |
|---|---|---|---|
| 1 | EN mirrors: +N cards by demand | EN runs should not fall back to RU cards | a card counts as covered when it and its links are in `INDEX_EN.md` |
| 2 | Linear: tasks from D### commitments | commitments must not be lost outside the dialogue | `pfs decision due` creates/updates a Linear task behind a flag |
| 3 | Analytics exports | less manual CSV work | profile/cohorts/funnel build directly from the data source |
| 4 | Hook parity | portability of the automation | a SessionStart-equivalent in environments with session-start events |

The order is soft: priorities are re-weighed against real runs.

## Agent project health metrics

| Metric | How to measure | Target |
|---|---|---|
| EN mirror coverage | cards in `INDEX_EN.md` / cards in `INDEX.md` | grows every cycle |
| Build health | `python3 -m unittest discover -s tests` | 103/103 |
| Demo strictness | `pfs check --strict` on the demo project | 100/100 |
| Decision freshness | `pfs decision due` empty | 0 overdue at the review date |
| Knowledge integrity | `pfs kb index` with no link errors | 0 broken links |

## What is NOT planned

To avoid false expectations:

- “Autonomous mode without a human” — the three decision points stay with the product leader by design.
- A full synchronous translation of all 88 cards — EN coverage follows demand, not “in bulk”.
- Confidential company data (including operator data) — the rule does not change: only open sources
  and materials provided by the product leader.
- Dependencies in CLI/MCP — stdlib Python 3.9+ remains a design constraint, not an accident.

## Environments and feature parity

What already works everywhere and where gaps remain:

| Capability | Claude Code | Cursor | Codex/OpenCode/Copilot | Gap and plan |
|---|---|---|---|---|
| 12-step process, `pfs` | yes | yes | yes | — |
| Hooks (5) | yes | no | no | replaced by `AGENTS.md` rules + manual `pfs status`; porting hooks to other environments as event support appears |
| Subagents (8) | yes | no | no | the agent plays the roles in the main dialogue; deeper once environments ship background modes |
| Skills (120) | yes | no | no | skills are attached via AGENTS.md instructions; part of the logic moves into `knowledge/` cards |
| MCP pfs-strategist (18) | yes | yes | yes | — |
| Linear integration | yes (MCP) | yes | yes | key `LINEAR_API_KEY` in `.env` |

Parity principle: the core (CLI + process + knowledge base) must work in any environment; the riches
(hooks, subagents, skills) are an add-on where the environment supports them.

## Reference: what has shipped

| Version | Highlights |
|---|---|
| v1.0.0 | release: 12 steps, CLI+MCP, knowledge base, subagents, hooks, CVStart demo; materials — [[Submission]] |
| Unreleased → 1.0.1 | “Aurora Ink” landing, help on `site/help.html`; demo-antispam: assumptions got grounds; Workflow v2 (discovery, `pfs questions`, `pfs next`, `pfs source refresh`, `pfs data funnel/stats`, `pfs interview/media/ux`, `pfs export --deck`, 18 MCP); 88 cards, 120 skills, 103 tests |

Dated history — [[Changelog]]. Build verification — [[Verification]].

## How to propose a change

Issues/PRs at https://github.com/Fighter90/product-factory-strategist:

| What you change | How |
|---|---|
| Methods | edits to `knowledge/` via PR with link validation (`pfs kb index`) |
| CLI | tests in `tests/` (103 now) are mandatory; `python3 -m unittest discover -s tests` |
| Skills | registry `docs/SKILLS.md`; a skill is a folder in `.claude/skills/` with SKILL.md |
| Subagents/hooks | `.claude/agents/`, `.claude/hooks/` — via PR with the event described and a test |
| Wiki | the repository GitHub wiki; RU and EN pages are maintained in pairs (`X.md` + `X-EN.md`) |

Pre-PR checklist: `pfs check --strict` on affected projects · `pfs kb index` (if `knowledge/` changed) ·
tests green · CHANGELOG updated.

See also: [[Changelog]] · [[Knowledge-Base-EN]] · [[Skills-EN]] · [[Submission]] · [[Verification]]
