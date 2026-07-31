# Hackathon Framework — reusable multi-agent AI base

A domain-agnostic base for AI Friday-style hackathons: an 8-agent LangGraph
pipeline, RAG with sufficiency scoring, full observability/traceability,
and a dark-theme chatbot UI — all driven by ONE config file so the same
code can be repointed at a brand new problem statement in minutes.

This generalizes the pattern that won with AEGIS AI (identity governance)
and was used for SCOUT AI (supply chain): deterministic rules as a safety
floor, LLM as the reasoning layer, and everything explainable end-to-end.

---

## 0. Spec-Driven Development — do this FIRST, every match

Two ways to do this, pick based on whether you trust the corporate network
that day:

**Preferred: GitHub Spec Kit** (`/constitution` → `/specify` → `/clarify`
→ `/plan` → `/tasks` → `/implement` as Copilot/Claude Code slash commands).
Install with `uvx --from git+https://github.com/github/spec-kit.git
specify init --here --ai copilot` (verify flags with `specify --help` —
this tool moves fast). Two ready-to-paste drafts are in `docs/`:
`spec-kit-constitution-draft.md` (paste into `/constitution` — your
standing rules and engineering principles, already written) and
`spec-kit-specify-draft.md` (paste into `/specify` — the feature-spec
shape, with placeholders for your actual Friday problem).

**Fallback: `docs/SDD_TEMPLATE.md`** — no install, no network dependency,
same discipline (problem analysis → user stories → agent design → data
model → acceptance criteria), fill it by hand in 15–20 minutes. Use this
if spec-kit's install fails on the lab network (that install pulls from
GitHub over the same SSL-inspected connection that's broken things
before) or if you just want zero setup risk on match day.

Either way, the rule this enforces is the same: **code implements the
spec, the spec doesn't get reverse-engineered from whatever the code ended
up doing.** If reality forces a change mid-build, edit the spec first,
then the code, so a teammate (or a judge asking "why does it work this
way?") can read one document and trust it matches what's actually running.
Both paths land on the same target: `app/config/domain.yaml` — spec-kit's
`/plan` output and the manual template's sections both map onto its
`personas` / `agent_pipeline` / `deterministic_rules` / `thresholds` almost
line-for-line.

---

## 0a. Constraint: everything internal/local except the LLM gateway and data

Confirmed constraint for this event: every service this stack talks to
must be internal/local — the only two things allowed to reach outside
your machine/network are (a) the LLM gateway (`GATEWAY_BASE_URL`,
already TCS-internal at `https://genailab.tcs.in`) and (b) data itself
(documents you ingest, or a live page a tool like Fetch/Playwright MCP
reads). Everything else — vector store, observability, any MCP tool
server — runs locally. Here's how each piece in this repo currently
stands against that:

| Component | Status | Notes |
|---|---|---|
| LLM (gateway provider) | ✅ compliant — explicitly the allowed exception | `GATEWAY_BASE_URL` |
| Ollama (local fallback) | ✅ compliant | runs on `localhost:11434` |
| Chroma vector store | ✅ compliant | embedded, persisted to local disk (`chroma_index/`) |
| Groq / OpenAI providers | ⚠️ **disallowed by default** | external cloud APIs — kept in `.env.example` only as a break-glass option, not a real choice under this constraint |
| Langfuse | ⚠️ **must be self-hosted/local** | do NOT point `LANGFUSE_HOST` at Langfuse Cloud (`cloud.langfuse.com`) — ask your SPOC if one's already running in the lab's network, or stand one up yourself (see `docker-compose.yml`'s notes) |
| Filesystem / Playwright MCP servers | ✅ compliant | local `stdio` processes (`npx` spawns a child process on the same machine) |
| A hypothetical hosted-SaaS MCP server (e.g. a cloud search API) | ⚠️ **would violate this** | if you add a new MCP server later, check it's local/internal before wiring it in — the `internal-search` SSE example in `domain.yaml` is deliberately `localhost` |

---

## 0b. Docker

Docker's confirmed available, so the whole backend is now containerized —
useful for keeping the local-only boundary clean and for not fighting
Python environment setup on a shared lab laptop.

```bash
cp backend/.env.example backend/.env   # fill in the event's API key
docker compose build
docker compose up
```

This builds `backend/Dockerfile` (multi-stage, uv-based) and starts it on
`localhost:8000`, with `chroma_index/` and `data/` mounted so re-running
the container doesn't lose your embedded index or require rebuilding the
image to add new documents. `frontend/index.html` still just opens
directly in a browser — no container needed for a single static file.

**Two things NOT pre-solved, on purpose:**
- **Langfuse** isn't in `docker-compose.yml` — standing it up correctly is
  a real multi-container stack (Postgres/ClickHouse/Redis depending on
  version) whose exact shape I can't verify without network access here.
  Use Langfuse's own `docker-compose.yml` from their repo directly rather
  than a hand-rolled one, or check if the lab already runs one for you.
- **Node.js for Playwright/Filesystem MCP servers** isn't in the runtime
  image by default — see the comment in `Dockerfile`'s runtime stage for
  the two ways to add it if you enable either server.

I couldn't actually run `docker build`/`docker compose up` in this
environment (no daemon available) — the Dockerfile and compose file are
verified for syntax and structure only. Build them on the lab laptop
early, not for the first time during the match.

---

## 1. What's actually in here

```
hackathon-framework/
├── docker-compose.yml              # local-only stack — see section 0b
├── backend/
│   ├── Dockerfile                  # multi-stage, uv-based
│   ├── .dockerignore
│   ├── app/
│   │   ├── ssl_patch.py          # import FIRST, always — corporate SSL fix
│   │   ├── config.py              # loads domain.yaml + picks LLM provider from env
│   │   ├── config/domain.yaml     # <-- THE FILE YOU EDIT PER HACKATHON
│   │   ├── core/
│   │   │   ├── state.py           # shared LangGraph state schema (TypedDict)
│   │   │   └── metrics.py         # rolling-window latency/error-rate/cache-hit tracker — see section 3c
│   │   │   └── observability.py   # tracing, structured logs, trace store
│   │   ├── agents/
│   │   │   ├── base.py            # BaseAgent — every agent traces itself automatically
│   │   │   ├── guardrail_agent.py # FIRST — deterministic PII redaction + jailbreak blocking
│   │   │   ├── intent_agent.py    # classifies the request
│   │   │   ├── retrieval_agent.py # RAG lookup + sufficiency check
│   │   │   ├── validation_agent.py# DETERMINISTIC safety floor (no LLM)
│   │   │   ├── risk_agent.py      # LLM reasoning layer
│   │   │   ├── decision_agent.py  # merges the two — hard-fail always wins
│   │   │   ├── routing_agent.py   # produces the final user-facing response
│   │   │   └── tool_agent.py      # OPTIONAL — MCP tool calling, skipped if no MCP server configured
│   │   ├── graph/builder.py       # assembles LangGraph FROM domain.yaml, not hardcoded
│   │   ├── rag/                   # ingestion (PDF/DOCX/HTML/text, real-data-first) + retriever (sufficiency scoring)
│   │   ├── services/
│   │   │   ├── llm_service.py     # ONE place that builds LLM/embedding clients (provider-switchable), + caching + cascading fallback
│   │   │   └── cache_service.py   # multi-level caching — Redis if configured, in-memory fallback — see section 3c
│   │   │   └── mcp_service.py     # OPTIONAL — MCP client, no-ops entirely if unconfigured
│   │   ├── api/                   # /chat, /trace, /suggested-questions, /personas, /health, /metrics
│   │   └── main.py                # FastAPI entrypoint
│   ├── tests/test_agents.py       # tests the safety-floor + decision-merge logic directly
│   ├── data/{real,synthetic}/     # drop your knowledge base docs here (real first!)
│   ├── pyproject.toml             # uv-managed deps — primary dependency spec
│   ├── requirements.txt           # legacy pip fallback, kept in sync with pyproject.toml
│   ├── .env.example
│   └── run.sh                     # uv sync && uv run uvicorn ... (falls back to pip if uv missing)
├── frontend/
│   └── index.html                 # single-file dark-theme UI: persona login, chat, trace panel
└── docs/
    ├── SDD_TEMPLATE.md                    # fallback spec template — no install needed
    ├── spec-kit-constitution-draft.md     # paste into spec-kit's /constitution command
    ├── spec-kit-specify-draft.md          # paste into spec-kit's /specify command
    ├── BEST_PRACTICES_FROM_REFERENCE_DECKS.md  # what 5 competitor decks did well, and what wasn't worth copying
    ├── LOVABLE_FRONTEND_PROMPT.yaml       # CURRENT — accurate to Code Shield AI + the real API contract, paste into Lovable
    └── LOVABLE_FRONTEND_PROMPT.md         # superseded — stale domain/contract, kept for reference only
```

**Verified working right now, offline, without any packages installed:**
every Python file compiles clean, `domain.yaml` parses and matches the
expected schema, and the deterministic-safety-floor + decision-merge logic
was executed directly and produces the correct `rejected` /
`auto_approved` / `needs_more_info` outcomes for the three test scenarios
(a hard-fail always wins over a low AI risk score; insufficient RAG context
always escalates rather than guessing). What I could **not** run in this
environment: anything that needs `langchain`/`fastapi`/`chromadb` installed
or a real LLM call, because this sandbox has no network access. Run
`pip install -r requirements.txt` (with `--break-system-packages` if
needed) on your hackathon laptop and it'll install normally — that part is
untested by me, only by static/syntax review.

---

## 2. Adapting this to a NEW hackathon problem (do this first)

You should only ever need to touch **one file**: `app/config/domain.yaml`.

1. Rewrite `domain.name` / `problem_statement` for your actual problem.
2. Rewrite `personas` to your actual user roles (not generic auth).
3. Adjust `deterministic_rules` to your actual hard-fail conditions, and
   add the matching branch in `agents/validation_agent.py::_evaluate_rule`
   (rule *definitions* live in YAML, rule *logic* is one small function —
   deliberate tradeoff for hackathon speed, see the comment in that file).
4. Adjust `thresholds` to taste — these numbers are what you'll explain to
   the jury when they ask "why did it auto-approve this one?"
5. Point `rag.real_source_path` at your real data. If it's empty at
   startup, ingestion logs a warning and falls back to
   `rag.synthetic_fallback_path` — per the real-data-first standing rule,
   it will NOT silently prefer synthetic data if real data exists.
6. If your pipeline needs a 7th agent, or a different order: write the
   class in `app/agents/`, register it in `app/agents/__init__.py`, add one
   entry to `agent_pipeline` in domain.yaml. The graph builder reads that
   list — you don't touch `graph/builder.py`.

Nothing else needs to change. That's the whole point of this base.

---

## 2a. RAG input formats and input guardrails (added after reviewing 5 competitor decks)

**File formats**: `rag/ingestion.py` now reads `.pdf`, `.docx`, `.html`/`.htm`,
`.txt`, `.md`, `.csv`, `.json` — drop policy documents, claims files,
contracts, or exported reports in whatever format they actually exist in
under `data/real/`; you don't need to convert anything to plain text
first. PDF pages and DOCX paragraph groups keep their page/paragraph
number in chunk metadata, and markdown files get a lightweight "which
heading was this chunk under" tag — both show up in the trace panel's
retrieved-context view.

**Resilience** (three real production lessons folded in from a reference
deck's documented findings): embedding-provider rate limits retry with
backoff instead of crashing ingestion; a failed run resumes from the last
successful batch instead of rebuilding the whole index; every chunk has a
hard character cap independent of the configured chunk size, so one
oversized block can't silently fail a batch.

**Input guardrails**: `agents/guardrail_agent.py` runs FIRST, before intent
classification — deterministic, no LLM. It redacts detected PII (email,
phone, SSN-like, credit-card-like patterns) from the query before any
other agent sees it, and blocks outright on jailbreak/prompt-injection
phrase matches ("ignore previous instructions," "reveal your system
prompt," etc.). This was a genuine gap the framework had before — two of
five reference decks led with exactly this check, ahead of everything
else in their pipeline.

See `docs/BEST_PRACTICES_FROM_REFERENCE_DECKS.md` for the full breakdown
of what else those decks did well, including several things deliberately
**not** built here (a real graph database, OPA/Rego policy engines,
constrained-optimization retrieval) with the reasoning for each — worth
reading before a judge asks "why didn't you use X."

---

## 3. Running it

```bash
cd backend
cp .env.example .env      # edit LLM_PROVIDER + keys for the event

export UV_NATIVE_TLS=1    # MUST be set before any uv command, not after
uv sync                    # reads pyproject.toml, creates .venv, writes uv.lock on first run
./run.sh                   # sets UV_NATIVE_TLS=1 again (in case of a fresh shell), then `uv sync && uv run uvicorn ...`
```

`run.sh` is uv-first: it runs `uv sync` then `uv run uvicorn app.main:app`.
If `uv` isn't on PATH it falls back to `pip install -r requirements.txt
--break-system-packages` + plain `uvicorn` automatically — you don't need
to remember which one to use, just run `./run.sh`.

Common commands once synced:
```bash
uv run pytest tests/ -v            # run the test suite (no network needed)
uv add some-new-package            # add a dependency — updates pyproject.toml + uv.lock together
uv run python -m py_compile app/some_file.py   # quick syntax check on one file
```

Then open `frontend/index.html` directly in a browser (or serve it with
any static server). It talks to `http://localhost:8000` by default — set
`window.API_BASE = "http://your-host:8000"` in a `<script>` tag before the
main script if you're serving it from somewhere else.

Drop at least one real document into `backend/data/real/` before the
event; a placeholder sample is in `data/synthetic/sample_policy.md` so
first boot has something to ingest.

---

## 3a. Observability with Langfuse

Every agent span and every LLM call is now also sent to Langfuse, nested
correctly (`chat_request` trace → per-agent span → LLM generation with
model + token usage), in addition to the lightweight local trace panel
that already existed. This is on top of, not instead of, the local trace —
if Langfuse is unreachable the demo keeps working off the local panel with
zero code changes needed.

**Setup:** the GenAI Lab architecture already runs a Langfuse container
next to the LLM gateway (see the lab's architecture diagram) — you usually
just need an API key pair from it, not a new deployment. Set these three
in `.env`:
```
LANGFUSE_HOST=http://<lab-langfuse-host>:3000
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
```
Leave the two keys blank and everything still runs — `core/langfuse_tracing.py`
is a no-op wrapper: every function checks `is_enabled()` first and returns
`None`/does nothing if Langfuse isn't configured or is unreachable. Nothing
in the agent pipeline can fail because Langfuse is down.

**What's wired where:**
- `api/routes_chat.py` opens one Langfuse trace per `/chat` request, using
  our own `trace_id` as the Langfuse trace id too — so the local trace
  panel and Langfuse show the *same* ID with no lookup step needed.
- `core/observability.py`'s `traced_agent_run` opens/closes a Langfuse
  **span** per agent automatically — you don't add anything to a new agent
  to get this, it's inherited from `BaseAgent`.
- `services/llm_service.py`'s `invoke_json` optionally opens a Langfuse
  **generation** nested under the calling agent's span, capturing the
  model name, prompt, completion, and token usage. `IntentAgent` and
  `RiskAgent` (the two agents that actually call the LLM) already pass
  their span in — copy that one-line pattern for any new LLM-calling agent.
- `GET /trace/{id}` now also returns `langfuse_trace_url` (always available
  once Langfuse is configured — it's just a URL, no API call needed) and a
  best-effort `langfuse_summary` (latency, cost, observation list) fetched
  server-side via the Langfuse API, so a judge without a Langfuse login
  still sees the numbers in our own UI.
- The frontend's trace panel (`frontend/index.html`) shows a purple
  "Langfuse" card above the per-agent cards: stats + observation list if
  the summary fetch succeeded, an "Open full trace ↗" link either way, or
  a plain "not configured" note if you haven't set the keys — never a
  broken panel.

**One caveat worth reading, not just skimming:** the Langfuse Python SDK's
low-level fetch API (used for `langfuse_summary`) has changed across major
versions, and this was written without network access to check against a
live install. If `client.api.trace.get(...)` doesn't match your installed
SDK version, `fetch_trace_summary` catches the exception and returns
`None` — the UI falls back to "summary unavailable, open the full trace
instead" rather than crashing `/trace/{id}`. The trace/span/generation
*creation* calls (the ones that actually get data into Langfuse in the
first place) use much more stable, long-standing SDK methods and are far
less likely to have moved.

---

## 3b. MCP (Model Context Protocol) tools — optional

The handbook's own FAQ (13.11.19) hedges on this: "organizing committee is
exploring all possibilities to bring latest technologies on board... MCP,
GraphDB etc." So this is built to be **entirely optional and zero-cost
when absent** — same posture as Langfuse.

**How it's wired:**
- `app/config/domain.yaml`'s `mcp_servers: []` — empty by default. Add
  entries (stdio or SSE/streamable-http transport) to actually enable it.
  Node.js is confirmed available on the lab laptop, so the commented
  `filesystem` and `playwright` stdio examples in `domain.yaml` are real
  options — flip `enabled: true` once tested, not blindly during the match.
- `IntentAgent` now also outputs `requires_tool_use` alongside
  `requires_retrieval` — a genuine second signal from the same LLM call,
  no extra cost.
- `ToolAgent` (`app/agents/tool_agent.py`) runs ONLY when both
  `requires_tool_use` is true AND at least one MCP server is enabled in
  `domain.yaml` (`graph/builder.py`'s `_skip_tool` conditional edge
  checks both). With `mcp_servers: []`, this check is always false, so
  the pipeline behaves exactly as it did before MCP support existed — no
  performance cost, no new failure mode.
- `RiskAgent`'s prompt now includes a "live tool results" section
  alongside RAG context, so tool output actually informs the risk
  reasoning rather than sitting unused.
- Tool calls show up in the trace panel exactly like everything else —
  the panel already renders `tool_calls` per agent step, so no frontend
  changes were needed for this.

**On Playwright MCP specifically** (`@playwright/mcp`, Microsoft's
official server): it drives a real browser — navigate, click, fill
forms, read the page via its accessibility tree (cheaper on tokens than
screenshots) — which is a materially stronger capability than the Fetch
server discussed earlier (Fetch only gets static HTML; Playwright handles
JS-rendered pages and multi-step flows). Two things worth testing on
Monday, specifically, before relying on it Friday:
1. First run downloads real browser binaries (a few hundred MB) via
   `npx` — test this completes over the lab network, since it's had SSL/
   proxy friction before on other things.
2. The browser's own network traffic isn't covered by `ssl_patch.py`
   (that only patches Python's `httpx`/`requests`) — if it needs to reach
   a site behind the same corporate SSL inspection, that's a separate
   problem to solve if it comes up.

Decide `--headless` vs. not based on whether you want the jury to
literally watch the browser navigate during the demo (good theater if
it's reliable) or want it fast and invisible (safer if you're tight on
time and don't want a rendering hiccup live).

**To actually enable it:** uncomment/add an entry under `mcp_servers` in
`domain.yaml`, set `enabled: true`, and restart. Try it with
`IntentAgent`'s classification alone first (check `/trace/{id}` to see
whether `requires_tool_use` fires as expected) before wiring a real MCP
server under time pressure.

**Same honest caveat as Langfuse:** `mcp_service.py` was written without
network access to verify against a live install of `mcp` /
`langchain-mcp-adapters` — their exact connection-dict schema and client
method names have moved across versions before. Every call degrades to
"no tools available" on failure rather than crashing `/chat`, but verify
`_to_adapter_connection` and `_load_tools_async` against whatever version
actually installs on the lab laptop during Monday's tool-familiarization
window (handbook 7.4) — not during the demo.

---

## 3c. Caching, cascading fallback, and monitoring

Built from a standard production-RAG checklist (query cache, embedding
cache, vector-search cache, LLM response cache; cascading fallback if a
component fails; response-time/error-rate/throughput monitoring).

**Caching** (`services/cache_service.py`) — four levels, Redis-backed if
`REDIS_URL` is set (must be local — see `docker-compose.yml`'s optional
`redis` service, `--profile cache`), otherwise an in-process in-memory
cache with zero setup, same graceful-degradation posture as Langfuse/MCP:

| Level | Where | Key |
|---|---|---|
| Query embedding | `llm_service.py::_CachingEmbeddings` | the query text |
| Vector-search result | `rag/retriever.py` | `(query, top_k)` |
| LLM response | `llm_service.py::invoke_json` | `(model, temperature, prompt)` — only cached at temperature ≈0, so a deliberately-random call is never flattened by caching |
| Full `/chat` response | `api/routes_chat.py` | `(persona_id, message)` |

A cache hit on `/chat` still returns the **original** `trace_id`, not a
fake one — `/trace/{id}` shows the real run that produced the cached
answer, and the frontend shows a "⚡ cached" badge on the message so a
cached response is never indistinguishable from a fresh one.

**Cascading fallback** — two independent fallback chains, both logged so
a degraded path is visible, never silently hidden:
- LLM call fails (gateway down) → retry once against local Ollama
  (`llm_service.py::invoke_json`) → if that also fails, raise a clear
  combined error rather than a confusing stack trace from whichever
  provider happened to be tried last.
- Vector search fails (Chroma unavailable) → fall back to a simple
  keyword-overlap search over the same stored documents
  (`rag/retriever.py::_keyword_search`) → `retrieval_mode` in the trace
  reports `"vector"`, `"cached"`, or `"keyword_fallback"` so you always
  know which path actually answered.

**Monitoring** (`core/metrics.py`, `GET /metrics`) — a rolling window of
the last 500 requests, no external monitoring stack: average and p95
latency, error rate, throughput, cache hit rate, and retrieval-fallback
rate, each checked against targets in `domain.yaml`'s `monitoring`
section (`response_time_target_s: 2.0`, checked against **p95** not the
average, `max_error_rate: 0.05`). Shown as a compact strip in the
frontend, refreshed after every chat message.

**Chunking retuned**: `chunk_size`/`chunk_overlap` changed from 1000/200
to **350/70** (see `domain.yaml`'s `rag` section for the full rationale)
— smaller chunks with meaningful overlap generally retrieve better than
large ones, though this is a starting point to tune per your actual
documents, not a fixed rule. The splitter also now prefers breaking at
sentence boundaries (`". "`, `"! "`, `"? "`) before falling back to word
breaks, so chunks stay grammatically intact more often.

---

## 4. How this maps to what judges check

| Judging criterion | Where it lives |
|---|---|
| **Working UI** | `frontend/index.html` — dark theme (standing rule), persona login cards, live chat |
| **Working chatbot, every screen** | Chat panel + `/suggested-questions`, which regenerates from **live** data (current RAG sources + recent real user questions) on every message — not a static list |
| **Working RAG** | `rag/ingestion.py` (real-data-first) + `rag/retriever.py` (sufficiency scoring) |
| **Multi-agent LangChain/LangGraph** | 8 typed agents in `agents/` (including an input-guardrail agent and an optional MCP tool agent), wired by `graph/builder.py` straight from `domain.yaml` — see section 3b |
| **Traceability / observability** | Every agent call is wrapped in `traced_agent_run` (timing, confidence, tool calls, errors); `GET /trace/{id}` and the right-hand panel in the UI show it live, per request. Also sent to **Langfuse** as a nested trace → span → generation hierarchy with token usage — see section 3a — with a purple summary card in the same panel and a deep link to the full Langfuse view |
| **Enterprise readiness / production thinking** | Multi-level caching, a cascading fallback if the LLM gateway or vector DB fails, and a live `/metrics` view (latency, error rate, throughput) checked against configurable targets — see section 3c. A judge asking "what happens if your gateway goes down mid-demo" has a concrete, working answer, not a hand-wave |
| **Explainability of code and LLM behavior** | Every module's docstring says *why* it exists, not just what it does — read them out loud in the demo. `DecisionAgent` is the one to walk the jury through: it's the concrete proof that a deterministic hard-fail overrides the LLM's risk score, never the other way around |

**The one sentence to say to the jury:** *"Deterministic rules are our
safety floor — they run first, need no LLM, and can never be overridden.
The AI only reasons over what's genuinely ambiguous, and when its own
retrieval isn't confident enough, it escalates to a human instead of
guessing. Every one of those decisions is logged per-agent, per-request,
and you can inspect it right now in the trace panel."*

---

## 5. Known gotchas already handled here (so you don't re-learn them under pressure)

- **SSL on the corporate network**: `ssl_patch.py` patches `ssl`, `httpx`,
  and `requests` together and must be the first import in `main.py`. Set
  `UV_NATIVE_TLS=1` *before* `uv run`, not after — `run.sh` does this for you.
- **Stale `.env`**: a hardcoded value there beats `LLM_PROVIDER` switching
  logic silently. Audit it before assuming a provider switch took effect.
- **LangGraph node/state-key collisions**: every node name here ends in
  `_node` (`intent_node`, `risk_node`, …); every state field is a plain
  noun with no suffix (`intent`, `risk_assessment`, …). Keep that
  convention when you add agents — mixing them causes a non-obvious
  `ValueError` at graph-compile time.
- **Ollama + `OpenAIEmbeddings`**: `check_embedding_ctx_length=False` is
  already set in `llm_service.py` when the provider resolves to Ollama.
- **Package pins**: `langchain-openai>=0.3,<0.4` pinned against
  `langchain-core==0.3.59` in `pyproject.toml` (and mirrored in
  `requirements.txt` for the pip fallback). Run `uv add <package>` rather
  than editing `pyproject.toml` by hand when adding something new — it
  keeps `uv.lock` in sync so the whole team gets the same resolved
  versions instead of "works on my laptop."
- **Null/placeholder fields silently passing**: `validation_agent.py`'s
  `required_fields_present` rule explicitly treats `<user-object-id>`,
  `n/a`, `tbd`, empty string, etc. as failures, not passes — the exact
  class of bug that was jury-visible in a previous demo.

---

## 6. What to build next if you have time left

- Swap `TraceStore`'s in-memory dict for Postgres/Redis if the trace
  history needs to survive a restart.
- Add a second conditional edge in `graph/builder.py` (there's already one
  example: skipping retrieval when `intent.requires_retrieval` is false) —
  e.g. skip `RiskAgent` entirely when `validation_hard_fail` is already true,
  to save an LLM call on requests that are going to be rejected regardless.
- Add PDF ingestion to `rag/ingestion.py` (`pdfminer.high_level.extract_text`,
  same pattern as the sample RAG code in the TCS handbook) if your real data
  arrives as PDFs rather than text/markdown.
- Add auth for real (persona selection here is a UI convenience, not a
  security boundary) if this needs to outlive the demo.
