# 01 — Overview & Architecture

> What Odysseus is, the philosophy, the feature set, the layered architecture, runtime topology, and the request/chat/agent lifecycles. Start here, then follow the links into each subsystem.

---

## What it is

**Odysseus v1.0** is a **self-hosted AI workspace** — "the self-hosted version of the UI experience you get from ChatGPT and Claude, but with more jank and fun." It runs on your own hardware with your own data: **local-first, privacy-first**. A single FastAPI app serves a vanilla-JS SPA and orchestrates LLM providers (local or cloud), web search, vector memory, email, calendar, an image editor, and an autonomous agent.

**Scale:** ~420 files, ~70.8k lines Python (207 files) + ~121.9k lines JS (137 files) + a 33k-line CSS file. See [02](02-infrastructure-and-deployment.md) for the full inventory.

**Provenance:** the agent loop adapts **opencode** (MIT), Cookbook hardware-fit adapts **llmfit** (MIT), Deep Research adapts **Tongyi DeepResearch** (Apache-2.0). License MIT.

## Features
Chat (any local/API model), Agent (tools: shell, files, web, MCP, skills, memory), Cookbook (hardware scan → model download/serve), Deep Research (multi-step → visual HTML report), Compare (blind side-by-side), Documents (editor + AI edits + PDF forms), Memory/Skills (ChromaDB + fastembed), Email (IMAP/SMTP + AI triage), Notes & Tasks (reminders + scheduler), Calendar (CalDAV), an in-browser Image Editor, plus PWA/mobile, image gen, themes, 2FA, API tokens, webhooks.

## Tech stack
**Backend:** FastAPI + uvicorn (Python 3.11+), SQLAlchemy + SQLite, httpx, pydantic, bcrypt/pyotp/cryptography, croniter, `mcp` SDK, chromadb-client + fastembed (ONNX), pypdf (+ optional PyMuPDF AGPL), icalendar/caldav. **Frontend:** vanilla ES-module JS, no framework/build; highlight.js/KaTeX/Mermaid; vendored docx/xlsx/mammoth/html2pdf. **Infra:** Docker Compose (app + ChromaDB + SearXNG + ntfy). See [02](02-infrastructure-and-deployment.md).

---

## Runtime topology

```
                          ┌─────────────── Browser (PWA SPA, vanilla JS) ───────────────┐
                          │  static/index.html + ~137 JS modules + style.css            │
                          └───────────────────────────┬─────────────────────────────────┘
                                                       │ HTTP / SSE (/api/*)
                                                       ▼
   ┌───────────────────────────────  FastAPI app (app.py, :7000)  ───────────────────────────────┐
   │  Middleware: CORS → SecurityHeaders(CSP) → RequestTimeout(45s) → Auth(cookie/Bearer/internal) │
   │  39 routers (routes/) → handlers → managers (src/, services/) → core/ (auth, DB, models)       │
   │  Background: TaskScheduler · bg_monitor · email pollers · MCP connections · endpoint warmup     │
   └───┬───────────────┬───────────────┬───────────────┬───────────────┬───────────────┬───────────┘
       │ SQLAlchemy     │ httpx          │ chromadb-client│ httpx          │ stdio (mcp)    │ IMAP/SMTP/CalDAV
       ▼                ▼                ▼                ▼                ▼                ▼
   data/app.db    LLM providers      ChromaDB         SearXNG        MCP servers      mail / calendar
   + data/*.json  (OpenAI/Anthropic/  :8000           :8080         (email,image_gen,  servers
                  Ollama/vLLM/...)   (memory vecs)   (web search)   memory,rag,browser)
                                                      + ntfy :80 (push)
```

- **In Docker** the app reaches `chromadb:8000` and `searxng:8080` by service name; from the host they're `localhost:8100` / `127.0.0.1:8080`. ntfy on `localhost:8091`.
- **MCP servers** are stdio subprocesses spawned by the app; they import `src.*` directly and bypass HTTP. See [12](12-mcp-servers.md).

---

## Layered architecture

```
app.py                  FastAPI entry: middleware, 39 routers, startup tasks        → 03
core/                   auth (auth.json), DB engine + 24 ORM tables, middleware,     → 04
                        session_manager, atomic_io, constants  (the canonical base)
src/                    the bulk of backend logic:
  · foundation          config/settings/secrets/rate-limit/event-bus/resolver        → 05
  · llm + chat          llm_core, chat_handler/processor, compaction, prompt-security → 06
  · agent + tools       agent_loop, tool_*, mcp_manager, builtin_actions              → 07
  · memory/rag/search   memory(+vector), embeddings, chroma, rag(disabled), search/*  → 08
  · features            research, documents, pdf, uploads, scheduler, caldav, …       → 09
routes/                 ~47 modules → 39 routers (the HTTP surface)                   → 10
services/               skills, hwfit(Cookbook), stt/tts; DUP copies of memory/search → 11
mcp_servers/            stdio MCP: email, image_gen, memory, rag (+ NPX browser)      → 12
static/                 vanilla-JS SPA: shell + chat + compare/cookbook + editor +    → 13–14e
                        productivity apps + settings/panels + 33k-line style.css
scripts/                odysseus CLI (20 cmds), diffusion server, migrations          → 15
tests/                  pytest (security/ownership spec) + Antithesis fuzz            → 16
data/                   all runtime state (gitignored)                               → 17
```

**Key relationship:** `core/` owns persistence + auth + the data schema. `src/` is the logic layer (and `src/database.py`/`src/constants.py`/`src/exceptions.py` partly re-export or shadow `core/`). `services/` holds the skills/hwfit/stt/tts subsystems *plus duplicate copies* of memory/search/research/youtube that **routes** use while the **chat pipeline** uses the `src/` originals. `routes/` is thin HTTP glue calling into managers built by `src/app_initializer.py`.

---

## Request lifecycle
```
HTTP → CORS → SecurityHeaders(per-req CSP nonce) → RequestTimeout(45s, streaming exempt)
     → Auth (if AUTH_ENABLED): internal-tool token | LOCALHOST_BYPASS | Bearer ody_* | session cookie
     → router dispatch → handler (reads request.state.current_user; require_admin/require_privilege)
     → managers/services → core DB + external services → response (+ webhooks/scheduler side-effects)
```
See [03](03-bootstrap-and-app-entry.md) for boot order and the 8 startup background tasks.

## A chat turn (high level)
`POST /api/chat_stream` → privilege gate → context build (preset, attachments/vision, memory(vector+keyword), RAG, web search, skills — all wrapped as untrusted `role:user`) → compaction/trim → **chat** (`stream_llm_with_fallback`) or **agent** (`stream_agent_loop`) → SSE stream (deltas, tool nodes, doc streams, metrics) → think-strip → persist → background (memory/skill extraction, token accounting, webhook, auto-name). The frontend consumes the SSE in `chat.js`. See [06](06-llm-and-chat-pipeline.md) + [14a](14a-frontend-chat-and-models.md).

## The agent loop (high level)
Each round: RAG-select relevant tools → build system prompt (+ MCP descriptions, skills, active doc) → stream LLM with tool schemas → parse tool calls (native or fenced/XML/DSML) → execute (with admin/privilege gating) → feed results back → iterate until no tools / `max_tool_calls` / loop-breaker / deadline. Runs are detached (survive disconnect); an optional teacher model can take over on failure. See [07](07-agent-and-tools.md).

---

## Cross-cutting facts you must know
1. **`src/` vs `core/` divergence** — `core/database.py` is canonical; `src/` shims/shadows it. `APP_VERSION` is **0.9.1** (core, what the app reports) vs 1.0.0 (src). SEARXNG defaults differ (`:8080` vs `:8888`). ([05](05-src-foundation.md))
2. **`src/` vs `services/` duplication** — routes use `services.*`, chat pipeline uses `src.*`; separate search caches/analytics; some `services/*/service.py` facades are dead. ([11](11-services-layer.md))
3. **Document RAG is disabled** at runtime (chromadb/pydantic incompat); vector **memory** still works. ([08](08-memory-rag-search.md))
4. **Auth lives in flat JSON** (`auth.json`/`sessions.json`), not the DB. Privileges fail open on unknown keys. ([04](04-core-layer.md)/[17](17-data-model-and-conventions.md))
5. **Powerful + sharp:** arbitrary shell (bash/ssh tools, admin/owner-scoped), MCP servers bypass middleware, several unauthenticated routes, `/api/image/*` SSRF, backup-import settings injection, `attachment-as-doc` destructive bug, Windows `pty`/`fcntl` import break. Treat as an admin console; see SECURITY.md + [10](10-routes-http-api.md).
6. **Frontend is framework-free** — module coupling via `window.*` globals + a 33k-line CSS monolith. ([13](13-frontend-architecture.md))

## Where to go next
The **[00 index](00-index.md)** has the full document map and reading guides. For data structures, jump to **[17](17-data-model-and-conventions.md)**.
