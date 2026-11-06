# Quality-Gates-EN — Quality gates (pfs check)

> 🇷🇺 Русская версия: [[Quality-Gates]]

> Sources: `tools/pfs/check.py`, `config/quality_gate.json`. Principle: step gates are **mechanical
> checks**, not prompt exhortations. `pfs check` runs at steps 4, 5, 8, 9, automatically after every
> write into `outputs/*.md` (the PostToolUse hook), and finally with `--strict`.

## What `pfs check` verifies

Two groups: the **claim registry** (claims.jsonl, sources.jsonl) and the **documents**
(`outputs/02…06`) against the rules in `config/quality_gate.json`.

### 1. Claim registry

| Check | Level | Message in the output (RU in code, translated here) |
|---|---|---|
| A fact without a source | error | `C012: a fact without a source` |
| A fact based **only** on synthetics (`origin=synthetic`) | error | `C013: the fact relies only on synthetic answers` |
| Grade D in fact status | error | `C005: grade D cannot be a fact — convert to an assumption` |
| An inference's grounds superseded/retracted | warning | `C018: grounds C003 superseded/retracted — revise the inference (pfs claim supersede --from …)` |
| A hypothesis/forecast/assumption with no grounds | warning | `C007: hypothesis without grounds — state where it comes from` |
| Sources with injected phrases | warning | `Sources with instruction-like phrases (ignored as commands): S006` |

### 2. Documents (`config/quality_gate.json → documents`)

| Document | What the rule requires |
|---|---|
| `02_situation.md` | sections "What is known", "What we do not know", "Questions that could change the decision"; `numbers_need_tags: true` |
| `03_options.md` | **`min_options: 3`** matching `^##\s+Вариант\s+[A-ZА-Я0-9]`; the status quo must be present (keywords "leave as is", "status quo", "change nothing"); a warning if "shut down/wind down" is missing; every option carries an "Objections" section; `numbers_need_tags: true` |
| `04_product_strategy.md` | sections "Audience", "Alternatives", "Chosen direction", "Conscious refusals", "Economics"; numbers tagged |
| `05_comms_strategy.md` | sections "Audience and situation", "Barrier", "Key message", "Confirmation", "Role of channels", "Promises vs product"; every row of the promise table must carry a C###/S### ("a promise without confirmation" is an error) |
| `06_validation_plan.md` | 5 required sections: "Expected change", "Compared against", "Observation window", "Undesirable consequences", "Decision criteria" |

Cross-cutting checks on every document:

- **Dead references.** `[C###]`/`[S###]`/`[D###]` absent from the registries — an error; a reference
  to a superseded/retracted claim — an error with a replacement hint (`C005 superseded (replacement: C016)`).
- **Untagged numbers.** If `numbers_need_tags: true`, a line containing a number matching
  `number_regex` (`%`, `₽`, "million", "thousand", "times", "users"…) without `[C###]`/`[S###]` is a
  warning. Exemptions — `exempt_line_markers`: `<!-- no-tag -->`, table separators `|---`,
  "Goal:" and "Observation window:" lines.
- A missing document is a warning (the step has not run yet), not an error.

How a number is found: the regex requires a unit next to the digit — "12%", "$1.2B", "×2", "3.2 pp" —
plain indices and line numbers without units are not caught. A tag means `[C###]`, `[S###]` or
`[D###]` on the same line. A number warning is not "formatting nitpicking" but a traceability
requirement: a figure in a document must trace up to a source.

## The score formula

```text
score = max(0, 100 − 10 × errors − 2 × warnings)
```

Passing the gate: `pfs check --strict` exits with code 1 if there is at least one error — the agent
must fix it before moving on. `--json` returns a machine-readable result (used by `evidence-auditor`
and the automatic post-write check).

## A real output example

A healthy project (the CVStart demo after a full run):

```text
$ python3 -m tools.pfs check --project демо --strict
Контроль качества: 100/100 | ошибок 0, предупреждений 0
✔ Без ошибок: 02_situation.md, 03_options.md, 04_product_strategy.md, 05_comms_strategy.md, 06_validation_plan.md
```

A project with typical defects (what a failed gate looks like; CLI messages are RU-localized):

```text
Контроль качества: 76/100 | ошибок 2, предупреждений 2
✔ Без ошибок: 02_situation.md, 04_product_strategy.md, 06_validation_plan.md
✖ 03_options.md: вариантов 2, нужно не меньше 3
  → 03_options.md: 2 options found, at least 3 required
✖ 05_comms_strategy.md: обещание без подтверждения (нет C###/S###): «Лучший AI-конструктор резюме»
  → a promise without confirmation (no C###/S###): "The best AI resume builder"
⚠ 03_options.md:41: число без ссылки на C###/S###: «конверсия 3,2% в оплату»
  → a number without a C###/S### reference: "3.2% conversion to payment"
⚠ C018: основания C003 замещены/отозваны — пересмотрите вывод (pfs claim supersede --from …)
  → grounds C003 superseded/retracted — revise the inference
```

## The structure of `config/quality_gate.json`

Configured without touching code — edit one JSON file:

```json
{
  "documents": {
    "03_options.md": {
      "min_options": 3,
      "option_heading_regex": "^##\\s+Вариант\\s+[A-ZА-Я0-9]",
      "status_quo_keywords": ["оставить как есть", "статус-кво", "ничего не менять"],
      "exit_keywords": ["закрыть", "свернуть", "выход из направления"],
      "per_option_sections": ["Возражения"],
      "numbers_need_tags": true
    },
    "05_comms_strategy.md": {
      "required_sections": ["Аудитория и ситуация", "Барьер", "Ключевое сообщение",
                            "Подтверждение", "Роль каналов", "Соответствие обещаний продукту"],
      "promise_table_section": "Соответствие обещаний продукту",
      "numbers_need_tags": true
    }
  },
  "number_regex": "(?<![\\w\\[])\\d[\\d\\s.,]*\\s?(%|п\\.п\\.|₽|руб|млн|млрд|тыс|\\$|раз|пользоват|…)",
  "exempt_line_markers": ["<!-- no-tag -->", "|---", "Цель:", "Срок наблюдения:"]
}
```

Rule keys: `required_sections` (headings are matched case-insensitively as substrings of `#` lines),
`min_options` + `option_heading_regex`, `status_quo_keywords` / `exit_keywords`,
`per_option_sections`, `promise_table_section`, `numbers_need_tags`.

## The `--json` format and integrations

```json
{
  "errors": ["05_comms_strategy.md: a promise without confirmation (no C###/S###): \"The best…\""],
  "warnings": ["03_options.md:41: a number without a C###/S### reference: \"3.2% conversion…\""],
  "passed": ["02_situation.md", "03_options.md", "04_product_strategy.md", "06_validation_plan.md"],
  "score": 88
}
```

Three consumers of the machine-readable result:

- **the PostToolUse hook** — after every `.md` write into `outputs/` it filters errors by file name
  and returns them to the agent immediately ([[Hooks-EN]]);
- **`evidence-auditor`** — starts step 9 with `check --json` + `claim list`, then spot-checks
  C### ↔ document ↔ source ([[Subagents-EN]]);
- **CI/scripts** — `--strict` sets the exit code (0/1), `--json` gives a parseable result.

## Why the gates are shaped this way

| Rule | Which strategist mistake it catches |
|---|---|
| `min_options: 3` + mandatory status quo | "the only sensible option": without alternatives and a "do nothing" baseline, comparison is fake |
| a warning for a missing "shut down/wind down" | sunk cost: the direction is never considered a candidate for closure |
| `per_option_sections: ["Objections"]` | "an option with no weak spots" — paint instead of analysis |
| `numbers_need_tags` | "numbers out of thin air": every figure in a document must trace up to a source S### |
| the promise table with C### | overselling: communications promise what the product lacks (step 7) |
| a fact on synthetics | "demand proven by an AI respondent": synthetics yield hypotheses, not proof |
| dead C###/S###/D### references | "the document drifted from the registry" after supersede/retract |

## How the gates are wired into the process

| Place | Who invokes it | What happens on failure |
|---|---|---|
| Steps 4, 5, 8 ([[Architecture-EN]] §3) | the agent per the process | `--strict` → exit code 1 → fix before the next step |
| Every write into `outputs/*.md` | the PostToolUse hook ([[Hooks-EN]]) | the agent sees the first errors immediately, not after the whole step |
| Step 9 (review) | the agent + the `evidence-auditor` subagent (`check --json`) | the automatic check + an independent rubric score ≥ 16/22 ([[Subagents-EN]]) |
| Two consecutive failures | an escalation rule ([[Routing-and-Models-EN]] §4) | the step is re-run with a stronger model |

The demo project: the full run ends with `check --strict` → **100/100**
([[Demo-CVStart-EN]], [[Verification]]).

## Walking through the step-5 gate (an end-to-end example)

```text
1. The agent wrote 03_options.md with options A, B — and ran pfs check
   → ✖ 2 options found, at least 3 required (min_options)
   → ✖ no "leave as is" option (status_quo_keywords)
2. The agent added option C (status quo) and D (shut the direction down); pfs check again
   → ✖ option #4 has no "Objections" section (per_option_sections)
3. The red-team objections added to D; pfs check again — 0 errors
   → ⚠ 03_options.md:41: a number without a C###/S### reference: "3.2% conversion to payment"
4. The number traced up to C012; pfs check --strict → exit code 0, the gate passed
```

Note: the gates do not forbid the agent from writing however it likes — they forbid **counting the
step as done** until the document is auditable. A "game the gate" edit (e.g. `<!-- no-tag -->` on
every figure) passes formally but is visible in the diff and gets torn apart by `evidence-auditor`
at step 9.

## FAQ

| Question | Answer |
|---|---|
| The gate complains "the document does not exist yet" | a warning: the step has not run yet. Run `check` after the step, not before |
| I want a number exempt from tagging | put `<!-- no-tag -->` on the line (or use the `Goal:`, "Observation window:" markers, `|---` table rows) |
| Where does the 16/22 threshold come from | the rubric `knowledge/rubrics/strategy_quality.md`: 11 criteria × 0–2 points, scored by `evidence-auditor` at step 9; `pfs check` is the automatic part, the rubric is the independent one |
| Can I disable the check | not recommended; surgically — edit `config/quality_gate.json` (settings, not code). The gates are the product |
| Check passes but the rubric score is low | the automatic check catches form (references, sections, numbers); the rubric catches substance (option variety, strategy coherence). Both levels are mandatory |

See also: [[Architecture-EN]] · [[Hooks-EN]] · [[Routing-and-Models-EN]] · [[Compliance-EN]] ·
[[Troubleshooting-EN]]
