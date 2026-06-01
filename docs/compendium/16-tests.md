# 16 — Tests & Quality

> The pytest suite (18 files) + an Antithesis fuzz harness. The `*_regressions.py` and `test_null_owner_gates.py` files are the de-facto **security/ownership specification**.

**Files covered:** `tests/conftest.py`, `test_agent_loop.py`, `test_app.py`, `test_auth_regressions.py`, `test_compare_js.py`, `test_context_compactor.py`, `test_cookbook_helpers.py`, `test_endpoint_resolver.py`, `test_model_context.py`, `test_model_routes.py`, `test_null_owner_gates.py`, `test_rate_limiter.py`, `test_research_utils.py`, `test_review_regressions.py`, `test_search_ranking.py`, `test_security_regressions.py`, `test_shell_routes.py`, `tests/bombadil-spec.ts`. Config: `pyproject.toml` (`testpaths=["tests"]`, `asyncio_mode="auto"`).

---

## Overview
pytest with `asyncio_mode="auto"`. **`conftest.py`** stubs heavy optional deps (`sqlalchemy`, `bcrypt`, `pyotp`, `httpx`, `fastapi`, `starlette`, `pydantic`) with `MagicMock` when absent, enabling a lightweight CI env; it provides a `src.database` stub too. Several test files add their own per-file stubs to dodge the SQLAlchemy declarative-metaclass conflict. The suite favors **pure-function unit tests** (often inlining the logic to avoid import pollution) and **source-text assertions** (reading a file's source to assert a security string is present) as trip-wires. `bombadil-spec.ts` is a TypeScript Antithesis fuzz harness driving a real browser.

---

## Per-file (highlights)
- **`conftest.py`** — `sys.modules` stubbing; no `@pytest.fixture`.
- **`test_agent_loop.py`** — `_detect_admin_intent` (last-user-message only, case-insensitive, multimodal) + `_compute_final_metrics` (estimated tokens, context% capped 100, prep timings).
- **`test_app.py`** — structural smoke (files exist, modules importable, exception classes real).
- **`test_auth_regressions.py`** — research endpoints reject anon (401) / wrong-owner (404); `pop_notifications` owner-filtered; shell-action task types admin-only; `ship_paused` defaults; source-text assertions.
- **`test_compare_js.py`** — Node-subprocess tests of `compare/state.js` + `icons.js` (reset preserves config, `_probed` cleared, SVG icons valid, storage keys namespaced). Skips if Node absent.
- **`test_context_compactor.py`** — `COMPACT_THRESHOLD==0.85`, `SUMMARY_MAX_TOKENS==1024`, prompt template structure.
- **`test_cookbook_helpers.py`** — injection firewall: `_safe_env_prefix`/`_validate_gpus`/`_validate_ssh_port` reject shell payloads.
- **`test_endpoint_resolver.py`** — `normalize_base`/`build_chat_url`/`build_headers` (no double-`/v1`, Anthropic `x-api-key`). Inlined logic.
- **`test_model_context.py`** — `_is_local_endpoint` (Tailscale `100.x`), `estimate_tokens` (ignores image blocks), `_lookup_known` (namespaced/tagged model IDs).
- **`test_model_routes.py`** — curation/probe/classification; keyed-probe 401 ≠ curated fallback; Anthropic no double-`/v1`.
- **`test_null_owner_gates.py`** — the **most-cited regression** ("regressed THREE times"): null-owner rows return 404 to authenticated users; anon owner-filters yield `filter(False)`.
- **`test_rate_limiter.py`** — sliding window (blocks at limit, per-key isolation, window expiry, cleanup).
- **`test_research_utils.py`** — `strip_thinking` (orphaned/Qwen tags), `is_low_quality`.
- **`test_review_regressions.py`** — shared-endpoint not auto-assigned to fresh users; preset migration/inject persistence; incognito no message-dup; `manage_tokens` admin gate; public-agent tool blocking; webhook private-URL block.
- **`test_search_ranking.py`** — news queries prefer AP/CBC/CTV over sports/social.
- **`test_security_regressions.py`** — broadest: untrusted-context is `role:user` not system; secret_storage Fernet round-trip + `0o600` key; IMAP `_q` quote-escape; compose-upload `Path.name` traversal strip; `require_user`/`require_admin` state machine; SSRF (URL + DNS-rebind); MCP admin gate.
- **`test_shell_routes.py`** — `_find_line_break` byte-buffer parsing (CRLF/CR/LF).
- **`bombadil-spec.ts`** — Antithesis fuzz: random login + click/type/scroll; asserts `noBlankPage`, `noModalStacking` (≤2), `chatInputAppears` within 10s after login.

---

## Security & ownership invariants encoded in tests
These tests ARE the security spec:
1. **Null-owner ≠ wildcard** — `owner IS NULL` rows are NOT visible to authenticated users; correct pattern is strict `owner == user` (not `if owner and owner != user`). (`test_null_owner_gates`, `test_review_regressions`)
2. **Research/notification ownership isolation** — anon 401, wrong-owner 404. (`test_auth_regressions`)
3. **Shell-action task types admin-only** (`run_local`/`run_script`/`ssh_command`).
4. **Shared endpoints not auto-assigned** to fresh users.
5. **Tool admin gating** (`manage_tokens`) + **public-agent tool blocking** (`send_email`/`read_file`/`app_api`/`mcp__email__*`).
6. **At-rest encryption** (Fernet, key `0o600`, fail-soft on bad token).
7. **SSRF** (URL + DNS rebind), **IMAP injection** (`_q`), **path traversal** (`Path.name`), **prompt-injection** (untrusted = `role:user`).
8. **Auth state machine** (configured/unconfigured/disabled) + **MCP admin gate**.

---

## Coverage map
| Subsystem | Tests | Depth |
|---|---|---|
| Agent loop helpers | test_agent_loop | deep |
| Endpoint resolver / model context | test_endpoint_resolver, test_model_context | deep |
| Model routes (curation/probe) | test_model_routes | deep |
| Auth helpers / state machine | test_security_regressions | deep |
| Null-owner gating | test_null_owner_gates | medium |
| Research auth | test_auth_regressions | deep |
| Secret storage / SSRF / IMAP / traversal | test_security_regressions | deep |
| Rate limiter, compactor, research utils, search ranking | respective | medium/shallow |
| Cookbook input sanitization | test_cookbook_helpers | medium |
| Compare JS (state/icons) | test_compare_js | medium (browser code excluded) |
| Shell line-break parsing | test_shell_routes | deep |
| UI liveness | bombadil-spec | fuzz |

**Major UNTESTED areas:** most frontend (only `compare/` + bombadil), email routes & polling, calendar/gallery/notes/tasks CRUD endpoints, chat streaming endpoint, session/memory routes, skill runner, DB migrations/`setup.py`, multi-user concurrency.

## Test-only patterns & oddities
- **Source-text assertions** (read `*.py` source as string) — brittle trip-wires for security strings (renaming a var/message breaks them).
- **Inlined pure functions** (`test_endpoint_resolver`) — eliminate import pollution but can drift from production.
- **`sys.modules.pop` + re-import** to apply monkeypatched paths.
- **`_FakeDb`/`_FakeQuery`** in-memory SQLAlchemy chain (`test_review_regressions`).
- **Node-subprocess** tests skip atomically if Node absent.

## Cross-references
Tests guard: agent [07](07-agent-and-tools.md), endpoint/model [05](05-src-foundation.md)/[06](06-llm-and-chat-pipeline.md), auth/security [04](04-core-layer.md), routes [10](10-routes-http-api.md), cookbook [10](10)/[11](11-services-layer.md). The encoded invariants are summarized in [17](17-data-model-and-conventions.md).
