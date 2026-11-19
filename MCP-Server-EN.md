# MCP-Server-EN — pfs-strategist (18 tools)

> 🇷🇺 Русская версия: [[MCP-Server]]

> Source: `tools/pfs/mcp_server.py`, `.mcp.json`. Transport: stdio, JSON-RPC 2.0 (line-delimited),
> **zero external dependencies** — the same stdlib code as the CLI. Registered as the server
> `pfs-strategist` ([[Compliance-EN]]: 18 tools).

## Setup

`.mcp.json` at the repo root is picked up by Claude Code / Cursor automatically:

```json
{
  "mcpServers": {
    "pfs-strategist": { "command": "python3", "args": ["-m", "tools.pfs.mcp_server"] },
    "linear":  { "…": "npx -y mcp-server-linear, LINEAR_API_KEY from .env" },
    "lovable": { "type": "http", "url": "https://mcp.lovable.dev", "…": "OAuth: /mcp → Authenticate" },
    "rea":     { "command": "npx", "args": ["-y", "rea-agents@6.7.0", "mcp"] }
  }
}
```

Manual check that the server is alive: `python3 -m tools.pfs.mcp_server` — it listens on stdin.
The other servers in `.mcp.json` (Linear, Lovable, Rea) are environment integrations, not part of
pfs ([[Lovable]]).

## The 18 tools

| # | Tool | Arguments (required in bold) | Purpose |
|---|---|---|---|
| 1 | `pfs_status` | — | active project state: steps, next action, questions for the owner, cost |
| 2 | `pfs_route` | `request`, `override` | request scenario, required maps and per-step models; `override` forces a scenario |
| 3 | `pfs_kb_search` | **`query`**, `with_project` | BM25 search over the knowledge base (111 RU maps + 111 EN mirrors) with Russian stemming |
| 4 | `pfs_source_add` | **`target`**, `title`, `origin`, `published` | register a source: URL or file (pdf/docx/xlsx/csv/html/md); origin: public/own/interview/synthetic |
| 5 | `pfs_claim_add` | **`text`**, **`kind`**, `source`, `derived_from`, `confidence`, `quote` | write a claim (fact/hypothesis/forecast/assumption/inference); a fact requires a source |
| 6 | `pfs_claims` | `kind` | table of active claims, filter by kind |
| 7 | `pfs_check` | — | quality control of documents and the registry ([[Quality-Gates-EN]]) |
| 8 | `pfs_impact` | **`id`** | which inferences, documents and decisions are affected by a change to C###/S###/D### |
| 9 | `pfs_decisions_due` | — | what to decide now: overdue items, revisions, stale grounds |
| 10 | `pfs_models_pick` | **`task`** | which model to use for a task (from `config/models.json`) |
| 11 | `pfs_next` | — | "what to decide now" summary: step, human expectations, commitments, revisions, open questions |
| 12 | `pfs_source_refresh` | **`sid`**, `max_chars` | re-fetch web source S###: sha256 delta, old text backed up to `raw/`, injection-phrase count |
| 13 | `pfs_data_funnel` | **`file`**, **`steps`**, `user`, `date`, `sheet` | funnel over a table (csv/xlsx): unique users at each step |
| 14 | `pfs_data_stats` | **`file`**, **`col`**, `group`, `sheet` | descriptive column stats: n, mean, median, stdev, percentiles, 95% CI |
| 15 | `pfs_interview_guide` | **`persona`**, **`topic`** | interview-guide scaffold → `interviews/synthetic/guide_<persona>.md` |
| 16 | `pfs_interview_save` | **`path`**, **`persona`**, `title` | register an AI-respondent transcript (origin=synthetic → hypotheses only) |
| 17 | `pfs_media_add` | **`path`**, **`description`**, `title`, `origin` | media file: copy to `sources/raw/`, a "only what is visible/audible" description becomes a kind=media source |
| 18 | `pfs_ux_scaffold` | **`source_id`**, `focus` | UX-analysis scaffold over the 10-heuristic checklist → `analysis/ux_<S###>.md` |

## How it works inside

- **Tools 1–10 are CLI wrappers**: they call `cli.main(…)` capturing stdout/stderr into the MCP
  response. Arguments map 1:1 onto CLI flags (`pfs_source_add` → `source add --origin … --published …`).
- **Tools 11–18 (`DIRECT`)** call the `project`, `sources`, `data`, `participate` modules directly —
  some of them have no separate CLI command (`pfs_next`, `pfs_source_refresh`).
- **The response** carries both human-readable text and `structuredContent` for the machine; an
  error sets `isError: true` with a message. An exception inside one call cannot take the server
  down: the method returns a JSON-RPC error.
- **The project is the active one**, the same as the CLI's (`pfs use`): CLI and MCP share one state.
- `pfs_claim_add` passes `--confidence` (high/medium/low), `--source S###`, `--from C###,…`,
  `--quote "…"` — every registry guarantee applies ([[Architecture-EN]] §4).

## Call examples

```json
{"name": "pfs_claim_add",
 "arguments": {"text": "Resume builders: $1.2–2.4B, aggregators' estimates differ ×2",
               "kind": "fact", "source": "S004", "confidence": "medium",
               "quote": "resume builder market size estimates vary ×2"}}
```

```json
{"name": "pfs_impact", "arguments": {"id": "C016"}}
→ which inferences, 04/05/06 document lines and decision D001 are affected by retracting C016
```

```json
{"name": "pfs_data_funnel",
 "arguments": {"file": "projects/демо/analysis/synthetic_funnel.csv",
               "steps": "visit,signup,pay", "user": "user_id"}}
```

The same code from a shell wherever MCP is unavailable:

```bash
python3 -m tools.pfs claim add "…" --kind fact --source S004 --quote "…"
python3 -m tools.pfs impact C016
python3 -m tools.pfs data funnel file.csv --steps visit,signup,pay --user user_id
```

## A JSON-RPC session example

The server speaks line-delimited JSON-RPC over stdio: a request is one JSON line, the response is one line.

```jsonc
// → initialize
{"jsonrpc": "2.0", "id": 1, "method": "initialize",
 "params": {"protocolVersion": "2024-11-05", "capabilities": {}, "clientInfo": {"name": "claude-code"}}}
// ← {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05",
//     "serverInfo":{"name":"pfs-strategist","version":"0.1.0"},"capabilities":{"tools":{}}}}

// → tools/list
{"jsonrpc": "2.0", "id": 2, "method": "tools/list"}
// ← 18 descriptors: name, description, inputSchema (JSON Schema, additionalProperties: false)

// → tools/call
{"jsonrpc": "2.0", "id": 3, "method": "tools/call",
 "params": {"name": "pfs_status", "arguments": {}}}
// ← {"result": {"content": [{"type": "text", "text": "Project: demo (CVStart) · …"}],
//     "structuredContent": {"…": "…"}, "isError": false}}

// → an unknown tool
{"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "pfs_export", "arguments": {}}}
// ← {"jsonrpc":"2.0","id":4,"error":{"code":-32602,
//     "message":"Unknown tool pfs_export"}}   // export exists in the CLI only
```

A tool-level error (for instance, `pfs_claim_add` with a fact and no source) arrives as a normal
response with `"isError": true` and the text "Error: a fact without a source is not allowed" — the
server keeps running; an exception inside a call is wrapped into a JSON-RPC error, the session never
crashes.

## Where MCP servers work

| Environment | pfs-strategist | Notes |
|---|---|---|
| Claude Code | yes, from `.mcp.json` automatically | plus the Linear/Lovable/Rea servers from the same file |
| Cursor | yes | native tool-calls instead of shell |
| OpenCode / Codex / Copilot | yes, if the environment reads `.mcp.json`; otherwise the CLI via shell | same guarantees |
| No MCP at all | CLI `python3 -m tools.pfs` | full reference — [[CLI-Reference-EN]] |

## What MCP does not cover (and where to get it)

Some CLI capabilities are deliberately not duplicated in MCP — they belong to final steps and
manual work ([[CLI-Reference-EN]]):

| CLI command | In MCP | When needed |
|---|---|---|
| `pfs export`, `pfs export --six-pager`, `--deck` | no | the final report, six-pager, HTML deck (step 9) |
| `pfs calc all` | no | Excel attachments (unit economics, growth, cohorts, market) |
| `pfs docx` | no | Markdown → Word for sending |
| `pfs decision add/done/rebase` | partially (`pfs_decisions_due` is read-only) | recording the decision — step 10, done by the main agent |
| `pfs data profile`, `pfs data cohort` | no | table profile and cohorts — the `data-analyst`'s job |
| `pfs questions <step>` | no | step question blocks (the main agent) |
| `pfs models escalate/use/sync` | no | configuration, not task work |
| `pfs kb index`, `pfs doctor` | no | knowledge-base maintenance |

Tool schemas are strict: `additionalProperties: false` and `enum` lists for `kind`, `origin`,
`confidence` — the environment cannot invent an argument that does not exist.

## Diagnostics

- `ping` is supported (`{"jsonrpc":"2.0","id":0,"method":"ping"}` → `{"result":{}}`).
- The server keeps no external logs: errors come back in the call response; work events go to the
  project's `log.jsonl` (via hooks and the CLI), cost goes to `costs.json`.
- If a tool is "not found" in your environment — check that `.mcp.json` was read and the server
  starts (`python3 -m tools.pfs.mcp_server` with no arguments must not crash), and that an active
  project is set with `pfs use`.

## CLI vs MCP

| | CLI `python3 -m tools.pfs` | MCP `pfs-strategist` |
|---|---|---|
| Where it runs | any environment with Python 3.9+ (shell call) | MCP-capable environments: Claude Code, Cursor, etc. |
| Coverage | full reference: 25+ subcommands including `export`, `calc`, `docx`, `questions`, `decision` ([[CLI-Reference-EN]]) | 18 tools — the everyday core; no `export`/`calc`/`docx` |
| How the agent calls it | via Bash with permission `Bash(python3 -m tools.pfs:*)` | native tool-call |
| Result | text on stdout (+ `--json` on some commands) | text + `structuredContent` |
| Guarantees | identical: same code, same active project, same state | identical |

The guarantees do not differ: a fact without a source is rejected either way. Full parity is rarely
needed — export and Excel happen at final steps, where the agent is in a shell anyway.

See also: [[CLI-Reference-EN]] · [[Hooks-EN]] · [[Routing-and-Models-EN]] · [[Quick-Setup-EN]] ·
[[Glossary-EN]]
