# 04 — Core Layer (`core/`)

> The foundational layer: authentication, the persistent data schema + DB engine, HTTP security middleware, the session lifecycle bridge, atomic file writes, and shared exceptions.

**Files covered:** `core/__init__.py`, `core/auth.py`, `core/database.py`, `core/models.py`, `core/middleware.py`, `core/constants.py`, `core/session_manager.py`, `core/atomic_io.py`, `core/exceptions.py`.

> The **full column-level data dictionary** for every ORM table lives in [17-data-model-and-conventions](17-data-model-and-conventions.md). This document explains the *code* of the core layer; that one is the *schema reference*.

---

## Overview

`core/` owns the persistent schema (`core/database.py`), a self-contained multi-user auth system (`core/auth.py`) backed by flat JSON files rather than the DB, the in-memory session model + lifecycle bridge (`core/models.py` + `core/session_manager.py`), HTTP security headers + the admin gate (`core/middleware.py`), and crash-safe JSON writes (`core/atomic_io.py`). A subtle but important design fact: **user accounts and login sessions are NOT in SQLite** — they live in `data/auth.json` and `data/sessions.json`. The SQLite DB holds everything else (chats, documents, gallery, calendar, email metadata, tasks, etc.).

---

## Per-file breakdown

### `core/__init__.py`
Public surface of the package. Re-exports LLM helpers from `src.llm_core` (`llm_call`, `llm_call_async`, `stream_llm`, `list_model_ids`, `normalize_model_id`, `LLMConfig`) (`core/__init__.py:12-18`), plus `AuthManager`, `SecurityHeadersMiddleware`, the exception types, the `Session`/`ChatMessage` **dataclasses** (from `core/models.py`, not the ORM classes), and `SessionManager`. Uses `from .constants import *` (wildcard) so every constant is auto-exported. ⚠️ Because it re-exports the *dataclass* `Session`/`ChatMessage`, `from core import Session` gives you the dataclass, not the ORM row.

### `core/auth.py`
Multi-user password + TOTP + session-token auth; state in `data/auth.json` (users) and `data/sessions.json` (live tokens). `threading.RLock` (`_sessions_lock`, `core/auth.py:62`) guards token ops.
- `_hash_password` / `_verify_password` — bcrypt with per-call gensalt (`:44`, `:48`).
- `AuthManager.setup(username,password)` first-run admin (`:158`); `create_user`/`delete_user` (`:164`,`:181`, deleting a user revokes their live tokens `:201-209`).
- `get_privileges(username)` merges stored privileges with `DEFAULT_PRIVILEGES`; admins always get `ADMIN_PRIVILEGES` (`:222`); `set_privileges` refuses to modify admins (`:231`).
- TOTP: `totp_generate_secret` → pending (`:267`); `totp_confirm_enable` verifies + mints **8 plaintext backup codes** (`:282-297`); `totp_verify` checks backup codes (consuming) then `pyotp` with `valid_window=1` (`:303`). Issuer `"Odysseus"`.
- Sessions: `create_session` returns a 64-hex token, `TOKEN_TTL=7 days`, no sliding renewal (`:346`); `validate_token`/`get_username_for_token` enforce expiry + an **orphan guard** (deleted user → next request kicked out) (`:360`,`:385`).
- Two boot migrations: `_migrate_single_user` (legacy flat format → `users` dict, `:106`) and `_migrate_legacy_admin_role` (`role="admin"` → `is_admin`, `:123`).
- ⚠️ **TOTP secrets and backup codes are stored plaintext in `auth.json`** — leak = 2FA bypass + offline bcrypt attack.

### `core/database.py` (~1777 lines — the canonical schema)
- `engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})`; `SessionLocal = sessionmaker(...)`; `DATABASE_URL` defaults `sqlite:///./data/app.db` (`:25-34`).
- `TimestampMixin` adds `created_at`/`updated_at` (`:14`). `EncryptedText(TypeDecorator)` transparently Fernet-encrypts via `src.secret_storage`, with plaintext pass-through for legacy rows and an `enc:` prefix sentinel (`:37`).
- FastAPI deps: `get_db()` generator (`:1660`) and `get_db_session()` context manager (`:1674`).
- `init_db()` (`:1486`) runs `Base.metadata.create_all` + **~25 additive migration functions**, and is **called at module import** (`:1776`) — importing `core.database` anywhere triggers the full migration suite against the live DB.
- Migration strategy: **no Alembic** — bespoke functions using raw `sqlite3` + `PRAGMA table_info` guards for idempotent `ALTER TABLE ADD COLUMN`; one (`_migrate_add_task_automation_columns`) does a rename→create→insert→drop rebuild (`:1171-1212`). Three encryption migrations re-encrypt email passwords, signatures, and endpoint keys on boot (`:1528-1614`). `_migrate_assign_legacy_owner` (`:980`) reassigns every NULL-owner row across ~20 tables to the first admin on **every boot**.

**ORM tables (24)** — one-liners; full columns in [17](17-data-model-and-conventions.md):
`sessions` (chats), `chat_messages`, `documents` + `document_versions` (editor), `gallery_albums` + `gallery_images` (image gallery + EXIF), `email_accounts` (IMAP/SMTP, encrypted pw), `model_endpoints` (LLM providers, encrypted key), `mcp_servers`, `comparisons` (Compare tool), `signatures` (encrypted PNG/SVG), `api_tokens` (bcrypt-hashed `ody_*`), `webhooks`, `user_tools` + `user_tool_data` (AI-built mini-apps), `crew_members` (assistant personas), `scheduled_tasks` + `task_runs` (scheduler), `editor_drafts` (image editor layer state), `memories` (long-term memory; `timestamp` is an Integer epoch), `notes` (notes/checklists/reminders), `calendars` + `calendar_events` (CalDAV-aware), `integrations` (3rd-party APIs).

### `core/models.py`
**Dataclasses only** (no SQLAlchemy): `ChatMessage` (`:25`) and `Session` (`:43`, with `add_message()` delegating to `_session_manager._persist_message()` and `get_context_messages()`). `set_session_manager(manager)` (`:18`) wires the global at startup. ⚠️ Same class names as the ORM models in `core/database.py` — a persistent source of import confusion.

### `core/middleware.py`
- `INTERNAL_TOOL_TOKEN = secrets.token_hex(32)` per process (or from `ODYSSEUS_INTERNAL_TOKEN`), never persisted; header `X-Odysseus-Internal-Token` (`:16-17`). This is the bypass used by agent tools calling back into the HTTP API.
- `require_admin(request)` (`:20`): allows internal-tool header → checks `AUTH_ENABLED` (if `false`, **all admin routes open**) → `auth_manager.is_admin` else 403.
- `SecurityHeadersMiddleware.dispatch` (`:50`): per-request CSP nonce in `request.state.csp_nonce`, `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`. Tool-render endpoints (`/api/tools/*/render`) skip framing headers (sandbox iframe does isolation); `style-src 'unsafe-inline'` retained by design.

### `core/constants.py`
Paths + env-derived config. **`APP_VERSION = "0.9.1"`** (`:5`) — this is what `app.py` reports, even though `src/constants.py` says `1.0.0`. `SEARXNG_INSTANCE` default `http://localhost:8080` (vs `:8888` in `src/constants.py`). Also `MAX_CONTEXT_MESSAGES=90`, `REQUEST_TIMEOUT=20`, `CLEANUP_*`, `DEFAULT_TEMPERATURE/MAX_TOKENS`.

### `core/session_manager.py`
Bridges ORM `Session`/`ChatMessage` rows with the in-memory dataclasses; **lazy hydration**.
- `load_sessions()` loads top-100 non-archived, non-empty sessions as metadata-only stubs (`:43`); `_db_to_session_meta` builds an empty-`history` stub (`:76`), `_db_to_session` fully hydrates (`:100`).
- `get_session(id)` lazy-hydrates on miss and calls `_touch_session` — **a DB write on every read** (`:297`,`:312`).
- `_persist_message` inserts a `DbChatMessage` and bumps counts in one txn (`:175`); `truncate_messages`/`replace_messages` (`:214`,`:252`, microsecond-offset timestamps preserve ordering); `delete_session` nulls `Document.session_id` first to preserve library docs (`:403`); `cleanup_empty_sessions` (`:520`).
- ⚠️ Opens a fresh `SessionLocal()` per operation; in-memory `self.sessions` grows unbounded past the initial 100.

### `core/atomic_io.py`
`atomic_write_json` / `atomic_write_text`: write to `<path>.tmp.<pid>` → `flush` → `os.fsync` → `os.replace` (`:21`,`:36`). PID suffix avoids cross-process collisions; auto-`makedirs`. Used for `auth.json`, `sessions.json`, contacts, cookbook state, settings — **not** the SQLite DB. ⚠️ On Windows/NTFS `os.replace` over an existing file is not truly atomic, weakening the guarantee on this host.

### `core/exceptions.py`
`SessionNotFoundError`, `InvalidFileUploadError`, `LLMServiceError`, `WebSearchError` (each carries context). ⚠️ Byte-for-byte duplicated in `src/exceptions.py`; `core/__init__` re-exports the `core` versions. Cross-boundary `isinstance` checks can silently fail.

---

## Auth & session model (summary)

| Concept | Mechanism |
|---|---|
| User store | `data/auth.json` → `users[username]` = `{password_hash(bcrypt), created, is_admin, privileges, totp_*}` |
| Login session | `data/sessions.json` → `{token(64-hex): {username, expiry}}`, 7-day TTL, orphan-guarded |
| API token | `api_tokens` table; `ody_`+43-char body; bcrypt hash + 8-char `token_prefix` cache bucket; scopes (currently `chat`) |
| 2FA | TOTP (`pyotp`, window ±1) + 8 plaintext backup codes |
| Privileges | `can_use_agent/browser/bash/documents/research`, `can_generate_images`, `can_manage_memory`, `max_messages_per_day` (0=∞), `allowed_models` ([]=all). Admins → all-true. **Unknown keys fail OPEN** (see `src/auth_helpers.py`). |
| Global switches | `AUTH_ENABLED=false` removes auth entirely; `LOCALHOST_BYPASS=true` skips auth for loopback |

## Cross-references
- Auth identity is stamped by `AuthMiddleware` in [03-bootstrap-and-app-entry](03-bootstrap-and-app-entry.md); read via `src/auth_helpers.py` ([05](05-src-foundation.md)).
- Almost every `routes/*.py` imports `core.database` models and `core.middleware.require_admin` — see [10-routes-http-api](10-routes-http-api.md).
- `EncryptedText` depends on `src/secret_storage.py` ([05](05-src-foundation.md)).

## Oddities / risks
1. **Dataclass vs ORM name clash** (`Session`/`ChatMessage`).
2. **`init_db()` at import time** runs migrations on any import.
3. **`_migrate_assign_legacy_owner` on every boot** — full-table scan across ~20 tables.
4. **`_touch_session` writes on every read** — write amplification.
5. **TOTP secrets/backup codes plaintext** in `auth.json`.
6. **Soft FKs** (`notes.session_id`, `sessions.crew_member_id`, etc.) have no DB constraint — app-enforced only.
7. **`ScheduledTask.character_id`** is an orphan column (referenced table never created).
8. **Windows atomic-write caveat.**
