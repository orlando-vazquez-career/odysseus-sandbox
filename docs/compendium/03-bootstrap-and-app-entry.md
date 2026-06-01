# 03 — Bootstrap & Application Entry

> How the FastAPI application object is assembled at startup, the middleware chain, router registration, and the background tasks kicked off on boot.

**Files covered:** `app.py` (~831 lines), `src/app_initializer.py`, `src/app_helpers.py`.

---

## Overview

`app.py` is a slim orchestrator. It loads `.env` (`app.py:3`), configures logging (`:37`), constructs the `FastAPI` object (`:44`), and adds four middleware layers. Importing `core.database` early triggers `init_db()` at module load (full DDL + ~25 incremental migrations — see [04-core-layer](04-core-layer.md)). `src/app_initializer.py:initialize_managers()` then constructs every domain manager (memory, sessions, uploads, personal docs, API keys, presets, chat, research, model discovery, skills) and returns them as a flat dict. `app.py` unpacks those, builds ancillary services (TTS, STT, `WebhookManager`, `TaskScheduler`, `McpManager`), registers **39 routers** (all under `/api/*` or no-prefix), mounts `/static`, and declares SPA catch-all routes. A `startup` event then launches ~8 fire-and-forget async tasks. `src/app_helpers.py` is a tiny pure-utility module (file read, data-URL encode, path-traversal guard).

---

## Per-file breakdown

### `app.py`
Key objects:
- `app = FastAPI(...)` (`app.py:44`).
- `_RevalidatingStatic(StaticFiles)` — forces `Cache-Control: no-cache` on `.js/.css/.html` (`:277`).
- `AuthMiddleware.dispatch` — three-path auth: internal-tool token → Bearer `ody_*` API token → session cookie (`:163`). Maintains an in-memory token-prefix cache (`_refresh_token_cache` `:147`, `_token_cache_invalidate` `:140`).
- `_RequestTimeoutMiddleware.dispatch` — wraps `call_next` in `asyncio.wait_for(REQUEST_HARD_TIMEOUT≈45s)`, returns 504; 9 exempt streaming prefixes (`:88`).
- `serve_generated_image(...)` — hex-hash validation + gallery ownership check + 1-year immutable cache (`:297`).
- `_serve_html_with_nonce(...)` — injects the per-request CSP nonce into HTML (`:601`).
- `startup_event()` (`:675`) and `shutdown_event()` (`:933`).

**Middleware registration order** (`add_middleware` is applied LIFO, so the last added is outermost):
1. `CORSMiddleware` (`:51`) — allow credentials, GET/POST/PUT/DELETE.
2. `SecurityHeadersMiddleware` (`:61`, from `core/middleware.py`) — per-request CSP nonce, `X-Frame-Options`, `X-Content-Type-Options`.
3. `_RequestTimeoutMiddleware` (`:102`).
4. `AuthMiddleware` (`:163`) — added only when `AUTH_ENABLED=true`.

⇒ Runtime outer→inner: **Auth → Timeout → Security → CORS**. (A timed-out auth check returns 504 before CORS headers are set.)

**Startup sequence (condensed):** load `.env` → logging → `FastAPI()` → CORS → Security → Timeout → `AuthManager()` (`:107`) → conditional `AuthMiddleware` → mount `/static` → `init_youtube()` → `rag_manager=None; rag_available=False` (`:354`) → `from src.config import config` → `initialize_managers(BASE_DIR, rag_manager)` (`:364`) → `set_session_manager(...)` → `get_tts_service()` → register 4 custom exception handlers (`:388`) → `WebhookManager` → **39 routers** (`:411-597`) → `McpManager` + `set_mcp_manager` → wire `ai_interaction` → `TaskScheduler` + `set_task_scheduler` → SPA routes (`:609`).

**`startup_event()` background tasks:** purge incognito sessions; upload-cleanup loop; `start_bg_monitor()`; `_startup_mcp_connections()` (connect enabled MCP servers, 20s timeout); `_warmup_tool_index()`; `_warmup_endpoints()` (ping ≤5 LLM endpoints); `_keepalive_loop()` (re-ping every 60s); `_ensure_default_tasks()` (awaited before scheduler start); skill owner backfill; `task_scheduler.start()` (unless `ODYSSEUS_INPROCESS_TASKS=0`); `_null_owner_sweep_loop()` (hourly); `_skill_audit_nightly_loop()` (daily ~02:00); `_detect_ollama()` (auto-add Ollama endpoint if reachable). Tasks are stored in `app.state._startup_tasks` to avoid GC.

**Notable behaviors / gotchas:**
- **`rag_manager` is permanently `None`** (`:349,354`) — document RAG disabled (reportedly a `chromadb 1.4.1`/`pydantic 2.12` incompatibility). Vector **memory** is separate and may still run. *(Cross-check in [08-memory-rag-search](08-memory-rag-search.md).)*
- **Internal-tool identity:** loopback requests carrying `X-Odysseus-Internal-Token` (matching the per-process `INTERNAL_TOOL_TOKEN`) bypass auth and may impersonate any user via `X-Odysseus-Owner` (`:172`). This is how agent tools call back into the HTTP API.
- **`LOCALHOST_BYPASS=true`** lets any loopback request skip auth but sets no `current_user` (`:191-194`) → downstream may write ownerless rows.
- Bearer-token path calls `bcrypt.checkpw` synchronously in the async dispatch (event-loop blocking under high token RPS).
- No `if __name__ == "__main__"`; the app assumes `uvicorn app:app`.

### `src/app_initializer.py`
- `create_directories()` (`:27`) and `initialize_managers(base_dir, rag_manager=None) -> Dict[str,Any]` (`:32`).
- Constructs in order: `MemoryManager`, `SkillsManager`, `SessionManager` (+`set_session_manager`), `UploadHandler`, `PersonalDocsManager`, `APIKeyManager`, `PresetManager`, optional `MemoryVectorStore` (shares embedder with rag if present; rebuilds index from `memory_manager.load()` if empty; **all exceptions swallowed → `None`**), `ChatProcessor`, `ResearchHandler`, `ChatHandler`, `ModelDiscovery`; loads Brave key → `update_search_config`.
- **Gotchas:** `rag_manager` is always `None` at the call site, so `PersonalDocsManager`/`MemoryVectorStore` get `None`. Return keys `current_presets` and `PERSONAL_INDEX` are unused by `app.py`. Imports from `src.constants` while `app.py` imports `core.constants` (divergent — see [05-src-foundation](05-src-foundation.md)).

### `src/app_helpers.py`
Pure stdlib helpers: `read_if_exists(path)→str` (`:5`), `file_to_data_url(path,mime)→str` (`:13`), `abs_join(base,rel)` (`:19`), `inside_base_dir(base,path)→bool` (realpath + `commonpath` traversal guard, `:23`).

---

## Request lifecycle

```
HTTP request
  → CORSMiddleware
  → SecurityHeadersMiddleware (mint CSP nonce → request.state.csp_nonce; set headers on response)
  → _RequestTimeoutMiddleware (45s hard cap; streaming paths exempt)
  → AuthMiddleware (when AUTH_ENABLED):
        /static, exact-exempt paths       → pass
        X-Odysseus-Internal-Token + loopback → current_user = "internal-tool" (or impersonated owner)
        LOCALHOST_BYPASS + loopback        → pass (no user)
        Authorization: Bearer ody_*        → token cache + bcrypt verify → current_user="api"
        session cookie                     → AuthManager.validate_token → current_user=username
  → Router dispatch → handler
        handler reads request.state.current_user / api_token_owner
        may call require_admin / require_privilege, managers, task_scheduler, webhook_manager, mcp_manager
```

Background work starts either at boot (`startup_event`) or per-request (`asyncio.create_task`, scheduler).

---

## Registered routers (39)

`auth`(`/api/auth`), `upload`(`/api/upload`), `emoji`(`/api/emoji`), `session`(`/api`), `admin_wipe`(`/api/admin`), `memory`(`/api/memory`), `skills`(`/api/skills`), `chat`, `research`, `history`, `search`, `preset`, `diagnostics`, `cleanup`(`/api/cleanup`), `personal`(`/api/personal`), `embedding`(`/api/embeddings`), `model`(`/api`), `tts`(`/api/tts`), `stt`(`/api/stt`), `document`, `signature`, `gallery`, `editor_draft`, `task`(`/api/tasks`), `assistant`(`/api/assistant`), `calendar`(`/api/calendar`), `shell`, `cookbook`, `hwfit`(`/api/hwfit`), `compare`(`/api/compare`), `prefs`(`/api/prefs`), `backup`, `font`(`/api/fonts`), `mcp`(`/api/mcp`), `webhook`(`/api`), `api_token`(`/api`), `note`(`/api/notes`), `email`(`/api/email`), `vault`(`/api/vault`), `contacts`(`/api/contacts`). Full mapping + per-route detail in [10-routes-http-api](10-routes-http-api.md).

## Oddities / open questions
1. **`init_db()` at import time** — any import of `core.database` (tests, scripts) runs all migrations against the live DB.
2. **Middleware order** can surface 504s without CORS headers.
3. **`LOCALHOST_BYPASS` sets no user** → ownerless writes.
4. **MCP 20s connect timeout is collective** across all enabled servers.
5. **Orphaned `initialize_managers` return keys** (`current_presets`, `PERSONAL_INDEX`).
