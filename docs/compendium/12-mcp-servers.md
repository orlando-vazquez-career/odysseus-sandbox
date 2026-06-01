# 12 — MCP Servers (`mcp_servers/`)

> Four built-in Model Context Protocol servers (`email`, `image_gen`, `memory`, `rag`) run as stdio subprocesses, plus one NPX browser server. They are how the agent reaches email/images/memory/RAG/browser.

**Files covered:** `mcp_servers/__init__.py`, `_common.py`, `email_server.py`, `image_gen_server.py`, `memory_server.py`, `rag_server.py`. Related: `src/builtin_mcp.py` (registration), `src/mcp_manager.py` (connection), `src/tool_*` ([07](07-agent-and-tools.md)).

---

## Overview & the key architectural fact

Each Python server is a standalone script speaking the MCP stdio protocol (JSON-RPC 2.0 over stdin/stdout via the `mcp` SDK: `mcp.server.Server` + `stdio_server`). `src/builtin_mcp.py` launches them as `asyncio.create_task` subprocess children at startup with `PYTHONPATH=base_dir`; `src/mcp_manager.py` wraps each in an `mcp.ClientSession`, discovers tools via `list_tools()`, and routes `mcp__{server_id}__{tool}` calls back.

**Critical fact: the built-in MCP servers do NOT use HTTP loopback or `X-Odysseus-Internal-Token`.** Despite the framing of the internal-token mechanism, these four servers run in the same Python env + filesystem and **import `src.*` modules directly** (or open SQLite directly). This means they **bypass the entire FastAPI middleware stack** — no auth, no rate limiting, no audit logging for operations done through them.

**Exposure:** Built-in Python servers (email/image_gen/memory/rag) are invoked via **fenced code-blocks / the in-process tool path**, NOT exposed as OpenAI function schemas (`mcp_manager.get_all_openai_schemas` skips them). Only `builtin_browser` (NPX `@playwright/mcp`) and user-added servers get OpenAI schemas. All `mcp__*` tools are blocked for non-admin users (`tool_security`).

---

## Per-file breakdown

### `mcp_servers/__init__.py`
Empty package marker.

### `mcp_servers/_common.py`
Constants + `truncate(text, limit=10_000)` (`:14`). Defines `MAX_OUTPUT_CHARS`, `MAX_READ_CHARS`, `SHELL/PYTHON/SEARCH_TIMEOUT`. ⚠️ **Orphaned** — none of the four servers actually import `_common.py`; the shell/python/search timeouts are leftovers from when those ran as MCP servers (now native, see [07](07)).

### `mcp_servers/email_server.py` (the largest)
Full IMAP/SMTP client. Server `Server("email")`; `list_tools()` (`:1036`); `call_tool` dispatcher (`:1292`); `run()` (`:1583`).

| Tool | Args | Action |
|---|---|---|
| `list_email_accounts` | – | Read `email_accounts` SQLite table |
| `list_emails` | folder?, account? | IMAP SEARCH newest-first, merges accounts, attaches cached AI summaries |
| `read_email` | uid/message_id | RFC822 fetch, body+attachments |
| `send_email` | to, subject, body | SMTP + IMAP APPEND to Sent |
| `reply_to_email` | uid, body | Threaded reply, marks `\Answered` |
| `archive_email`/`delete_email`/`mark_email_read` | uid | IMAP MOVE/flag |
| `bulk_email` | action, uids | Batch flag/move |
| `search_emails` | query | IMAP SEARCH across INBOX+Sent+Archive |
| `download_attachment` | uid, index | Extract to `data/mail-attachments/` |

**Talks to Odysseus via:** direct SQLite (`data/app.db` `email_accounts`, `data/email_cache.db` summaries), `src.secret_storage.decrypt` (with identity fallback). No HTTP. ⚠️ `_ACCOUNT_CACHE` never invalidated (restart to pick up account changes); SMTP auto-fallback can send from an unintended account; body truncated 8000 chars.

### `mcp_servers/image_gen_server.py`
Single tool `generate_image(prompt, size?, quality?, model?)`. Late-imports `src.settings`, `src.ai_interaction._resolve_model` (endpoint + headers), `src.database` (GalleryImage). Calls the provider's `/images/generations` via `httpx` (outbound, not loopback), saves b64 → `data/generated_images/`, inserts `GalleryImage`, returns `/api/generated-image/{filename}`. Auto-detects `gpt-image-1.5`→`gpt-image-1`→`dall-e-3`. ⚠️ invalid sizes silently clamped; gallery insert failure swallowed; 300s timeout; relative save path.

### `mcp_servers/memory_server.py`
Single tool `manage_memory(action, …)` (list/add/edit/delete/search). Lazy `_ensure_init` builds `MemoryManager(DATA_DIR)` + `MemoryVectorStore` from `src.*` (`:27`). ⚠️ **`_initialized=True` set before imports** — if init fails, permanently "not available". Prefix-match IDs. **Does NOT pass `owner`** (unlike the in-process `ai_interaction.do_manage_memory`) → owner-agnostic in multi-user. There are thus **two memory-management implementations** (in-process owner-aware vs MCP owner-agnostic).

### `mcp_servers/rag_server.py`
Single tool `manage_rag(action)` (list/add_directory/remove_directory). Imports `src.rag_singleton.get_rag_manager` (**always None** — RAG disabled) + `src.personal_docs`. ⚠️ **Functionally dead for the agent**: not in `tool_execution._MCP_TOOL_MAP`, the agent uses in-process `ai_interaction.do_manage_rag`; this subprocess connects, registers its tool, and always returns "not available." Same `_initialized` trap. `add_directory` has no path-traversal guard.

---

## `_common.py` shared infra
Minimal: not a framework. No FastMCP, no token, no base-URL. Just `truncate` + timeout/output constants — and **unused** by the servers.

---

## Integration with the agent
- **Registration** (`src/builtin_mcp.py`): `_BUILTIN_SERVERS={image_gen,memory,rag,email}` (`:48`), `_BUILTIN_NPX_SERVERS={builtin_browser: "@playwright/mcp --headless --caps vision"}` (`:56`); `register_builtin_servers` fires one task per server (NPX delayed 3s, 30s timeout); `PYTHONPATH` injected; `ODYSSEUS_DISABLE_MCP` kill-switch.
- **Connection** (`src/mcp_manager.py`): stdio `StdioServerParameters`→`ClientSession.initialize`→`list_tools`; namespacing `mcp__{server}__{tool}`; `_reconnect_builtin` on failure (`:266`); `get_all_openai_schemas` **skips built-in Python servers** (`:297`).
- **Invocation paths** ([07](07-agent-and-tools.md)): email tools exposed as native function schemas → `tool_schemas.function_call_to_tool_block` rewrites to `mcp__email__*` → `tool_execution` dispatches via `mcp.call_tool`. `generate_image`/`manage_memory` go via fenced-block `_MCP_TOOL_MAP`. `manage_memory`/`manage_rag` ALSO have in-process `ai_interaction` implementations.
- **Security** (`src/tool_security.py`): email/memory tools in `NON_ADMIN_BLOCKED_TOOLS`; all `mcp__*` blocked for non-admins.

---

## Cross-references
| Server | Registered | Invoked from | Schema |
|---|---|---|---|
| email | `builtin_mcp.py:51` | `tool_schemas`→`tool_execution` | `tool_schemas.py`, `tool_index.py` |
| image_gen | `builtin_mcp.py:49` | `tool_execution._MCP_TOOL_MAP` | `tool_schemas`, `tool_index` |
| memory | `builtin_mcp.py:50` | `_MCP_TOOL_MAP` OR `ai_interaction` | `tool_schemas`, `tool_index` |
| rag | `builtin_mcp.py:51` | (agent uses in-process `do_manage_rag`) | — |
| builtin_browser | `builtin_mcp.py:57` | OpenAI schemas | `mcp_manager` auto-gen |

## Oddities / risks
1. **`rag_server` is dead for the agent** (consumes a subprocess slot, always "not available").
2. **Dual `manage_memory`** with diverging owner semantics (MCP path owner-agnostic).
3. **No HTTP loopback / no internal token** — servers bypass all middleware (no auth/rate-limit/audit).
4. **`_initialized=True` before imports** in memory/rag servers — no retry on failure.
5. **`_common.py` unused**; SMTP unintended-sender fallback; OAuth tokens for user MCP servers stored plaintext in `McpServer.env`.
6. **Registering a user stdio MCP server = RCE** (admin-gated; see `routes/mcp_routes.py` in [10](10-routes-http-api.md)).
