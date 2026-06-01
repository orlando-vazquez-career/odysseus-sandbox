# 07 — Agent Loop, Tools & MCP

> The autonomous agent: a multi-round streaming loop that exposes tools, parses tool calls across formats, executes them (with security gating), feeds results back, and terminates. Adapted from **opencode**.

**Files covered:** `src/agent_loop.py`, `src/agent_runs.py`, `src/agent_tools.py`, `src/builtin_actions.py`, `src/builtin_mcp.py`, `src/mcp_manager.py`, `src/tool_execution.py`, `src/tool_implementations.py`, `src/tool_index.py`, `src/tool_parsing.py`, `src/tool_schemas.py`, `src/tool_security.py`.

---

## Overview

`stream_agent_loop` (`agent_loop.py:1218`) runs the loop. Each round: assemble a system prompt (RAG-selected tool descriptions via ChromaDB + MCP descriptions + skills + active-doc context) → call the LLM via `stream_llm_with_fallback` → parse tool calls (native `tool_calls` OR fenced/XML/DSML text) → `execute_tool_block` → inject results back → iterate. Termination: no tool blocks (natural), `max_rounds` (default 20), `max_tool_calls` budget, a loop-breaker (≥4 stuck rounds or ≥15 same-type calls), or per-round wall-clock deadline. MCP tools are namespaced `mcp__{server}__{tool}`; four built-in stdio servers (image_gen, memory, rag, email) + one NPX browser server auto-register at startup. An optional teacher-escalation hook can re-invoke the loop under a stronger model.

---

## Per-file breakdown

### `src/agent_loop.py`
- `stream_agent_loop(endpoint_url, model, messages, …)` async generator, main entry (`:1218`).
- `_build_system_prompt(...)` assembles messages + MCP schemas (`:529`); `_build_base_prompt(...)` tool descriptions + skills + integrations (`:912`); `_assemble_prompt(...)` selects `TOOL_SECTIONS` (`:381`).
- `_detect_admin_intent` keyword scan to expose admin tools (`:480`); `_recent_context_for_retrieval` builds RAG query (`:503`).
- `_resolve_tool_blocks` (native vs fenced) (`:1002`); `_append_tool_results` (native→`tool` role; text→`user` role `[Tool execution results]`) (`:1031`).
- `_run_verifier_subagent` fresh-context skeptic that cold-reads the tool log (`:1168`); `_compute_final_metrics` (TPS, ctx%) (`:1083`).
- **State:** `TOOL_SECTIONS` (name→markdown) (`:172`); cached base prompt; `_ADMIN_TOOLS` (`:905`); per-run `_recent_call_sigs`(deque6), `_stuck_rounds`, `_force_answer`, doc-stream accumulators.
- **Notables:** `compact=True` for API models (one-liner tool list); document context as `_protected` system msg (`:698`); skills injection via Jaccard + per-user prefs (`:800`); auto-create-document fallback if model dumps ≥30-line code block (`:1692`); per-round deadline `max(timeout·4,1200)s` (`:1508`); `_force_answer` sends NO schemas to force conclusion (`:1437`).

### `src/agent_runs.py`
Detached-run manager: keeps streams alive after the SSE client disconnects, supports reconnect/replay. `_Run`(buffer, subscribers, status, task) (`:24`); `start` (`:129`); `subscribe` (replay then live) (`:146`); `stop` (`:183`); `_drain` (awaits prior task before writing) (`:76`); `_EVICT_GRACE_S=180` (`:41`). Survives tab close, not server restart. ⚠️ Unbounded per-run buffer for 3 min after last subscriber.

### `src/agent_tools.py`
Façade/re-export. `MAX_AGENT_ROUNDS=20`; `ToolBlock=namedtuple(tool_type,content)` (`:63`); `set_mcp_manager`/`get_mcp_manager` singleton (`:70`); `TOOL_TAGS` (60+ tool-type strings that trigger execution as fenced-block langs) (`:29`); `MAX_OUTPUT_CHARS=10_000`.

### `src/builtin_actions.py`
Server-side **scheduled-task actions** (no LLM unless noted), each returns `(result, success)`. `TaskNoop`/`TaskDeferred` (BaseException) skip/delay a run (`:18`,`:30`). Highlights: `action_tidy_sessions/documents/research/calendar`, `action_consolidate_memory` (LLM dedup) (`:67`), `action_classify_events` (`:518`), `action_summarize_emails`/`draft_email_replies`/`extract_email_events`/`mark_email_boundaries`/`learn_sender_signatures`, `action_check_email_urgency` (LLM triage 0–3) (`:1568`), `action_daily_brief` (`:1111`), `action_test_skills`/`audit_skills`, `action_ping_notes`, and **`action_ssh_command`/`run_script`/`run_local`** (arbitrary shell, owner-scoped only) (`:264-285`). `BUILTIN_ACTIONS` registry (`:2138`). ⚠️ ssh/script actions execute arbitrary commands with no gate beyond task `owner`.

### `src/builtin_mcp.py`
Auto-registers built-in MCP servers at startup. `_BUILTIN_SERVERS` (4 Python stdio: `image_gen`, `memory`, `rag`, `email`) (`:48`); `_BUILTIN_NPX_SERVERS` (`builtin_browser` → `@playwright/mcp --headless --caps vision`) (`:56`); `register_builtin_servers` (Python as tasks, NPX delayed 3s, 30s timeout) (`:68`); `MCP_DISABLED` from `ODYSSEUS_DISABLE_MCP`.

### `src/mcp_manager.py`
`McpManager` lifecycle. `connect_server` → `_connect_stdio`/`_connect_sse` (`:29`,`:53`,`:112`); `call_tool("mcp__{id}__{name}", args)` with builtin auto-reconnect (`:196`); `_do_call` (handles Playwright screenshot images) (`:238`); `get_all_openai_schemas` (**skips builtin Python servers** — they use code-block format; includes `builtin_browser`) (`:297`); `get_tool_descriptions_for_prompt` (cached) (`:369`). Identity hints (email/account) pulled from env vars. ⚠️ No OAuth here (handled per-server / in `routes/mcp_routes.py`).

### `src/tool_execution.py`
Central dispatcher. `execute_tool_block(block, session_id, disabled_tools, owner, progress_cb) → (desc, result)` (`:477`); `_direct_fallback` = canonical in-process exec for bash/python/read_file/write_file/web_search (`:293`); `_run_subprocess_streaming` (ring buffer, 2s progress) (`:59`); `format_tool_result` (`:747`). **Security gating** (`:537-560`): (1) `disabled_tools`; (2) `_ADMIN_TOOLS` requires `_owner_is_admin`; (3) `is_public_blocked_tool` blocks all `NON_ADMIN_BLOCKED_TOOLS` + every `mcp__*` for non-admins. `DEFAULT_BASH/PYTHON_TIMEOUT=3600`; `#!bg` detaches via `bg_jobs`. ⚠️ `_MCP_TOOL_MAP` for bash/python/etc. points at non-existent servers → always hits `_direct_fallback` (dead routing layer).

### `src/tool_implementations.py`
All `do_*` non-subprocess tools: documents (`do_create/update/edit/suggest_document`, FIND/REPLACE parsing) (`:174-461`), `do_search_chats` (owner-scoped LIKE) (`:504`), `do_manage_skills` (`:576`), `do_manage_tasks` (`:813`), `do_manage_endpoints` (`:1006`), `do_manage_mcp` (live connect) (`:1071`), `do_manage_settings` (incl `disable_tool`). ⚠️ Module-level `_active_document_id`/`_active_model` globals = cross-user race risk.

### `src/tool_index.py`
ChromaDB-backed RAG tool selection. `ToolIndex` singleton (`:123`); `index_builtin_tools`/`index_mcp_tools` (`:155`,`:195`); `retrieve(query,k)` cosine (`:259`); `get_tools_for_query` = RAG + keyword hints + schedule regex (`:426`). `ALWAYS_AVAILABLE` (bash, python, web_search, read_file, api_call, app_api, …) (`:24`); `BUILTIN_TOOL_DESCRIPTIONS` (60+) (`:61`); `_KEYWORD_HINTS` (`:294`). Falls back to keyword-only if Chroma/embeddings unavailable.

### `src/tool_parsing.py`
Parses 5 formats: fenced blocks (primary), `[TOOL_CALL]{...}`, XML `<invoke>`, MiniMax `<tool_code>`, DeepSeek DSML (normalized first). `parse_tool_blocks` (`:321`); `strip_tool_blocks` (`:388`); `_normalize_dsml` (`:71`); `_TOOL_NAME_MAP` (~60 aliases) (`:86`). XML path delegates to `function_call_to_tool_block` so all schema tools work via XML.

### `src/tool_schemas.py`
`FUNCTION_TOOL_SCHEMAS` (50+ OpenAI function schemas) (`:23`); `function_call_to_tool_block(name, args)` converts native calls → `ToolBlock`, routing email tools to `mcp__email__*` (`:1016`,`:1033`).

### `src/tool_security.py`
`NON_ADMIN_BLOCKED_TOOLS` (29 tools: bash, python, read_file, write_file, manage_*, send_email, vault_*, download/serve_model, …) (`:14`); `is_public_blocked_tool` (those + all `mcp__*`) (`:49`); `owner_is_admin_or_single_user` (`:56`); `blocked_tools_for_owner` (`:70`). Single-user (unconfigured auth) = admin.

---

## The tool catalog (condensed)

**Always-available but admin-gated** (blocked for non-admins): `bash`, `python`, `read_file`, `write_file`, `web_search`, `app_api`. **Always available to all:** `list_served_models`.
**General-user document/session/AI tools:** `create/update/edit/suggest_document`, `generate_image`, `chat_with_model`, `ask_teacher`, `list_models`, `manage_session`, `ui_control`, `create_session`, `list_sessions`, `send_to_session`, `pipeline`, `manage_notes`, `trigger_research`, `manage_research`.
**Admin-only management:** `manage_memory/skills/tasks/endpoints/mcp/webhooks/tokens/documents/settings/calendar`, `search_chats`, `api_call`.
**Email (admin-only, via MCP):** `list_email_accounts`, `send_email`, `list_emails`, `read_email`, `reply_to_email`, `bulk_email`, `archive/delete/mark_email_read`, `resolve_contact`, `manage_contact`.
**Cookbook (mostly admin):** `download_model`, `serve_model`, `list_served_models`, `stop_served_model`, `search_hf_models`, `serve_preset`, `adopt_served_model`, …
**Gallery:** `edit_image`.

> Full per-tool args/gating are enumerated across `tool_index.py:BUILTIN_TOOL_DESCRIPTIONS`, `tool_schemas.py:FUNCTION_TOOL_SCHEMAS`, and `tool_security.py:NON_ADMIN_BLOCKED_TOOLS`.

## MCP integration
- Startup registration via `builtin_mcp.register_builtin_servers`; user servers restored from DB (`McpServer`).
- Connection: stdio (`StdioServerParameters` → `stdio_client` → `initialize` → `list_tools`) or SSE.
- **Built-in Python servers (image_gen/memory/rag/email) are invoked via fenced code blocks, NOT exposed as OpenAI function schemas** — only `builtin_browser` and user servers are. Disabled tools per server in `McpServer.disabled_tools`. OAuth tokens stored plaintext in `McpServer.env`.

## Cross-references
- Invoked by `routes/chat_routes.py` (agent mode, wrapped in `agent_runs`), `src/task_scheduler.py` (LLM tasks), `src/teacher_escalation.py` (inline takeover), `src/bg_monitor.py` (bg-job follow-up), `routes/skills_routes.py` (skill test/audit). MCP servers detailed in [12-mcp-servers](12-mcp-servers.md). Security model in [04](04-core-layer.md)/[17](17-data-model-and-conventions.md).

## Oddities / risks
1. **Dead MCP routing** for bash/python/etc. (`_MCP_TOOL_MAP` → non-existent servers; always `_direct_fallback`).
2. **`_active_document_id` module globals** → multi-user concurrent agent races.
3. **`action_ssh_command`/`run_script`** = arbitrary shell via the scheduler with only owner scoping.
4. **`write_file`/bash have no path sandbox** — admin sessions have unrestricted FS access.
5. **All `mcp__*` blocked for non-admins** — no read-only MCP tools for public users.
6. **Prompt cache keyed on `bool(mcp_mgr)`**, not MCP generation — new MCP tools need a restart to appear.
7. **`agent_runs` buffers** unbounded for 3 min post-disconnect.
