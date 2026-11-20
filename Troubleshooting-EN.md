# Troubleshooting — symptom → cause → fix

> Languages: [[Troubleshooting-EN]] (EN) · [[Troubleshooting]] (RU). Quick diagnostics: `pfs doctor` ·
> `pfs status` · `pfs next`. Related: [[FAQ-EN]] · [[Glossary-EN]] · [[CLI-Reference-EN]].

## How to diagnose

```bash
python3 -m tools.pfs doctor      # environment: Python, PDF tools, knowledge base, active project
python3 -m tools.pfs status      # active project, step, waits, cost
python3 -m tools.pfs next        # what to decide now: step, commitments, revisions, questions
python3 -m tools.pfs log         # the project's action journal
cat .claude/hooks/hook_errors.log  # hook errors (hooks never crash a session — they write here)
```

## Projects and state

| Symptom | Cause | Fix |
|---|---|---|
| `pfs status` says “no project selected” | no active project | `pfs list` → `pfs use <slug>`; new — `pfs new "Name" "Request"` |
| `pfs use <slug>` can't find the project | typo in the slug or the project lives in another clone | copy the slug from `pfs list` verbatim |
| A new chat “knows nothing” | hook-less environment (Cursor/Codex/OpenCode) | start the chat with “read AGENTS.md and run `python3 -m tools.pfs status`” |
| The agent repeats completed steps | project not selected or the journal is empty | check `pfs status`; the journal is `projects/<slug>/log.jsonl` |
| Forgot where you stopped | — | `pfs next`: current step + overdue commitments + revisions + open questions |
| Cost stays 0 | auto-accounting only from Claude Code transcripts | in another environment: `pfs log "…" --usd 0.8 --human-minutes 15` |

## Sources (S###)

| Symptom | Cause | Fix |
|---|---|---|
| `Source not allowed: domain …` | domain outside the project's `allowed_sources` | add the domain to `projects/<slug>/project.json` or `pfs source add <url> --force --note "rationale"` |
| `Extracted 0 characters from <url>` | the page renders via JavaScript | save the text manually → `pfs source add --text-file file.md --url <url> --title "…"` |
| A secret file is offered as a source | protection triggered (`.ssh`, keys, `.env`) | by design; feed materials without secrets |
| `source add` returned an existing S### | URL/SHA-256 dedup — same material | not an error: use the returned ID; to update — `pfs source refresh S###` |
| PDF won't parse | missing `pdftotext` (poppler) or `pypdf` | `brew install poppler` / `pip install pypdf`, verify with `pfs doctor` |
| A web source changed on the server | the content at the URL was updated | `pfs source refresh S###` → backup in `raw/<S###>_old_<sha8>.txt` → `pfs impact S###` → supersede/rebase |
| Want the text of a competitor's JS page | plain WebFetch doesn't render JS | skill `deep-research` (Feynman) or reverse engineering (`rea`), then `--text-file` |

## Claims (C###) and `pfs check`

| Symptom | Cause | Fix |
|---|---|---|
| `Error: A fact without a source is not allowed` | `fact` requires `--source S###` | add a source or change the type to `hypothesis`/`assumption` |
| `Error: Claim C### not found` | typo in the ID | `pfs claim list` — verify IDs |
| The validator rejected a fact on synthetic data | origin=synthetic — hypotheses only | by design; record as `hypothesis` |
| `check complains: a number without a tag` | a number (money/percent) in a document without `[C###]` | find the claim (`pfs claim list`) → add the tag or record a C###; see [[Quality-Gates-EN]] |
| `check --strict` blocks the step | defects in `--strict` mode are stop-gates | fix per `pfs check --json`; the demo's 100/100 is the benchmark |
| A claim became outdated | new data contradicts the C### | `pfs claim supersede --id C### "new" --reason "…" --source S###`; history is preserved |
| A claim was simply wrong | methodology/source was wrong | `pfs claim retract --id C### --reason "…"` |
| Conclusions reference a superseded claim | supersede/retract cut the grounds | `pfs claim rebase` (all) or `--id C###` (one); retracted ones need substantive rework |
| Want to know the cost of a change | — | `pfs impact S###|C###`: claims → conclusions → document lines → decisions |

## Excel, six-pager and reports

| Symptom | Cause | Fix |
|---|---|---|
| Excel opens “empty” | sheets contain formulas, not values — pre-calculation cache | open in Excel/Numbers/LibreOffice/Google Sheets — it calculates on open; the “Input” sheet holds parameters |
| Six-pager numbers ≠ Excel | you edited `calcs.json` after the build | `pfs calc all` → `pfs export --six-pager`; each `calcs.json` value carries a C### in note |
| Excel shows “EXAMPLE” | values missing from `calcs.json` | fill in actual values with C###; defaults come from `tools/pfs/calc.py: DEFAULTS` |
| `pfs export --six-pager` builds workbooks slowly | Excel generation is compute work | it runs as a subagent background task; keep chatting |
| DOCX missing images/formatting | `pfs docx` is a zero-dependency converter | for rich layouts use officecli (PPTX/XLSX/DOCX); simple documents stay with `pfs docx` |

## Hooks and MCP

| Symptom | Cause | Fix |
|---|---|---|
| A hook is “silent” / didn't fire | script exception or no active project | `.claude/hooks/hook_errors.log`; `pfs status`; hooks never crash a session by design |
| WebFetch blocked by a hook | domain outside `allowed_sources` | this is PreToolUse before the request; add the domain to `project.json` |
| MCP pfs-strategist unavailable | `.mcp.json` not configured or server not running | restart the environment; the CLI equivalent always works: `python3 -m tools.pfs …` |
| Linear/Lovable MCP not responding | key/OAuth not set up | `LINEAR_API_KEY` in `.env`; Lovable — OAuth `/mcp` → Authenticate; integrations are optional |
| Cost in `pfs status` not updating | the Stop hook counts idempotently from transcripts | normal outside Claude Code; manual entry — `pfs log "…" --usd N` |

## Environment and components

| Symptom | Cause | Fix |
|---|---|---|
| Subagent/skill not showing | components load at session start | restart the Claude Code session |
| `ModuleNotFoundError: tools` | you are not in the repo root | `cd` into the clone |
| Tests fail in bulk | wrong Python or broken clone | `python3 --version` (need 3.9+); re-clone; 969 tests should be green |
| The model ignores the process | AGENTS.md wasn't read in the environment | start the chat with “read AGENTS.md and run `pfs status`”; models per task — `pfs models` |
| A skill conflicts with the methodology | `knowledge/` has priority | by design: methodology outranks skill procedure |

## GitHub Pages and wiki

| Symptom | Cause | Fix |
|---|---|---|
| strategyproduct.ru shows an old version | Pages/CDN cache | hard reload (Ctrl/Cmd+Shift+R); Pages rebuilds after a push — wait a minute |
| A wiki link leads to a missing page | page not created or a typo in the name | check names against the wiki map: [[Home-EN]]; RU/EN pairs: `X.md` + `X-EN.md` |
| The wiki sidebar didn't update | `_Sidebar.md` cache | open any page again; browser cache — hard reload |

## Command bundles for diagnostics

Typical sequences instead of scattered commands:

**“Something is off, but what?”**
```bash
pfs doctor && pfs status && pfs check --strict
```

**“Audit the project's evidence chain”**
```bash
pfs source list && pfs claim list && pfs impact C001
```

**“Rebuild the report from scratch”**
```bash
pfs calc all && pfs export --six-pager && pfs export
```

**“Trace where a document's number came from”**
```bash
pfs claim list --kind fact      # all facts
pfs impact C016                 # who references it
```

**“Cross-check the wiki against the repo”**
```bash
grep -rn "Step N/12" projects/*/outputs/REPORT.md   # the run marker in the report
grep -c "C0" projects/*/claims.jsonl                # claim registry size
```

## More field cases

| Symptom | Cause | Fix |
|---|---|---|
| `pfs status` shows the wrong project | another project is active in another directory/session | `pfs list` → `pfs use <right one>`; or one-off: `pfs --project <slug> status` |
| `pfs decision due` is empty but you expected a reminder | the decision has no `--review` date or it's in the future | set `--review YYYY-MM-DD` when creating D###; check — `pfs decision list` |
| `pfs kb search` can't find a known card | the index is stale after `knowledge/` edits | `pfs kb index` (rebuild + link validation) |
| `pfs data profile` fails on a big CSV | file exceeds memory or a non-standard delimiter | check encoding/delimiter; profile a sample; for XLSX pass `--sheet` |
| The active Excel sheet isn't the one you want | normal: the workbook opens on “Input” | edit parameters on “Input” — calculated sheets recompute |
| `pfs interview save` marked it synthetic, but it's a real interview | origin not specified | register real interviews via `pfs source add <file> --origin interview` |
| `pfs media add` rejected the description | description empty or contains interpretations | description = only what is visible/audible; interpretations go as separate C### |
| `pfs ux scaffold` demands a source | the frame is built from a registered source | first `pfs source add` the material, then `pfs ux scaffold S### --focus "…"` |
| “build a six-pager” refused | documents 02/03/04/06 not ready | wait for steps situation…validation or finish the current step |
| `pfs export --deck` made HTML, but you need PPTX | the deck is HTML 16:9 by design | PPTX — via officecli / skill deck; HTML opens in a browser and prints to PDF |
| `pfs cost --window` shows odd numbers | the window filters by transcript time | set the range: `--since` / `--until` ISO dates |
| A hook logs but everything works | a warning, not an error | read `hook_errors.log`; the session continues by design |
| macOS: “Permission denied” on `.env` | file permissions | `chmod 600 .env`; the file must be git-ignored (`git check-ignore .env`) |
| The agent offers to import external plans | a skill/marketplace route | your call: imports pass conflict checks against your decisions |

## 2-minute diagnostic checklist

1. `pfs doctor` — Python 3.9+? PDF tools? card count (88)? active project?
2. `pfs status` — the right project? which step? any human wait?
3. `pfs next` — overdue commitments? open questions?
4. `pfs check --strict` — which document defects?
5. `.claude/hooks/hook_errors.log` — fresh entries?
6. `python3 -m unittest discover -s tests` — 969 tests green?

If all six are fine and the problem persists — reproduce it on a test project (`pfs new "Test" "…"`)
and open an issue.

## Escalation

Symptom not listed? The order:

1. `pfs doctor` + `pfs status` + `pfs next` — answers 80% of cases.
2. Journals: `projects/<slug>/log.jsonl` and `.claude/hooks/hook_errors.log`.
3. [[FAQ-EN]] — the same cases in Q&A form.
4. An issue at https://github.com/Fighter90/product-factory-strategist — attach `pfs doctor` output,
   the symptom, and expected behavior (no confidential data).

Related: [[FAQ-EN]] · [[Glossary-EN]] · [[Quality-Gates-EN]] · [[Security-and-Privacy-EN]] · [[Home-EN]]
