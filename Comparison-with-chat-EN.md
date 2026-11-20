# Comparison-with-chat-EN — the agent vs a regular AI chat

> A comparison along the axes that affect the cost of a wrong decision, not the "beauty of the answer".
> Methodology and the plain-chat baseline: [docs/demo/comparison.md](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/demo/comparison.md),
> [docs/demo/compare.py](https://github.com/Fighter90/product-factory-strategist/blob/main/docs/demo/compare.py).
> Russian version: [[Comparison-with-chat]].

## The core difference in one line

A regular chat produces an **answer-text**. The agent produces **documents with registries**, where
every number can be dereferenced to a source, every conclusion has a type and a grade, the options have
been attacked, the decision carries commitments and a review date — and all of it is verified by
commands, not by eye.

## The axis-by-axis table

| Axis | A regular AI chat | The agent (Product Factory Strategist) |
|---|---|---|
| **Source of every number** | nowhere: the numbers come from the model's "memory" and cannot be checked | every number has a [C###] tag → a source [S###] → the saved text in `sources/S###.md`; the CVStart demo: 10 sources, 20 claims |
| **Claim type and strength** | everything sounds equally confident — facts, guesses and fabrications are indistinguishable | a mandatory type: fact / hypothesis / forecast / assumption / inference + an A–D evidence grade; the tool refuses to record a fact without a source |
| **Synthetic data and surveys** | "users said that…" with no distinction | `origin=synthetic` — AI respondents and modeled data yield hypotheses only; the code keeps them out of facts |
| **Attacking your own options** | options are served as a list; self-criticism is limited to a polite "however" | a dedicated red-team subagent attacks every option: the demo — 20 hits (15 objections + 5 hidden assumptions), including against the recommended one |
| **Stop thresholds** | usually absent | a validation plan with 3 outcomes and numeric thresholds + counter-metrics; in the demo: continue ≥ 40 / change 20–40 / stop < 20 with activation < 35% |
| **A decision with commitments** | ends with a recommendation | a D### record: C### grounds, an owner, a metric "0 → ≥40 @date", a K1 commitment "what\|who\|when", a review date, triggers |
| **Revision on new data** | ask again and the answer is rebuilt from scratch, losing the links | `claim supersede` (with history) → `pfs impact` (which conclusions, lines, decisions are affected) → `decision rebase` |
| **State between sessions** | a new chat = lost context | state in files (`state.json`, registries); the SessionStart hook feeds the status and `decision due` into every new chat |
| **The action log** | none | `log.jsonl`: what the agent did and when at each step; 12 steps with human pauses |
| **Third-party verifiability** | "take my word for it" or read the text and google manually | commands: `unittest` (969 tests of the tool rules), `check --strict` (document gates; the demo — 100/100), `pfs impact`, `decision due` |

## The same number in two worlds

Take a market estimate from the CVStart demo and watch what happens to it.

**A regular chat:** "The resume builders market is estimated at roughly $1.8B and is growing fast."
One concrete number, a confident tone. Impossible to verify: where $1.8B came from, for which year,
who computed it — unknown. A month later the same chat will answer $1.5B or $2.3B to the same
question, and both answers will be equally "convincing".

**The agent:** "The resume builders market: a $1.2–2.4B estimate range [S006][C005]." Then the chain:

```
C005 (fact, grade C)
 └─ source S006 — wiseguyreports.com, the "resume-builder-market" report, text saved in sources/
     └─ a note on the claim: "aggregator estimates disagree by 2×"
         └─ the number appears in: 01_research_plan.md (Q1) · 02_situation.md · 03_options.md (options)
             └─ a ground of decision D001 (grounds: C005)
```

If a new report with a different estimate is published tomorrow: `pfs source refresh S006` → a sha256
delta → `pfs claim supersede --id C005 …` → `pfs impact C005` lists all four documents and the decision
the new figure touches. In the chat world this chain simply does not exist — there is nothing to "show".

## Questions the chat will not ask, but the agent must

A regular chat answers the very first "how should we monetize?" question with a three-page essay.
The agent must first fix the frame (`pfs ask`, ≤3 questions) — because without it the options are
incomparable:

| Intake question in the demo | Why you cannot compare without it |
|---|---|
| "What decision are we making?" | choosing a strategy is a fork; "write an essay on monetization" is a different task |
| "What counts as success (the comparison axis)?" | in the demo: growth of paying users and ARR; without the axis, A and E could not be scored at all |
| "What are the hard constraints?" | in the demo: MIT core, solo, local-mode trust; they filtered the options before generation (dual-license died on exactly the licensing constraint) |

The demo's three pauses — confirming the brief, choosing option B, approving D001 — follow the same
logic: significant decisions are made by the human; the agent prepares the material and the guarantees.

## A measurement on the same task (a historical run)

The same request was given to the agent and to a regular chat (a model without tools or a knowledge
base); the results were compared by `docs/demo/compare.py`. The measurement was made on an earlier demo
(demo-antispam, now in commit history); the methodology is reproducible:

| Feature | Agent | Regular chat |
|---|---|---|
| lines with numbers | 52 | 0 |
| of them with a source reference | 45 | 0 |
| **number verifiability** | **87%** | **0%** |
| options (headings) | 5 | 5 |
| "keep as is" / "shut down" | yes / yes | yes / yes |
| objections on options | 7 | 0 |
| validation plan: counter-metrics | yes | **no** |

What matters in this table: the regular chat produced **the same set of sections** and even 5 options —
the shape of the answer does not distinguish it from the agent's work. The differences are in
verifiability (87% vs 0% of numbers having sources), in the objections and in the counter-metrics —
that is, in what can be checked after reading.

## Three levels of verification: why "asking the chat to be careful" is not the same

| Level | What it verifies | Why a prompt cannot substitute it |
|---|---|---|
| `unittest` (969 tests) | the tool rules: no fact without a source; synthetic ≠ fact; sha256 dedup; SSRF protection; impact | executable code with guarantees, not a wish in a system prompt |
| `check --strict` | document compliance with the gates: tagged numbers, ≥3 options, "keep as is", objections per option, 5 sections of the validation plan | the gate fails with a non-zero exit code — CI can block "a document without evidence" |
| Registries (S###/C###/D###) | the chain number → claim → source → decision | the links live in files and survive any session; the model does not "forget" them because it does not store them |

Asking "always cite sources" in a prompt works until the model forgets it and until nobody checks.
Here the same rule stands three times: in the agent's instructions, in the tool code, and in the gates —
and it is verified by a command a third party can run.

## What the agent adds "between the lines" of a chat

- **A fork to the human.** A chat answers immediately; the agent must stop at intake, choice and
  decision — in the CVStart demo there were three pauses: confirming the brief, choosing option B,
  approving D001.
- **Its own error is an event, not "noise".** If a ground is retracted, `pfs check` will not let the
  document stay silent; in the demo this is how drifting [C###] links and the source-numbering shift
  were caught (see [[Demo-CVStart-EN]], "Mistakes along the way").
- **The cost of the decision is visible in advance.** "Stop" in the validation plan is a pre-written
  admission that option E (shut down commerce) is a legitimate outcome, not a defeat.
- **An influence diagram.** `pfs impact C016`, before changing a unit-model assumption, shows which
  options, documents and decisions the edit will touch — in a chat, editing an assumption silently
  desynchronizes half of the text.

## Honestly: when a regular chat is enough

The agent is not a universal upgrade over chat. A chat is faster and sufficient when:

- you need **a single fact or an explanation** ("what is LTV/CAC", "how is MRR computed") — the
  process overhead does not pay off;
- the task is **not a decision but a draft**: sketching an email, headlines, a meeting agenda;
- you are **not going to verify** the numbers and will make no commitments based on them — then you
  do not need registries;
- the question lives **inside one session** and does not need to continue weeks later;
- the cost of an error is low: you can fix it by asking again;
- the task is **a letter or a message**, not a choice: a comms strategy is step 7 in the agent, but
  the letter itself is better written by a chat.

The agent pays for itself when the answer becomes the basis of a **decision with money and deadlines**:
a launch strategy, a monetization choice, shutting down a direction. Then verifiable numbers, attacked
options and commitments with a review date are not "bureaucracy" — they are a way to remember a month
later why exactly this was decided, and to notice if the grounds have collapsed. A practical rule: if
in a month you will have to explain to a third party **why** the decision was made and **where** the
numbers came from — that is work for the agent; if not, a chat is enough.

See also: [[Demo-CVStart-EN]] · [[Validation-Plans-EN]] · [[Decisions-and-Monitoring-EN]] · [[Verification]]

## Common objections, answered

| Objection | Answer |
|---|---|
| "A regular chat can also use tags if you ask it to" | It can — until the context runs out and until anyone checks. Here the same rule stands three times (instruction → code → gate) and is enforced independently of the model's mood: the tests and `check --strict` do not "ask", they verify. |
| "You could just save the chat's answer to a file" | You would have a file — not a registry: the tag would not point to saved source text, retracting a ground would highlight nothing, `impact` would show emptiness, because the link graph does not exist. |
| "It's still an LLM — it can make things up" | Yes, it can: that is why an agent claim is not "the truth" but a record with a type and a grade; shaky spots are hypotheses with a validation plan, not confident paragraphs. The goal is not truth but an honest fork of "what is known / from where / what is not". |
| "Expensive and slow versus one chat request" | The compensations are built in: models per task (fast for extractions, deep for synthesis), `pfs route --economy`, card search instead of reading the whole base. Saving on the stage where money is decided is the leader's separate, conscious bet. |
| "My tasks are simpler — this is overengineering" | Probably. See "Honestly: when a regular chat is enough" above — the process is built for decisions with a cost of error, not for any question. |

## Summary: what to pick for which task

| Task | Tool |
|---|---|
| a fact, an explanation, a translation, an email draft | a regular chat |
| a one-off opinion on "what to do" with no commitments | a regular chat (knowing it is 0% verifiable numbers) |
| choosing a strategy / monetization / launch | the agent: options + red team + validation plan + D### |
| a decision you will have to defend before a committee | the agent: REPORT + a six-pager with registries |
| work that continues weeks later | the agent: state in files, `pfs next` and `decision due` at every return |
