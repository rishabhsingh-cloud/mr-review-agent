# MR Review Agent

An AI reviewer for merge requests on **self-hosted GitLab**.

A developer on an allowlist comments `/review` on a merge request. GitLab sends that
comment to this service as a webhook. A background worker fetches the MR, has a panel
of specialist LLM agents review it (correctness, security, scale, tests, lean code),
merges and filters what they found, decides whether the result can be posted without a
person checking it, and then either posts inline comments plus a summary note back on
the MR or holds the review for a human to approve on a dashboard. Every LLM call, tool
call and cent of spend is recorded in Postgres.

Everything runs on one Postgres instance (pgvector + pgvectorscale + TimescaleDB). It
holds the job queue, the review records, the code search index and the time-series
event log. There is no Redis, no separate vector database and no frontend build.

> **GST content in reviews.** The correctness agent checks money, tax-rounding,
> financial-year and GSTIN/PAN handling (see [Specialists](#5-the-specialist-panel)).
> Its findings are code-review hints, not tax or legal advice. GST rules change
> through CBIC/GSTN notifications, so verify any statutory point against the
> official source before relying on it for client filings.

---

## Contents

1. [The 30-second version](#1-the-30-second-version)
2. [Architecture](#2-architecture)
3. [Triggering a review](#3-triggering-a-review)
4. [What happens during a review, step by step](#4-what-happens-during-a-review-step-by-step)
5. [The specialist panel](#5-the-specialist-panel)
6. [Two review modes: single-shot and tools](#6-two-review-modes-single-shot-and-tools)
7. [The review graph](#7-the-review-graph)
8. [Findings, aggregation and the gates](#8-findings-aggregation-and-the-gates)
9. [The agent tool loop](#9-the-agent-tool-loop)
10. [Agent tools](#10-agent-tools)
11. [The code checkout (workspace)](#11-the-code-checkout-workspace)
12. [Language servers (LSP)](#12-language-servers-lsp)
13. [RAG: the code search index](#13-rag-the-code-search-index)
14. [LLM providers and model routing](#14-llm-providers-and-model-routing)
15. [What gets posted to GitLab](#15-what-gets-posted-to-gitlab)
16. [Human-in-the-loop (HITL)](#16-human-in-the-loop-hitl)
17. [Cost tracking and the daily budget](#17-cost-tracking-and-the-daily-budget)
18. [Telemetry](#18-telemetry)
19. [Database schema](#19-database-schema)
20. [HTTP API](#20-http-api)
21. [Dashboard](#21-dashboard)
22. [Configuration reference](#22-configuration-reference)
23. [Running it locally](#23-running-it-locally)
24. [Command-line tools](#24-command-line-tools)
25. [Evals](#25-evals)
26. [Tests](#26-tests)
27. [Deployment](#27-deployment)
28. [Security and data handling](#28-security-and-data-handling)
29. [Known limitations](#29-known-limitations)
30. [Repository layout](#30-repository-layout)

---

## 1. The 30-second version

```
/review comment on MR ──► POST /webhooks/gitlab ──► jobs table ──► worker
                                                                     │
   ┌─────────────────────────────────────────────────────────────────┘
   ▼
fetch MR + diffs ─► budget check ─► (optional) checkout MR head + start language servers
   ─► retrieve related code (RAG) ┐
   ─► "understand" agent briefs  ─┘ (tools mode only)
   ─► 5 specialists review in parallel
   ─► drop findings with no concrete failing case, merge duplicates
   ─► "verify" agents try to disprove each finding (tools mode only)
   ─► gate: auto_post | hitl | escalate
   ─► auto_post: inline comments + summary note on the MR
      hitl/escalate: held, shown on the dashboard for a person to approve or reject
   ─► persist review, findings, per-call cost and timing
```

Two things make it more than "send the diff to an LLM":

- **No case, no finding.** Every finding must name a concrete input or situation and
  the specific wrong result it causes. Findings without one are dropped before anyone
  sees them.
- **Findings get checked against the code.** In tools mode the agents read a real
  checkout of the MR, follow callers with a language server, compare against the code
  before the MR, and a separate verifier tries to disprove every finding before it is
  posted.

---

## 2. Architecture

Full diagram: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) ([SVG](docs/architecture.svg)).

| Process | Entry point | What it does |
|---|---|---|
| `api` | `uvicorn app.main:app` | Receives GitLab webhooks, serves the read/HITL API and the dashboard. Never calls an LLM. Returns in milliseconds. |
| `worker` | `python -m app.worker.worker` | Polls the `jobs` table, runs reviews and index builds. All LLM, git, LSP and GitLab-write work happens here. |
| `migrate` | `alembic upgrade head` | One-shot schema migration; `api` and `worker` start only after it succeeds (Docker Compose). |
| `db` | `timescale/timescaledb-ha:pg16` | Postgres 16 with TimescaleDB, pgvector and pgvectorscale. |

External systems:

- **GitLab REST API** (python-gitlab): read the MR, its diffs and project metadata;
  post discussions and notes; download repository archives.
- **GitLab git-over-HTTPS**: clone/fetch bare mirrors for the code checkout (tools
  mode and indexing).
- **An LLM provider**: any OpenAI-compatible endpoint (OpenAI, DeepSeek, vLLM, Ollama)
  or Anthropic.
- **OpenAI embeddings** (`text-embedding-3-large`, 256 dimensions): only when RAG is on.

The three "lanes" of data in Postgres:

| Lane | Tables | Purpose |
|---|---|---|
| Memory | `code_chunks` | Code search index (vector + full-text). |
| Truth | `repositories`, `mr_review_records`, `finding_records`, `hitl_reviews`, `hitl_feedback`, `webhook_deliveries`, `jobs` | What was reviewed, what was found, what humans decided, the job queue. |
| Time | `agent_events` (TimescaleDB hypertable) | Append-only trace of every LLM call, tool call, embedding cost and review outcome. Drives the cost ledger. |

---

## 3. Triggering a review

### 3.1 The command

Comment on a merge request:

```
/review              # full panel: correctness, security, scale, tests, lean
/review security     # one specialist only
/review correctness
/review scale
/review tests
/review lean
```

Rules (`app/webhooks/parser.py`):

- The command must be the **first whitespace-separated token** of the comment. `see
  /review later` and `/reviewer` do not trigger.
- The command text is configurable with `REVIEW_COMMAND` (default `/review`).
- The second token, if it is a known scope, narrows the review to that specialist.
  Anything else (or nothing) means `all`.
- Old scope names still work and map to the new agents:

  | You type | Runs |
  |---|---|
  | `quality`, `bugs` | `correctness` |
  | `perf` | `scale` |
  | `docs` | `lean` |

- Only comments on merge requests count (`noteable_type == "MergeRequest"`). Comments
  on issues, commits or snippets are ignored.

### 3.2 What the webhook endpoint does

`POST /webhooks/gitlab` (`app/api/webhooks.py`), in order:

1. **Token check.** `X-Gitlab-Token` must equal `WEBHOOK_SECRET`, compared in constant
   time. If `WEBHOOK_SECRET` is empty, **every** request is refused. Failure → HTTP 401.
2. **Push events** (see [RAG sync](#134-keeping-the-index-fresh)). If the payload is a
   push to the project's default branch:
   - RAG off → `{"status": "ignored", "reason": "rag disabled"}`.
   - Otherwise it records `push:<project_id>:<after_sha>` in `webhook_deliveries`
     (duplicate → `{"status": "duplicate"}`) and queues a `reindex_push` job →
     `{"status": "reindex_queued", "job_id": N}`.
3. **Note events.** If it is not a `/review` comment on an MR → `{"status": "ignored"}`.
4. **Allowlist.** The comment author's GitLab username must be in
   `REVIEWER_ALLOWLIST` (comma-separated). A `*` entry allows any non-empty username.
   Not allowed → `{"status": "unauthorized"}` (HTTP 200, so GitLab does not retry).
5. **Idempotency.** The key `<project_id>:<mr_iid>:<note_id>` is inserted into
   `webhook_deliveries`, which has a unique constraint. A redelivered webhook hits the
   constraint → `{"status": "duplicate"}`. Each new `/review` comment has a new note
   id, so commenting again always triggers a fresh review.
6. **Enqueue.** A `review_mr` job is inserted with `project_id`, `mr_iid`, `note_id`,
   `scope`, `triggered_by` (the username) and `head_sha` →
   `{"status": "queued", "job_id": N, "scope": "<scope>"}`.

The endpoint never calls GitLab or an LLM, so it answers well inside GitLab's webhook
timeout.

### 3.3 The job queue and worker

`app/queue/jobs.py`, `app/worker/worker.py`.

- Jobs live in the `jobs` table: `job_type`, JSON `payload`, `status`
  (`queued` → `running` → `done` | `failed`), `attempts`, `max_attempts` (3),
  `run_after`, `claimed_by`, `last_error`.
- The worker polls every **2 seconds** when idle. It claims the oldest runnable job with
  `SELECT … FOR UPDATE SKIP LOCKED`, so several workers can run side by side and never
  take the same job.
- Each job runs in its own DB session. If the handler raises, the job goes back to
  `queued` with a linear backoff of `30 s × attempts`, until `max_attempts` is reached,
  then it is `failed` with the error (first 4000 chars) in `last_error`.
- Handlers:

  | `job_type` | Handler | Does |
  |---|---|---|
  | `review_mr` | `handle_review_mr` | `run_live_review` (section 4), then commits. |
  | `reindex_push` | `handle_reindex_push` | Incremental index refresh after a default-branch push. No-op when RAG is off. |
  | `index_full` | `handle_index_full` | Full index rebuild of a project's default branch. No-op when RAG is off. |

- The worker processes **one job at a time** per process. Parallelism inside a review
  is bounded by `REVIEW_CONCURRENCY`. To review several MRs at once, run more worker
  processes.

---

## 4. What happens during a review, step by step

`run_live_review` in `app/orchestrator/service.py`:

1. **Fetch from GitLab** (in a thread, because python-gitlab is synchronous): the
   project, the MR, and `mr.changes()` (per-file unified diffs plus `diff_refs`:
   `base_sha`, `start_sha`, `head_sha`). The review always uses the MR's head **at the
   time the job runs**, not the commit from the webhook payload.
2. **Repository row.** Find or create the `repositories` row for this GitLab project id.
3. **Review row.** Insert an `mr_review_records` row with status `running`, the head
   SHA, scope, who triggered it, and a new `trace_id`.
4. **Budget guard.** Sum today's recorded spend. If it already meets
   `DAILY_BUDGET_USD`, mark the review `blocked`, write the reason into `summary`, and
   stop. Nothing is posted.
5. **Per-review budget tracker.** A `ReviewBudget` starts from today's spend and adds
   every LLM and embedding cost as the review runs, so tool loops can stop early (section 17).
6. **RAG setup** (only if `RAG_ENABLED=true`). Build a searcher over this repository's
   index that **excludes every file the MR touches** (the index has the old,
   default-branch copy of those files). If the repo has never been indexed, queue one
   `index_full` job and note "this repository was not indexed yet (first index queued)"
   in the summary.
7. **Tools setup** (only if `TOOLS_ENABLED=true` and the provider supports tool calls).
   - Check out the MR head into a temporary directory (section 11). If that fails, the
     review carries on in diff-only mode and the summary says "the code could not be
     checked out, so agents saw only the diffs".
   - Start a language-server pool over the checkout (lazy: servers start on first use).
   - Build the `Toolbox`: file tools always; LSP tools; base-version tools if the
     checkout came from git and the MR's `base_sha` is valid; `search_index` if RAG is on.
8. **Build per-file units.** For every changed file, skip it if it is deleted, has an
   empty diff, or is generated/lock/binary (`*.lock`, `*.min.js`, `*.map`, images,
   fonts, archives, `*.snap`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`,
   `poetry.lock`, `Pipfile.lock`, `go.sum`, `composer.lock`, `Cargo.lock`). Each diff is
   capped at `REVIEW_MAX_FILE_DIFF_CHARS` (40 000) and marked
   `[diff truncated for length]` when cut.
9. **Run the review graph** (section 7).
10. **Tear down** the checkout and language servers. This always happens, on success,
    error or cancellation, and before anything is posted.
11. **"Not checked" notes.** Collected for the summary: files whose diff was truncated,
    agents that errored (e.g. ``correctness on `path` ``), and the tools/index notes above.
12. **Publish** only if the gate says `auto_post` **and** there is at least one finding
    (section 15).
13. **Persist and record** (one transaction, committed by the worker):
    - one `llm_call` event per agent run (specialists, understand, verify) and one
      `tool_call` event per tool call;
    - one `embedding` event for query-embedding spend;
    - one `review` event with the gate decision and total cost;
    - the review row is finalized: status, total cost, `summary` (the gate reason),
      `completed_at`;
    - one `finding_records` row per final finding (`status` `posted` or `held`);
    - a `hitl_reviews` row with status `pending` if the gate said `hitl` or `escalate`.

Review statuses:

| Status | Meaning |
|---|---|
| `running` | In progress. Not committed until the review ends, so other sessions never see it. |
| `blocked` | Daily budget was already used up; nothing ran. |
| `completed` | Gate was `auto_post` (posted, or nothing to post), or a human approved it. |
| `pending_review` | Gate was `hitl`; waiting on a human. |
| `escalated` | Gate was `escalate`; waiting on a human (see [limitations](#29-known-limitations)). |
| `publishing` | A human clicked approve and the findings are being posted right now. |
| `rejected` | A human rejected it; nothing was posted. |

---

## 5. The specialist panel

`app/agents/specialists.py`, prompts in `app/agents/prompts.py`.

| Agent | Looks for | Model |
|---|---|---|
| `correctness` | Wrong results, crashes, missed edge cases (empty, zero, last item, None), off-by-one, wrong conditions, callers broken by a changed signature/return/behaviour, a fix applied in one caller while the shared function stays broken. **GST-specific:** money and tax in `Decimal` or integer paise (never float); explicit, correct rounding (paise, `ROUND_HALF_UP` where needed); IST vs UTC handled on purpose so due dates and filing periods don't shift; financial-year boundaries (31-03 / 01-04) and month ends; GSTIN / PAN / state codes validated before use. | `REVIEW_MODEL` |
| `security` | Injection (SQL, command, template), hardcoded secrets, auth/authz bypass, missing input validation, unsafe deserialization, path traversal, SSRF, weak crypto or randomness, sensitive data in logs. Also data loss: swallowed errors, writes in the wrong order, multi-step writes with no transaction, deletes/updates without a filter. `critical` only for exploitable or data-corrupting issues. | `REVIEW_MODEL` |
| `scale` | Check-then-write races between requests or workers, duplicate work across processes, unbounded memory or lists, a query/API call per item in a loop, O(n²) on large input, per-process state that must be shared, network calls without timeouts. | `REVIEW_MODEL` |
| `tests` | Risky new or changed logic with no test that would fail if it broke (branches, parsers, money/tax maths, security checks, data writes, bug fixes without a regression test). Asks for the **one** most valuable test (input and expected result). No coverage-for-its-own-sake. | `REVIEW_MODEL` |
| `lean` | Code that should not exist, tagged by kind in `category`: `delete` (dead code, unused options), `reuse` (the repo already has a helper; names its path), `stdlib` (the standard library already does it, or a new dependency for a few lines), `yagni` (one-implementation abstraction, config nobody sets), `merge` (near-duplicates), `split` (one function doing unrelated jobs), `stale-doc` (comments/behaviour now wrong). Usually low severity. | `FAST_MODEL` |

Two support agents run only in tools mode:

| Agent | Role | Model |
|---|---|---|
| `understand` | Before review: reads the diffs and touched files, finds **all callers** of every changed function/class/constant, traces the data flow, and works out the expected load from the README/deploy files. Submits an `MrBrief`. Reports no problems. | `REVIEW_MODEL` |
| `verify` | After aggregation: tries to **disprove** each finding against the code (section 8.4). | `REVIEW_MODEL` |

### 5.1 Rules every specialist follows

All five specialist prompts start with the same `SHARED_RULES`:

- Report only issues on lines the diff **adds or changes**, never pre-existing context.
- Every finding needs a `failure_scenario`: "When <input/situation>, <wrong result>."
  No scenario, no finding.
- Re-check before reporting: does that caller exist, can that value be empty, is that
  code really unused?
- Judge scale against the load the code will really see, and say what load was assumed.
- A shortcut marked with a `shortcut:` comment that names its own limit is a decision,
  not a finding, unless the expected load already exceeds that limit.
- Behaviour the MR's own tests or comments say is wanted is a decision, not a bug,
  unless it can produce wrong money, tax or filing figures; then say the MR does it on
  purpose and the owner should confirm.
- Title and failure scenario must describe the same case (same input, side, direction).
- No style, naming, "consider X" ideas, or vague worries.
- Fixes: the smallest change that works, preferably one that deletes code.
- Severity: `critical`/`high` = must fix (bug, security hole, data loss, breaks at the
  expected load; `critical` only for exploitable or data-corrupting); `medium` = should
  fix; `low`/`info` = nice to have.
- Confidence: honest, 0.9+ only when certain. `line_start` = the **new-file** line.
- Plain, simple English for developers of every level.

---

## 6. Two review modes: single-shot and tools

The mode is chosen per review:

| | Single-shot (default) | Tools mode |
|---|---|---|
| Enabled by | `TOOLS_ENABLED=false`, or the provider has no tool calling, or the checkout failed | `TOOLS_ENABLED=true` and the provider supports tools and the checkout worked |
| Unit of work | One LLM call per **(file × specialist)** | One bounded tool-use loop per **(brief × specialist)**, where a brief is the whole MR (or a part of a very large MR) |
| What the model sees | That file's diff + up to `RAG_TOP_K` related chunks from the index | The list of every changed file, the diffs for its part, a small RAG seed (≤3000 chars per file), the `understand` agent's brief, and read-only tools over a checkout at the MR head |
| Can follow callers across files | No | Yes (grep, LSP references, file reads) |
| `understand` agent | No | Yes, in parallel with RAG retrieval |
| `verify` pass | No | Yes |
| Gate | Confidence-based (`decide_gate`) | Verdict-based (`decide_verified_gate`) |
| Per-agent timeout | `AGENT_TIMEOUT_SECONDS` (120 s) | `AGENT_TOOL_LOOP_TIMEOUT_SECONDS` (300 s), doubled for thinking agents |
| Output format | JSON (OpenAI-compatible JSON mode + schema in the prompt; Anthropic forced tool) | A `submit_findings` tool call |

Single-shot is cheaper and needs nothing but the diff. Tools mode costs more turns but
removes most false alarms, because the agents check their claims against real code.

**Large MRs in tools mode.** Diffs are packed greedily into briefs of at most
`REVIEW_BRIEF_MAX_CHARS` (120 000 chars, about 30–35K tokens) each. Every brief still
lists every changed file so the agent knows the whole MR, but tells it to report only
on the diffs in its part. Every specialist runs once per brief, so a 3-part MR with
the full panel is 15 specialist loops. Results from multi-part runs are labelled
`part i of n` in telemetry.

---

## 7. The review graph

`app/orchestrator/graph.py`, built with LangGraph. Four nodes run in a straight line:

```
START → retrieve → fanout → aggregate → verify → END
```

A semaphore of size `REVIEW_CONCURRENCY` caps concurrent LLM calls in every node.

**`retrieve`**
- For each file unit, build a search query from the diff's **added lines** (plus the
  file path, capped at 1500 chars) and run hybrid search (section 13.3). The result is
  formatted as `// path:start-end` + chunk text.
- If the repo has no chunks, no embedding call is made at all (nothing to pay for).
- RAG off → every context is empty.
- In tools mode, the `understand` agent runs **at the same time** and its `MrBrief`
  (change summary, changed symbols with callers, data flow, expected load) is stored
  in the state.

**`fanout`**
- Single-shot: `run_agent` for every (file, specialist) pair. A finding that leaves
  `file_path` empty gets the file it was reviewing.
- Tools: `build_briefs` packs the diffs (section 6), prefixes the `MrBrief`, and
  `run_agent_with_tools` runs for every (brief, specialist) pair.
- An agent that fails (exception, timeout, unparseable output) returns an empty result
  with an `error`. It never takes the review down.

**`aggregate`**
- Drops findings with no failure scenario, merges duplicates, sorts (section 8).
- If **every** agent run errored, the gate is forced to `escalate` with "all N review
  checks failed to run; nothing was reviewed". Zero findings because nothing ran must
  never look like "Ship".
- Otherwise the confidence gate decides.

**`verify`** (tools mode with at least one finding; otherwise a pass-through)
- Runs the verifier, applies verdicts, and replaces the gate decision with the
  verdict-based one.

---

## 8. Findings, aggregation and the gates

### 8.1 The finding schema

`app/agents/schemas.py`. Every agent returns `{"findings": [Finding, ...]}`:

| Field | Type | Notes |
|---|---|---|
| `title` | str | One short line saying what is wrong. |
| `file_path` | str? | Path from the diff. |
| `line_start`, `line_end` | int? | **New-file** line numbers. |
| `severity` | `critical` \| `high` \| `medium` \| `low` \| `info` | Default `medium`. |
| `category` | str? | e.g. `sql-injection`, `missing-test`, or a lean kind. |
| `rationale` | str | What goes wrong, in plain words. |
| `failure_scenario` | str | The concrete failing case. **Empty → finding dropped.** |
| `suggestion` | str? | The smallest fix. |
| `confidence` | float 0–1 | Default 0.5. |

**Priority is derived from severity**, never set by the model, so the gate, the
summary groups and the stored records can never disagree:

| Severity | Priority (summary group) |
|---|---|
| `critical`, `high` | Must fix |
| `medium` | Should fix |
| `low`, `info` | Nice to have |

### 8.2 Aggregation

`app/agents/aggregator.py`, `aggregate()`:

1. **Drop** every finding with a blank `failure_scenario`.
2. **Merge duplicates.** Two findings are the same issue when they are in the same file,
   their line spans overlap (or both have no line), and they share the same category or
   the same first 60 characters of title (case-insensitive). The merged finding keeps
   the **highest-confidence** wording and records every agent that raised it (shown as
   "found by: correctness, security").
3. **Sort** by severity (critical first), then by confidence (highest first). This order
   is also the numbering used in the summary and the inline comments.

### 8.3 The gates

Every review ends with one of three actions:

| Action | Meaning |
|---|---|
| `auto_post` | Post inline comments and a summary to the MR now. |
| `hitl` | Hold everything; a person must approve before anything is posted. |
| `escalate` | Hold everything; flagged as needing attention. |

**Confidence gate** (`decide_gate`, single-shot mode):

1. Any `critical` finding → `escalate`.
2. Else any finding with confidence below `CONFIDENCE_THRESHOLD` (0.6) → `hitl`.
3. Else → `auto_post` (including when there are no findings).

**Verified gate** (`decide_verified_gate`, tools mode, after the verify pass):

1. Any `critical` finding the verifier marked `unclear` → `escalate`.
2. Else any `unclear` finding left → `hitl`.
3. Else → `auto_post`. **Confirmed critical findings are auto-posted**: once the code
   backs them up there is no reason to hold them.

### 8.4 The verify pass

`app/agents/review_support.py`, `run_verify`.

- Findings are numbered and split into batches of `VERIFY_BATCH_SIZE` (3). Each batch
  gets its own verifier tool loop, run in parallel under the concurrency cap. Smaller
  batches mean more runs but fewer findings left unchecked when a verifier runs out of
  turns (6 per batch left most findings unchecked on a ~100-file MR).
- The verifier sees the `MrBrief` and, per finding: location, severity, which agents
  raised it, the problem, the failing case and the suggested fix.
- It must try to **disprove** each finding, checking in this order:
  1. **Self-consistent?** Title and failing case describe different things → reject.
  2. **New?** Uses `read_base_file` / `diff_file`. Already there before this MR and not
     made worse → reject.
  3. **On purpose?** Greps the MR's tests and comments. A test the MR adds or changes
     asserts exactly this behaviour → reject as "intended", **unless** it can cause
     wrong money, tax or filing figures, in which case → `unclear` with "Intended by
     this MR (its tests assert it); owner should confirm: …".
  4. **Real?** Does the caller exist; can the value really be empty/None/zero/negative;
     is the failure already caught, retried or recovered; does it happen at the
     expected load?
- Verdicts: `confirmed`, `rejected`, `unclear`, each with one sentence of evidence.
- Applying verdicts (`apply_verdicts`):
  - `rejected` → removed. The summary says how many false alarms were dropped.
  - `unclear` + Nice to have → removed rather than holding the whole review.
  - A finding with **no verdict** (verifier failed, timed out, or skipped it) counts as
    `unclear`.
  - Everything else is kept. `unclear` findings carry a "**Please check:**" line with
    the verifier's reason.

---

## 9. The agent tool loop

`app/agents/loop.py`, `run_agent_with_tools`. Used by the specialists, `understand`
and `verify` in tools mode.

- **System prompt** = the agent's prompt + a tool guide (check before you report; use
  base-version tools to confirm a problem is new; `search_index` is the default branch
  and may be stale; be economical; call the submit tool once).
- **First message** = the brief.
- **Each turn**: the model gets all tools plus its submit tool (`submit_findings`,
  `submit_brief` or `submit_verdicts`). Tool results go back as `tool` messages.
- **Limits**, any of which forces a submit:
  - `AGENT_MAX_TURNS` (10) model turns. On the last turn only the submit tool is offered.
  - `AGENT_MAX_TOOL_CALLS` (25) tool calls. Further calls get "Tool limit reached. Call
    submit_findings now." and the next turn is forced.
  - The daily budget (today's spend + this review's spend ≥ `DAILY_BUDGET_USD`).
  - `AGENT_TOOL_LOOP_TIMEOUT_SECONDS` (300 s) wall time for the whole loop; on timeout
    the run ends with an error and no findings.
- **On a forced turn only the submit tool is offered.** Some OpenAI-compatible models
  (DeepSeek on long contexts) ignore a named `tool_choice` while other tools are still
  available. A forced turn that is ignored anyway is logged.
- **Prose instead of a tool call** → one nudge ("Call submit_findings now…"), then the
  next turn is forced.
- **Out of turns** → any unanswered tool calls get "Not run: out of turns.", then one
  rescue call that can only submit. If even that fails the run ends with
  `did not call submit_findings within N turns`.
- **Bad tool arguments** (invalid JSON) or a tool raising → the model sees
  `Tool error: …` and can retry. It is never fatal.
- **Usage** is summed across turns (input, output, cached input, reasoning tokens, cost).
- **Thinking mode** (section 14.3): those agents get `max_tokens =
  max(LLM_MAX_TOKENS, THINKING_MAX_TOKENS)` and twice the timeout, and their reasoning
  is sent back on every later turn (DeepSeek requires it).

---

## 10. Agent tools

`app/tools/registry.py`. All tools are **read-only**, take repo-relative paths, return
plain text capped at `TOOL_OUTPUT_MAX_CHARS` (8000; ends with `...[truncated]` when
cut), and turn errors into a message the model can act on rather than an exception.

| Tool | Available when | Does |
|---|---|---|
| `read_file(path, start_line?, end_line?)` | always | Up to 200 numbered lines per call; says how to read more. Refuses binaries and files over 2 MB. |
| `list_dir(path?)` | always | Up to 300 entries, folders first; skipped dirs hidden. |
| `grep(pattern, path_glob?)` | always | ripgrep: up to 20 matches per file, 100 total, 300-char lines, no symlink following, 20 s timeout. An invalid regex (e.g. `calc_tax(`) is retried as plain text. Without ripgrep: a plain-text (non-regex) walk. |
| `go_to_definition(path, line, symbol)` | LSP pool exists | Where the symbol on that line is defined. |
| `find_references(path, line, symbol)` | LSP pool exists | Every use, e.g. all callers of a changed function. Up to 50. |
| `hover(path, line, symbol)` | LSP pool exists | Type, signature, docstring. |
| `document_symbols(path)` | LSP pool exists | Outline of classes/functions/methods with lines. |
| `find_symbol(name)` | LSP pool exists | Workspace-wide definition search by name, across every enabled language. |
| `read_base_file(path, start_line?, end_line?)` | git checkout + valid MR base SHA | The file as it was **before** the MR; says so if the file is new in this MR. |
| `diff_file(path)` | git checkout + valid MR base SHA | What this MR changed in that file (base → head, 5 lines of context). |
| `search_index(query, path_prefix?)` | RAG on | Hybrid search of the **default-branch** index, prefixed with the indexed commit, minus the files this MR changes. |

LSP tools take a **symbol name and line**, not a column. The column is found by
matching the name as a whole identifier on that line (`id` does not match `user_id`;
for `obj.method` the last segment is used). If the symbol is not on the line, the model
is shown what the line actually contains. If a language server is missing or broken,
the tool answers "Language server unavailable (…). Use grep instead." Results outside
the repo (library stubs) are counted, not listed.

**Path guard** (`app/tools/paths.py`). Every path goes through one check that refuses:
empty paths, NUL bytes, absolute paths, `~`, `..`, anything inside a skipped directory
(`.git`, `node_modules`, `.venv`, `venv`, `__pycache__`, `dist`, `build`, `.next`,
`.mypy_cache`, `.pytest_cache`, `.ruff_cache`), and symlinks that resolve outside the
checkout.

---

## 11. The code checkout (workspace)

`app/workspace/mirror.py`, `app/workspace/worktree.py`. Used by tools mode and by
indexing. MR code is untrusted and belongs to clients, so this is hardened.

**Layout** under `WORKSPACE_ROOT` (`/var/lib/mragent/workspace` in Docker, a named
volume):

```
mirrors/<project_id>.git     bare mirror, kept between reviews (avoids re-cloning)
worktrees/<tmp>/repo         per-review checkout, deleted after every review
worktrees/<tmp>/archive      fallback checkout from a tar.gz archive
```

**Getting the code**

1. Under a per-project lock (so two reviews of one project never race on a mirror):
   if the mirror already has the head commit, skip the network; otherwise clone
   (`--mirror`) or fetch `refs/heads/*`, `refs/tags/*` and
   `refs/merge-requests/<iid>/head` (so MRs from forks work).
2. Reject mirrors larger than `MAX_REPO_SIZE_MB` (1024) and delete them.
3. `git worktree add --detach <tmp>/repo <head_sha>`.
4. If anything in the git path fails (network, timeout, size cap, missing commit),
   fall back to downloading the GitLab repository archive at the head SHA and
   extracting it with Python's `data` tar filter (no absolute paths, traversal, device
   files or escaping links), with the same size cap. Archive checkouts have no git
   history, so `read_base_file`/`diff_file` are not offered.
5. On exit — success, error or cancellation — `git worktree remove --force`, delete the
   directory, `git worktree prune`.

**Every git command**:

- runs without a shell, with stdin closed and a `GIT_TIMEOUT_SECONDS` (120) timeout,
  killing the child on timeout or cancellation;
- ignores system and global git config, and runs with a minimal environment;
- disables hooks, fsmonitor, submodules, LFS smudge, credential helpers, terminal and
  askpass prompts, automatic gc/maintenance, and **HTTP redirects** (so the auth header
  is never forwarded to another host);
- allows only `https` and `http` transports (`file://` only in tests, `ext::` never);
- checks symlinks out as plain files (`core.symlinks=false`), so an MR cannot point a
  "file" at `/etc/passwd`;
- validates SHAs (7–64 lowercase hex), project ids, MR iids and the project path
  (no leading dash, no `..`, no `.git` suffix) before use;
- gets the GitLab token **only** through `GIT_CONFIG_*` environment variables as an
  HTTP Basic header — never in argv, the remote URL, on-disk config or logs — and
  scrubs the token (raw, Basic-encoded, or anything shaped like a GitLab token) from
  every error message.

Base-version tools (`app/tools/history.py`) run `git show` and `git diff` inside the
worktree with `--literal-pathspecs`, `--no-textconv`, `--no-ext-diff`, and **without**
the token (they never fetch).

The Docker image runs as an unprivileged user (uid 10001) for the same reason.

---

## 12. Language servers (LSP)

`app/lsp/client.py`, `app/lsp/pool.py`.

- A minimal async JSON-RPC 2.0 client over stdio with `Content-Length` framing. It
  converts the tools' 1-based lines / character columns to LSP's 0-based UTF-16
  positions and back.
- Servers: **pyright** (`.py`, `.pyi`) and **typescript-language-server** with
  TypeScript 5 (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`). Both are **static
  analysers: they never execute project code.** TypeScript automatic type acquisition
  is off (it would run npm installs), and the server is pointed at the image's own
  `tsserver` because checkouts have no `node_modules`.
- Enabled languages: `LSP_LANGUAGES` (default `python,typescript`).
- One pool per review, one server per language, **started lazily** on first use and
  shared by every agent; requests to a server are serialized by a lock. Each server
  runs in its own process group so shutdown also reaps helpers like `tsserver`.
- `LSP_REQUEST_TIMEOUT` (15 s) per request; startup gets at least 30 s.
- Failure handling: a missing binary, failed start or a server that dies marks that
  language unavailable for the rest of the review (tools then say "use grep"). A single
  slow request only fails that request.

---

## 13. RAG: the code search index

Optional. `RAG_ENABLED=false` means no index, no embeddings, no `OPENAI_API_KEY`
needed, no `search_index` tool, and push/first-index jobs are not queued.

### 13.1 What gets indexed

`app/rag/indexer.py`. Files with these extensions, up to 500 KB each, outside the
skipped directories:

`.py .js .jsx .ts .tsx .go .java .rb .php .rs .c .h .cpp .hpp .cs .kt .swift .scala
.sql .sh .yaml .yml .md .feature`

Gherkin `.feature` files are included on purpose, so test scenarios are searchable.

### 13.2 Chunking

`app/rag/chunker.py`.

- **Semantic (preferred):** with `tree-sitter-language-pack` installed (it is in the
  Docker image), the file is parsed and whole syntactic units — functions, classes,
  methods, import blocks — are packed into chunks of at most `RAG_CHUNK_MAX_TOKENS`
  (400) tokens. Units too big recurse into their children; a too-big leaf is
  line-split. Languages: Python, JavaScript, TypeScript, Go, Java, Ruby, PHP, Rust, C,
  C++, C#, Kotlin, Scala, Swift.
- **Fallback:** token-aware line windows with `RAG_OVERLAP_LINES` (8) lines of overlap,
  for other languages or when tree-sitter is missing or fails.
- **Final pass:** blank chunks are dropped (the embedding API rejects `""`), and any
  chunk still over the limit (one huge minified line) is hard-split by characters.
- Tokens are counted with tiktoken `cl100k_base` (or `len/4` without tiktoken).
- Each chunk stores the symbol names it defines (regex-extracted).

### 13.3 Retrieval

`app/rag/retriever.py`, `hybrid_search`:

1. Embed the query (`EMBEDDING_MODEL`, `EMBEDDING_DIM` = 256).
2. **Vector search**: top `RAG_CANDIDATE_POOL` (24) chunks by cosine distance, using a
   pgvectorscale **DiskANN** index.
3. **Full-text search**: the query is turned into an OR of up to 32 distinct
   identifiers (common keywords like `def`, `self`, `return`, `const` removed), run
   with `websearch_to_tsquery` against a generated `tsvector` column (GIN index),
   ranked by `ts_rank`. Passing raw code would AND every word and can overflow
   Postgres's tsquery parser; the identifier OR is what full-text is for here — exact
   names.
4. **Reciprocal rank fusion** (k = 60) merges the two lists; the top `RAG_TOP_K` (8)
   are returned.
5. Filters: files the MR changes are excluded; `search_index` can limit to a folder.

Concurrent agents share one DB session, so the DB part is serialized by a lock while
the embedding call (network) runs outside it.

### 13.4 Keeping the index fresh

`app/rag/reindex.py`. The index tracks each project's **default branch**.

- **First index.** The first review of a never-indexed repo queues one `index_full`
  job (only if one is not already queued or running). That first review runs without
  RAG context and says so in its summary. You can also build it by hand
  (`index_gitlab_cli`, section 24).
- **Full index** checks the commit out through the same mirror/archive workspace,
  deletes all of the repo's chunks, re-chunks and re-embeds everything (in batches of
  `RAG_EMBED_BATCH`, 96), and records `last_indexed_sha`.
- **Push to the default branch** → `reindex_push` job. The webhook computes the **net**
  changed and removed files across all commits in the push (removed then re-added
  counts as changed). Pushes to other branches and branch deletions are ignored.
  - Repo not indexed yet → skipped (the first review will queue a full index).
  - Falls back to a **full rebuild** when incremental sync can't be trusted: GitLab cut
    the push's commit list short (`total_commits_count` > commits sent, 20 by
    default), there is no recorded indexed commit, or the push does not start at the
    commit we last indexed (a missed push).
  - Otherwise deletes and re-inserts chunks for just the changed files and deletes
    chunks for removed files.

---

## 14. LLM providers and model routing

`app/llm/`.

### 14.1 Providers

| `LLM_PROVIDER` | Class | Structured output | Tool calling |
|---|---|---|---|
| `openai_compat` (default) | `OpenAICompatProvider` | JSON mode (`response_format: json_object`) + the JSON Schema in the system prompt, the most portable option across servers | Chat Completions tools; disable with `OPENAI_COMPAT_SUPPORTS_TOOLS=false` for servers without it (tools mode then falls back to single-shot) |
| `anthropic` | `AnthropicProvider` | A forced tool call whose input schema is the result schema | Native tool use (extended thinking is not wired in) |

`openai_compat` details:

- `OPENAI_COMPAT_BASE_URL` blank → OpenAI. Set it for DeepSeek, vLLM, Ollama, etc.
- API key: `OPENAI_COMPAT_API_KEY`. `OPENAI_API_KEY` is used as a fallback **only when
  talking to OpenAI itself**; it is never sent to a third-party base URL.
- Reasoning models (`o1`/`o3`/`o4`, `gpt-5*` except `*chat*`) get no `temperature`.
  OpenAI model ids use `max_completion_tokens`; other servers get `max_tokens`. Keep
  `LLM_MAX_TOKENS` generous: hidden reasoning tokens count against it.
- Prompt-cache hits are read from `prompt_cache_hit_tokens` (DeepSeek) or
  `prompt_tokens_details.cached_tokens` (OpenAI) and billed at the cached rate.

### 14.2 Model routing

`app/llm/factory.py`, `model_for_agent`: `lean` → `FAST_MODEL`; every other agent
(`correctness`, `security`, `scale`, `tests`, `understand`, `verify`) → `REVIEW_MODEL`.

### 14.3 Thinking mode (DeepSeek)

DeepSeek turns reasoning **on** by default. With `OPENAI_COMPAT_THINKING=true`, every
call states explicitly whether thinking is on (`extra_body.thinking`), so only the
agents in `THINKING_AGENTS` (default `verify`) spend tokens reasoning, at
`REASONING_EFFORT` (`low` | `high` | `max`). Leave it `false` for servers that don't
know the parameter (OpenAI, vLLM, Ollama). The reasoning text is kept and sent back on
later turns of the same tool loop, as DeepSeek requires. In thinking mode a named
`tool_choice` is not supported, which is why forced turns offer only the submit tool.

### 14.4 Retries and timeouts

`app/reliability.py`. LLM and embedding calls retry on transient errors — connection
errors, timeouts, rate limits and 5xx from the OpenAI and Anthropic SDKs — up to
`LLM_RETRY_ATTEMPTS` (3) times with exponential backoff (0.3 s base, 8 s max). Other
errors (e.g. HTTP 400) fail immediately. Per-agent timeouts are in section 6.

### 14.5 Pricing

`app/llm/pricing.py` holds USD-per-million-token rates (input, output, cached input,
embeddings) for Claude, GPT-4o/4.1/5.x, o3/o4-mini and DeepSeek models. These numbers
drive the cost ledger and the daily budget. **They are approximate: edit them to your
contracted rates.** A model not listed costs **$0**, which silently disables the
budget for it, so add every model you configure. DeepSeek is priced at peak rates (the
safe side).

---

## 15. What gets posted to GitLab

`app/orchestrator/render.py`, `app/gitlab/publish.py`, `app/gitlab/diff.py`.

Posting happens only when the gate is `auto_post` **and** there is at least one
finding. A review with no findings is recorded as `completed` and nothing is posted on
the MR. Held reviews (`hitl`, `escalate`) post nothing until a human approves them.

### 15.1 Inline comments

One GitLab discussion per finding that has a file and line, pinned to that line of the
diff:

```markdown
🔴 **#1 · Must fix — Tax amount is calculated with float**

**Problem:** `calc_tax` multiplies a float rate by the invoice total, so rounding drifts.

**Example:** When the taxable value is ₹1,00,000.10 at 18%, the stored tax is off by a paisa.

**Fix:** Use `Decimal` and `quantize(Decimal("0.01"), ROUND_HALF_UP)`.

**Please check:** (only when the verifier marked it unclear — its reason)

_found by: correctness, tests · very likely a real issue_
```

- Emoji by severity: 🔴 critical, 🟠 high, 🟡 medium, 🔵 low, ⚪ info.
- Certainty from confidence: ≥ 0.85 "very likely a real issue", ≥ 0.6 "likely a real
  issue", lower "might be an issue, please double-check".
- The number matches the summary, so a reply like "fix 1 and 3" is unambiguous.
- **Positioning:** GitLab needs `base_sha`/`start_sha`/`head_sha`, paths, and the right
  `old_line`/`new_line`. Added lines get `new_line` only; context lines get both. A line
  that is not in the diff, a file not in the diff, or a position GitLab rejects falls
  back into the summary under "Other issues (couldn't attach these to a line)", so
  nothing is silently lost.

### 15.2 The summary note

```markdown
## 🤖 AI review of this merge request

**What this change does:** <from the understand agent, tools mode only>

Checked: correctness, security, scale, tests and lean code.

### Must fix
1. 🔴 Tax amount is calculated with float — `billing/tax.py:L42`
### Should fix
2. 🟡 ... — `path:L10-14`
### Nice to have
3. 🔵 ... — `path`

**Verdict: fix 1 first.**            (or "Verdict: Ship." when nothing is Must fix)
Lean: about -12 lines possible.      (lines lean findings say could be removed)

_Every finding was re-checked against the code before posting. 2 false alarm(s) were dropped._

Not checked: only part of the diff was read for `big_file.py`; these checks failed to run: scale on `x.py`.

---
**Other issues (couldn't attach these to a line):**
- `path:120` — <full comment>
```

### 15.3 Who the comments are posted as

Comments are posted **as the user who typed `/review`**, using GitLab's `sudo`
parameter. That needs an admin token with the `sudo` scope. If GitLab refuses sudo
(401/403/404), the publisher stops trying for the rest of the run, posts as the token's
own user, and adds "_Requested by @username_" to the summary. `whoami_cli` reports
whether your token can use sudo.

---

## 16. Human-in-the-loop (HITL)

`app/orchestrator/hitl_service.py`, `app/api/hitl.py`.

Reviews gated `hitl` or `escalate` get a `hitl_reviews` row (`pending`) and their
findings are stored with status `held`. They appear in `GET /hitl/pending` and on the
dashboard's HITL Queue.

- **Approve** (`POST /hitl/{review_id}/approve`, body `{"decided_by": "..."}`):
  1. Atomically moves the review from `pending_review` to `publishing` and commits at
     once. A second click, another tab or a retry loses that race and gets HTTP 409,
     so findings are never posted twice.
  2. Re-fetches the MR from GitLab (the diff may have moved), rebuilds positions, and
     posts every held finding inline plus a summary "## 🤖 AI Review — checked and
     approved by <decided_by>", as the original `/review` user (same sudo fallback).
  3. Marks findings `posted`, the review `completed`, and the HITL row `approved` with
     who and when.
  4. If posting fails, the claim is released back to `pending_review` so it can be
     retried.
- **Reject** (`POST /hitl/{review_id}/reject`, body `{"decided_by", "reason"}`):
  same atomic claim to `rejected`; findings become `dismissed`; nothing is posted.
- **Dispute a finding** (`POST /findings/{finding_id}/dispute`, body
  `{"comment", "created_by"}`): stores a `hitl_feedback` row of type `dispute`. It
  changes nothing else today; it is a record for tuning prompts and thresholds.

`decided_by` and `created_by` are free text from the request body, not an
authenticated identity.

---

## 17. Cost tracking and the daily budget

`app/telemetry/cost.py`.

- Every LLM call returns input, output, cached-input and reasoning token counts and an
  estimated USD cost (section 14.5).
- **Today's spend** = sum of `agent_events.cost_usd` since midnight in the database
  server's time zone, excluding `review` events (those carry the review total, which
  is already counted per call).
- **Before a review**: if today's spend ≥ `DAILY_BUDGET_USD` (25), the review is
  `blocked` and nothing runs.
- **During a review**: the `ReviewBudget` adds every call's and every query embedding's
  cost in memory. When today's spend + this review's spend reaches the limit, every
  tool loop is forced to submit on its next turn. Single-shot calls already in flight
  finish. So a review can overshoot the budget by the calls in flight; it will not
  keep exploring.
- `GET /cost/today` and `python -m app.telemetry.cost_cli` show spend vs budget.
- Indexing cost (full and incremental) is logged and printed but **not** written to
  `agent_events`, so it does not count against the daily budget.

---

## 18. Telemetry

`app/telemetry/events.py`. Everything goes into the `agent_events` hypertable (1-day
chunks), keyed by `trace_id` and `review_id`:

| `event_type` | One per | Fields |
|---|---|---|
| `llm_call` | agent run (specialist, understand, verify; per file in single-shot, per brief in tools mode) | provider, model, tokens in/out, cost, latency, outcome `ok`/`error`; metadata: findings count, error, target file or part, turns, tool calls, cached input tokens, reasoning tokens |
| `tool_call` | tool call | tool name, latency, outcome, output size, whether truncated |
| `embedding` | review with query-embedding spend | cost |
| `review` | review | gate action as outcome, total cost; metadata: total/critical/low-confidence counts, reason |

**Tool-call events never contain arguments or output**, because both contain client
code. Only the name, timing and size are kept.

`GET /reviews/{id}/events` returns the trace; the dashboard shows it per review.

---

## 19. Database schema

Created by hand-written Alembic migrations in `backend/migrations/versions/` (the
vector column, DiskANN index, generated `tsvector` column and hypertable are not
expressible with autogenerate):

- `0001_initial_schema` — extensions (`timescaledb`, `vector`, `vectorscale`) and all
  tables below.
- `0002_finding_scenario_suggestion` — adds `failure_scenario`, `suggestion` to
  `finding_records`.
- `0003_finding_verdict` — adds `verdict`, `verdict_reason` to `finding_records`.

| Table | Key columns |
|---|---|
| `repositories` | `gitlab_project_id` (unique), `path_with_namespace`, `default_branch`, `last_indexed_sha` |
| `webhook_deliveries` | `delivery_key` (unique: `project:mr:note` or `push:project:sha`), `event_type` |
| `mr_review_records` | `project_id`, `mr_iid`, `head_sha`, `triggered_by`, `command_scope`, `status`, `summary`, `trace_id`, `total_cost_usd`, timestamps |
| `finding_records` | `review_id`, `agent_type` (comma-joined agents), `severity`, `category`, `title`, `file_path`, `line_start/end`, `confidence`, `rationale`, `failure_scenario`, `suggestion`, `verdict`, `verdict_reason`, `dedup_key`, `status` (`posted`/`held`/`dismissed`) |
| `hitl_reviews` | `review_id`, `status` (`pending`/`approved`/`rejected`), `reason`, `decided_by`, `decided_at` |
| `hitl_feedback` | `finding_id`, `review_id`, `feedback_type` (`dispute`), `comment`, `created_by` |
| `code_chunks` | `repository_id`, `file_path`, `language`, `symbols` (JSONB), `start_line/end_line`, `content`, `content_tsv` (generated), `embedding VECTOR(256)` (DiskANN cosine index), `token_count`, `commit_sha` |
| `jobs` | `job_type`, `payload` (JSONB), `status`, `attempts`, `max_attempts`, `run_after`, `claimed_at/by`, `last_error` |
| `agent_events` | hypertable on `ts`: `trace_id`, `span_id`, `review_id`, `event_type`, `agent_type`, `provider`, `model`, `tokens_in/out`, `cost_usd`, `latency_ms`, `outcome`, `metadata` (JSONB) |

> The embedding column is fixed at **256** dimensions by migration 0001. Changing
> `EMBEDDING_DIM` needs a new migration and a full re-index.

---

## 20. HTTP API

`app/main.py`, `app/api/`. Interactive docs at `/docs` (FastAPI).

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/` | Basic* | Redirects to `/dashboard/`. |
| `GET` | `/health` | none | `{"status": "ok"}`. |
| `POST` | `/webhooks/gitlab` | `X-Gitlab-Token` | GitLab Note and Push hooks (section 3.2). |
| `GET` | `/reviews?limit=50` | Basic* | Latest reviews: id, project, MR, scope, status, who, cost, created. |
| `GET` | `/reviews/{id}` | Basic* | One review with `summary` and all findings (including verdicts). |
| `GET` | `/reviews/{id}/events` | Basic* | The review's telemetry trace, oldest first. |
| `GET` | `/hitl/pending` | Basic* | Reviews awaiting a decision, with findings. |
| `POST` | `/hitl/{id}/approve` | Basic* | Post held findings to the MR. 404 unknown, 409 already decided. |
| `POST` | `/hitl/{id}/reject` | Basic* | Reject without posting. 404 / 409 as above. |
| `POST` | `/findings/{id}/dispute` | Basic* | Record a dispute on one finding. |
| `GET` | `/cost/today` | Basic* | `{"spend_usd", "budget_usd"}`. |
| `GET` | `/dashboard/` | Basic* | The static dashboard. |

\* HTTP Basic auth applies only when `DASHBOARD_PASSWORD` is set (user
`DASHBOARD_USER`, default `admin`). Both fields are compared in constant time.
`/health` and everything under `/webhooks/` are always exempt.

---

## 21. Dashboard

`app/static/` (`index.html`, `styles.css`, `app.js`). Plain HTML/CSS/JS, no Node and
no build step, served by the API on the same origin (no CORS).

- **Overview** — KPIs and recent reviews.
- **Reviews** — the list; click one for a drawer with its findings and the per-agent
  trace (model, tokens, cost, latency, outcome).
- **HITL Queue** — held reviews with **Approve & post**, **Reject** (asks for an
  optional reason) and **⚑ Dispute** per finding.
- **Cost** — today's spend against `DAILY_BUDGET_USD`.
- Light/dark theme toggle and a refresh button.

Open `http://<host>:<API_PORT>/` (redirects to `/dashboard/`).

---

## 22. Configuration reference

All settings come from environment variables or `.env` at the repo root
(`app/config.py`, pydantic-settings, case-insensitive). Copy `.env.example` to `.env`.
Never commit `.env`; read secrets from your secrets store.

"Default" is the value in code; `.env.example` overrides some of them.

### Database

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://mragent:mragent@localhost:5432/mragent` | Async URL. Compose sets it to the `db` container for you. |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `mragent` | Used by Compose to create the DB. |
| `POSTGRES_PORT` | `5432` | Host port Compose binds the DB to (127.0.0.1 only). Change it if 5432 is taken locally. |

### GitLab and triggering

| Variable | Default | Notes |
|---|---|---|
| `GITLAB_URL` | `https://gitlab.example.com` | Your self-hosted GitLab. |
| `GITLAB_TOKEN` | empty | Bot PAT / project access token, scope `api`, **Developer** role or higher. Admin + `sudo` scope to post as the `/review` user. |
| `GITLAB_SSL_VERIFY` | `true` | `false` or a CA-bundle path for internal certs. |
| `GITLAB_TIMEOUT` | `30` | Seconds per GitLab API call. |
| `WEBHOOK_SECRET` | empty | Must match the webhook's secret token. Empty = all webhooks refused. |
| `REVIEW_COMMAND` | `/review` | Trigger word. |
| `REVIEWER_ALLOWLIST` | empty | Comma-separated GitLab usernames; `*` = anyone. Empty = nobody. |

### LLM

| Variable | Default | Notes |
|---|---|---|
| `LLM_PROVIDER` | `openai_compat` | or `anthropic`. |
| `OPENAI_API_KEY` | empty | Embeddings; also the review LLM key when talking to OpenAI itself. |
| `OPENAI_COMPAT_BASE_URL` | empty (OpenAI) | DeepSeek, vLLM, Ollama… |
| `OPENAI_COMPAT_API_KEY` | empty | Key for that base URL. |
| `ANTHROPIC_API_KEY` | empty | When `LLM_PROVIDER=anthropic`. |
| `REVIEW_MODEL` | `gpt-5.5` | Deep model (all agents but `lean`). |
| `FAST_MODEL` | `gpt-5-mini` | Cheap model (`lean`). |
| `LLM_MAX_TOKENS` | `16000` | Output cap per call; reasoning tokens count against it. |
| `LLM_TEMPERATURE` | `0.0` | Ignored for reasoning models. |
| `OPENAI_COMPAT_SUPPORTS_TOOLS` | `true` | `false` for servers without function calling. |
| `OPENAI_COMPAT_THINKING` | `false` | DeepSeek: send the thinking switch on every call. |
| `THINKING_AGENTS` | `verify` | Agents that reason first (comma-separated). |
| `REASONING_EFFORT` | `high` | `low` \| `high` \| `max`. |
| `THINKING_MAX_TOKENS` | `32000` | `max_tokens` for thinking runs. |
| `LLM_RETRY_ATTEMPTS` | `3` | Transient-error retries. |

### Review behaviour

| Variable | Default | Notes |
|---|---|---|
| `REVIEW_CONCURRENCY` | `8` (`.env.example`: 4) | Max concurrent agent calls within one review. |
| `REVIEW_MAX_FILE_DIFF_CHARS` | `40000` | Per-file diff cap. |
| `CONFIDENCE_THRESHOLD` | `0.6` | Single-shot gate: below → `hitl`. |
| `AGENT_TIMEOUT_SECONDS` | `120` | Single-shot call timeout. |
| `TOOLS_ENABLED` | `false` | Tools mode (checkout + tool loops + understand + verify). |
| `AGENT_MAX_TURNS` | `10` | Model turns per tool loop. |
| `AGENT_MAX_TOOL_CALLS` | `25` | Tool calls per tool loop. |
| `AGENT_TOOL_LOOP_TIMEOUT_SECONDS` | `300` | Wall time per tool loop (×2 for thinking agents). |
| `VERIFY_BATCH_SIZE` | `3` | Findings per verifier run. |
| `REVIEW_BRIEF_MAX_CHARS` | `120000` | Diff chars per tools-mode brief. |
| `TOOL_OUTPUT_MAX_CHARS` | `8000` | Cap on one tool result (re-sent every later turn). |
| `DAILY_BUDGET_USD` | `25.0` | Daily spend cap. |

### Workspace and LSP

| Variable | Default | Notes |
|---|---|---|
| `WORKSPACE_ROOT` | `/tmp/mragent-workspace` | Compose/Docker: `/var/lib/mragent/workspace` on a named volume. |
| `GIT_TIMEOUT_SECONDS` | `120` | Per git command. |
| `MAX_REPO_SIZE_MB` | `1024` | Mirror/archive size cap. |
| `LSP_LANGUAGES` | `python,typescript` | Which language servers may start. |
| `LSP_REQUEST_TIMEOUT` | `15` | Seconds per LSP request. |

### RAG

| Variable | Default | Notes |
|---|---|---|
| `RAG_ENABLED` | `true` | `false` = no index, no embeddings. |
| `EMBEDDING_MODEL` | `text-embedding-3-large` | OpenAI embeddings. |
| `EMBEDDING_DIM` | `256` | Must match the migration's `VECTOR(256)`. |
| `RAG_CHUNK_MAX_TOKENS` | `400` | Chunk size. |
| `RAG_OVERLAP_LINES` | `8` | Line-window overlap (fallback chunker). |
| `RAG_EMBED_BATCH` | `96` | Chunks per embedding request. |
| `RAG_TOP_K` | `8` | Chunks returned per search. |
| `RAG_CANDIDATE_POOL` | `24` | Candidates per signal before fusion. |

### App

| Variable | Default | Notes |
|---|---|---|
| `LOG_LEVEL` | `INFO` | |
| `API_PORT` | `8642` | Host port Compose maps to the API's 8000. |
| `DASHBOARD_USER` | `admin` | |
| `DASHBOARD_PASSWORD` | empty | Set it to require Basic auth on the dashboard and read/HITL API. |

### Common profiles

**OpenAI, single-shot, with RAG** (the defaults): set `OPENAI_API_KEY`, `REVIEW_MODEL`,
`FAST_MODEL`.

**DeepSeek, tools mode, no RAG** (branch `feat/deepseek-lsp-only`):

```bash
LLM_PROVIDER=openai_compat
OPENAI_COMPAT_BASE_URL=https://api.deepseek.com
OPENAI_COMPAT_API_KEY=<from your secrets store>
REVIEW_MODEL=deepseek-flash
FAST_MODEL=deepseek-flash
LLM_MAX_TOKENS=8000
TOOLS_ENABLED=true
RAG_ENABLED=false          # no index, no embeddings, no OPENAI_API_KEY
OPENAI_COMPAT_THINKING=true
THINKING_AGENTS=verify
```

DeepSeek's hosted API is outside India. Get security sign-off before sending client
code there (section 28).

**Local model (vLLM / Ollama)**: `OPENAI_COMPAT_BASE_URL=http://localhost:11434/v1`,
`OPENAI_COMPAT_API_KEY=not-needed`; set `OPENAI_COMPAT_SUPPORTS_TOOLS=false` if the
server has no function calling. Add the model to `pricing.py` (at $0 if free) so cost
reporting is explicit.

---

## 23. Running it locally

Prerequisites: Docker + Docker Compose, Python 3.12+. For tools mode outside Docker
you also need `git`, `ripgrep`, `pyright` and `typescript-language-server` +
TypeScript 5 on `PATH` (the Docker image installs them).

### 23.1 Everything in Docker

```bash
cp .env.example .env
```

Edit `.env` (at minimum `POSTGRES_PASSWORD`, `GITLAB_URL`, `GITLAB_TOKEN`,
`WEBHOOK_SECRET`, `REVIEWER_ALLOWLIST`, and your LLM key), then:

```bash
docker compose up -d --build
```

```bash
docker compose ps
```

```bash
curl -s localhost:8642/health
```

Compose starts `db`, runs `migrate` once, then starts `api` and `worker`. Memory limits:
db 2.5 GB, api 1 GB, worker 3 GB (headroom for pyright and tsserver).

### 23.2 API and worker on your machine, DB in Docker

```bash
cp .env.example .env
```

```bash
docker compose up -d db
```

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install -e ".[dev,semantic]"
```

```bash
cd backend && alembic upgrade head
```

Terminal 1 (from `backend/`):

```bash
uvicorn app.main:app --reload --port 8642
```

Terminal 2 (from `backend/`):

```bash
python -m app.worker.worker
```

If port 5432 is already in use, set `POSTGRES_PORT` (e.g. `5433`) and match it in
`DATABASE_URL`.

### 23.3 Simulate a `/review` without GitLab

`samples/note_webhook.json` is a synthetic Note hook (`/review security` on MR !7 of
project 42 by user `alice`). With `WEBHOOK_SECRET` set and `alice` (or `*`) in
`REVIEWER_ALLOWLIST`:

```bash
curl -s -X POST http://localhost:8642/webhooks/gitlab -H "X-Gitlab-Token: $WEBHOOK_SECRET" -H "X-Gitlab-Event: Note Hook" -H "Content-Type: application/json" --data @samples/note_webhook.json
```

Expect `{"status":"queued",...,"scope":"security"}`; sending it again returns
`{"status":"duplicate"}`. The worker will then fail to fetch project 42 unless it exists
on your GitLab, and retry 3 times; that is expected for this synthetic payload.

### 23.4 Connect a real GitLab project

Step by step in [GITLAB_SETUP.md](GITLAB_SETUP.md). In short:

1. Create a bot token (scope `api`, Developer role).
2. `python -m app.gitlab.whoami_cli --project <PROJECT_ID>` to check access.
3. Dry-run a real MR with `review_mr_cli` (nothing posted).
4. Add a webhook on the project: URL `http://<host>:<API_PORT>/webhooks/gitlab`,
   secret = `WEBHOOK_SECRET`, triggers **Comments** (Note events, not "Merge request
   events") and **Push events** (keeps the index fresh; only the default branch is used).
5. Comment `/review` on an MR as an allowlisted user.

One deployment serves any number of projects: the project id comes from the webhook,
and each project gets its own index and mirror.

---

## 24. Command-line tools

Run from `backend/` with the venv active (or `docker compose exec worker python -m …`).

| Command | What it does | Side effects |
|---|---|---|
| `python -m app.gitlab.whoami_cli [--project ID]` | Checks the GitLab URL/token, optional project access, and whether the token can post via `sudo`. | None |
| `python -m app.orchestrator.review_mr_cli --project ID --mr IID [--scope S]` | Fetches a real MR and runs the review. Prints findings, gate, the comments and summary it would post. | Dry run: DB rolled back, nothing posted |
| `… review_mr_cli … --tools` | Dry run with the checkout + LSP tools (overrides `TOOLS_ENABLED`). | Dry run |
| `… review_mr_cli … --no-rag` | Dry run without the index. | Dry run |
| `… review_mr_cli … --save` | Full live path, persisted (dashboard, telemetry), **nothing posted**. Uses `.env` for tools/RAG. | DB write |
| `… review_mr_cli … --post` | Full live path: posts to the MR if the gate is `auto_post`, persists everything. Same code the webhook runs; `triggered_by` is `cli`. | Posts to GitLab, DB write |
| `python -m app.orchestrator.review_git_cli /path/to/repo [--base REF] [--head REF] [--scope S] [--index]` | Reviews a diff from any local git repo (default: uncommitted changes vs HEAD). `--index` indexes that repo first for RAG (embedding cost). | Dry run |
| `python -m app.orchestrator.review_cli ../samples/mr_changes.json [--scope S] [--record]` | Reviews a saved change set. The sample adds a hardcoded password and an f-string SQL query. `--record` persists the review and telemetry. | Dry run unless `--record` |
| `python -m app.rag.index_gitlab_cli --project ID [--sha SHA]` | Full index of a GitLab project's default branch (or a commit). | Rebuilds that repo's index |
| `python -m app.rag.index_cli PATH [--project-id N] [--name NS/NAME]` | Indexes a local directory (dev). Default id 999999, name `local/sample`. | Rebuilds that repo's index |
| `python -m app.rag.search_cli "query" [--project-id N] [--k 8]` | Hybrid search, prints file:lines and snippets. | None |
| `python -m app.telemetry.cost_cli` | Today's spend vs budget. | None |
| `python -m app.evals.runner` | Runs the eval cases (section 25). | Real LLM calls, DB rolled back |

---

## 25. Evals

`app/evals/runner.py`, cases in `app/evals/cases/*.json` (synthetic code only).

| Case | Scope | Expected |
|---|---|---|
| `sql_injection_and_secret` | all | a `sql` finding and a `password` finding in `app/db.py` |
| `float_tax_rounding` | correctness | a `float` finding in `billing/tax.py` |
| `check_then_write_race` | scale | a `race` finding in `invoices/numbering.py` |
| `clean_documented_function` | security | nothing |
| `clean_shortcut_marker` | all | nothing (a documented `shortcut:` must not be flagged) |

For each case the runner prints recall (expected labels matched by file + keyword in
title/category/rationale/scenario) and "extra" findings. On a clean case every extra
is a false positive. Matching is approximate: use it to tune prompts and
`CONFIDENCE_THRESHOLD`, not as a strict gate. The runner uses single-shot mode and
follows `RAG_ENABLED`. Add a case by dropping a JSON file with `name`, `scope`,
`changes` (GitLab `mr.changes()` shape) and `expected`.

---

## 26. Tests

```bash
pip install -e ".[dev]"
```

```bash
pytest
```

241 tests, no network and no API keys: LLM providers, GitLab and git remotes are
faked (git tests use local bare repos over `file://`). A few tests skip when `git`,
`rg`, a language server or tree-sitter is not installed.

| Area | Files |
|---|---|
| Webhooks, push parsing, auth | `test_webhook_parser.py`, `test_push_parser.py`, `test_auth.py`, `test_config.py` |
| Diff positions, publishing, rendering | `test_diff.py`, `test_publish.py`, `test_review_format.py` |
| Agents, aggregation, gates, verify | `test_agents.py`, `test_verify_gate.py`, `test_orchestration.py` |
| Tool loop, tools, LSP, history | `test_agent_loop.py`, `test_tools.py`, `test_lsp.py`, `test_history.py` |
| Workspace and git hardening | `test_workspace.py` |
| LLM providers, thinking, retries | `test_llm.py`, `test_thinking.py`, `test_reliability.py` |
| RAG chunking, retrieval, sync | `test_rag.py`, `test_chunker_pack.py`, `test_chunker_semantic.py`, `test_rag_sync.py` |
| HITL claim race, telemetry | `test_hitl_claim.py`, `test_telemetry.py` |

---

## 27. Deployment

Step by step in [DEPLOY.md](DEPLOY.md): an EC2 box in a private VPC running the Compose
stack, push-to-deploy from `main` through a self-hosted GitHub Actions runner
(`.github/workflows/deploy.yml`). The workflow rsyncs the code to
`/opt/mr-review-agent` (keeping `.env` and `data/`), refuses to deploy if `.env` is
missing, and runs `docker compose up -d --build`. Secrets live only in `.env` on the
box (`chmod 600`), never in GitHub.

Before production: pin exact versions of pyright, TypeScript and
typescript-language-server in the `Dockerfile` (only major versions are pinned today),
and put the workspace volume on a disk sized for every project's mirror.

---

## 28. Security and data handling

What leaves the box:

- **To the LLM provider:** diffs, file contents the agents read, RAG chunks, finding
  text. This is client code. Choose the provider accordingly. The `.env.example` notes
  that DeepSeek's hosted API is outside India and needs security sign-off first; a
  self-hosted OpenAI-compatible server keeps code in your network.
- **To OpenAI embeddings** (RAG on): every indexed chunk and every search query.
  `RAG_ENABLED=false` sends nothing there.
- **To GitLab:** comments and notes on the MR.

What stays out of logs and telemetry:

- Tool-call events store only tool name, timing and output size, never arguments or
  output.
- The GitLab token never appears in argv, URLs, git config on disk, logs or errors.

Inbound:

- Webhooks require the shared secret (constant-time compare); no secret = all refused.
- Only allowlisted users can trigger reviews.
- Dashboard and API are open unless `DASHBOARD_PASSWORD` is set. Set it, and keep the
  API port reachable only from GitLab and your network. Postgres is bound to
  127.0.0.1.

Running untrusted MR code:

- Nothing in the review **executes** project code: language servers are static,
  TypeScript type acquisition is off, git hooks/filters/submodules/LFS are disabled.
- Checkouts are read-only for agents, path-guarded, symlink-neutralised, size-capped,
  per-review and deleted afterwards. The container runs as a non-root user.

Never put real client data (GSTINs, PANs, invoices) in eval cases, samples or tests;
use synthetic values.

---

## 29. Known limitations

- **Escalated reviews can't be approved or rejected through the API yet.** They appear
  in `/hitl/pending` and on the dashboard, but `approve`/`reject` only claim reviews in
  status `pending_review`, so an `escalated` review returns HTTP 409.
- **Clean reviews post nothing.** With zero findings the review is recorded as
  `completed`, but no "Looks good" note is posted on the MR.
- **Held reviews post nothing until approved** — the MR gets no note saying a review is
  waiting.
- The dashboard's approve toast reads `res.posted`, but the API returns
  `inline_posted`, so the count is blank.
- HITL `decided_by` is whatever the caller sends, not the logged-in user.
- Approved findings are posted without their summary numbers and in database order.
- If a review raises, its DB writes roll back and the job is retried from scratch. An
  error **after** comments were posted (e.g. while saving) therefore posts them again
  on the retry.
- If the worker **process dies** mid-job, the job stays `running` forever: nothing
  re-queues stale jobs. Reset it by hand (`UPDATE jobs SET status='queued' WHERE
  id=<id>`, staging first).
- Indexing cost is not counted in the daily budget.
- Models missing from `pricing.py` cost $0 and are not budget-limited.
- The embedding dimension is fixed at 256 by the migration.
- One job at a time per worker process.

---

## 30. Repository layout

```
.
├── Dockerfile                  api/worker/migrate image (Python 3.12, git, ripgrep, pyright, TS LSP)
├── docker-compose.yml          db + migrate + api + worker
├── pyproject.toml              package + deps (extras: dev, semantic)
├── .env.example                every setting with comments
├── DEPLOY.md                   EC2 + self-hosted runner deployment
├── GITLAB_SETUP.md             token, dry run, webhook
├── docs/ARCHITECTURE.md        mermaid diagram (+ architecture.svg)
├── samples/                    synthetic webhook + change set
├── .github/workflows/deploy.yml
└── backend/
    ├── alembic.ini
    ├── migrations/versions/    0001 schema, 0002 scenario/suggestion, 0003 verdicts
    ├── db/init/                extension bootstrap SQL
    ├── tests/                  pytest suite (no network)
    └── app/
        ├── main.py             FastAPI app, /health, /cost/today, dashboard mount
        ├── config.py           all settings
        ├── auth.py             optional HTTP Basic middleware
        ├── reliability.py      retry/backoff
        ├── api/                webhooks.py, reviews.py, hitl.py
        ├── webhooks/parser.py  Note + Push parsing, token check
        ├── queue/jobs.py       Postgres job queue (SKIP LOCKED)
        ├── worker/worker.py    job loop + handlers
        ├── orchestrator/       service (live review), graph (LangGraph), context (briefs, RAG),
        │                       render (comments/summary), persistence, hitl_service, CLIs
        ├── agents/             prompts, specialists, schemas, base (single-shot), loop (tools),
        │                       review_support (understand + verify), aggregator (dedupe + gates)
        ├── tools/              registry (agent tools), paths (guard), history (base version)
        ├── workspace/          mirror (hardened git), worktree (checkout + archive fallback)
        ├── lsp/                client (JSON-RPC), pool (per-review servers)
        ├── rag/                chunker, indexer, retriever, reindex, CLIs
        ├── llm/                provider interface, OpenAI-compatible, Anthropic, embeddings,
        │                       factory (routing), pricing
        ├── gitlab/             client, diff (positions), publish, whoami_cli
        ├── telemetry/          events, cost (ledger + budget), cost_cli
        ├── db/                 models, session, base
        ├── evals/              runner + cases
        └── static/             dashboard (no build step)
```
