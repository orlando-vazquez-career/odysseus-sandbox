# 10 — Routes / HTTP API (`routes/`)

> The complete HTTP surface: ~47 modules registered as **39 routers** in `app.py` ([03](03-bootstrap-and-app-entry.md)). Endpoints are grouped here by domain. Auth gating legend: `admin` = `require_admin`; `priv:X` = `require_privilege("X")`; `user` = `require_user`/`get_current_user` (owner-scoped); `owner` = strict per-row owner check (returns **404** not 403 to avoid enumeration); `none` = unauthenticated.

> Per-file backend dependencies and request models are abbreviated; see the linked subsystem docs for handler internals.

---

## Group A — Auth, session, chat, prefs, presets

### `routes/auth_routes.py` — `/api/auth`, `setup_auth_routes(auth_manager)`
Login/identity/2FA/users/settings/integrations.

| Method | Path | Gate | Purpose |
|---|---|---|---|
| POST | `/setup` | none (first-run only) | Create first admin |
| POST | `/signup` | none (if enabled) | Self-register |
| POST | `/login` | rate-limited+TOTP | Auth → session cookie |
| POST | `/logout` | – | Revoke token |
| GET | `/status` | public | Session + privileges |
| POST | `/change-password`, `/2fa/{setup,confirm,disable}`, GET `/2fa/status` | session | Password + TOTP |
| GET/POST | `/users`, PUT `/users/{u}/privileges`, DELETE `/users` | admin | User CRUD + privileges |
| GET/POST | `/features`, `/settings` | GET public (secrets scrubbed) / POST admin | Feature flags + app settings |
| GET/POST/PUT/DELETE | `/integrations[...]`, `/integrations/{id}/test` | admin (keys masked) | 3rd-party integrations |

⚠️ Cookie `httponly`+`samesite=lax`, `secure` only if `SECURE_COOKIES=true`. `GET /settings` callable unauthenticated (only secret-shaped keys blanked). `DELETE /users` takes a body (non-standard).

### `routes/api_token_routes.py` — `/api`, `setup_api_token_routes()`
`GET/POST /tokens`, `DELETE /tokens/{id}` — all `admin`. Tokens `ody_`+43-char, bcrypt-hashed, raw shown once. Scope hardcoded `chat`. Invalidates `app.state` token cache on change.

### `routes/session_routes.py` — `/api`, module-level router
Session lifecycle (19 routes): `GET /sessions`, `POST /session`, `PATCH /session/{id}`, archive/unarchive, `DELETE /session/{id}` (blocked if starred), `DELETE /sessions/all` (admin), `/session/{id}/{export,important,compact}`, `POST /sessions/auto-sort`, `GET /session/{id}/context_info`, etc. Gate: `owner` via `_verify_session_owner` (404). ⚠️ Duplicate `GET /api/history/{id}` also in history_routes; `compact` duplicated with divergent logic; incognito purge deletes sessions named "Nobody"/"Incognito".

### `routes/history_routes.py` — no prefix, `setup_history_routes(session_manager)`
Message-level mutation: `GET /history/{id}`, `POST /session/{id}/{truncate,message,delete-messages,edit-message,mark-stopped,update-last-meta,merge-last-assistant,fork,compact}`, `GET /conversations/topics`. Gate: `owner`. JSON bodies. Skips `metadata.hidden` messages.

### `routes/chat_routes.py` — no prefix, `setup_chat_routes(...)`
The chat pipeline entry. `POST /chat` (non-stream), `POST /chat_stream` (SSE), `GET /chat/resume/{id}`, `POST /chat/stop/{id}`, `GET /chat/stream_status/{id}`, `POST /inject_context/{id}`, `GET /search`, `POST /rewrite`. Gate: `owner` + `_enforce_chat_privileges` (`allowed_models`, `max_messages_per_day`). Agent runs are **detached** via `agent_runs` (survive disconnect). `_TOOL_INTENT_PATTERNS` auto-escalate chat→agent. SSE events: see [06](06-llm-and-chat-pipeline.md). ⚠️ `x-tz-offset` header sets a module-global in calendar_routes (cross-request race).

### `routes/chat_helpers.py` — no router
The turn orchestrator (not endpoints): `build_chat_context` (preset→preprocess→preface→compact→trim), `save_assistant_response`, `run_post_response_tasks` (memory/skill extraction, token accounting, webhook, auto-name), `auto_name_session`, `try_fallback_endpoint` (⚠️ sync `requests.get` in async path). See [06](06).

### `routes/assistant_routes.py` — `/api/assistant`, `setup_assistant_routes(task_scheduler)`
`GET /session`, `GET/PATCH /settings`, `POST /run/{task_id}`, `GET /run-status/{task_id}`, `GET /available-timezones`. Gate: `owner` (404). Manages the singleton personal-assistant CrewMember + check-in tasks.

### `routes/prefs_routes.py` — `/api/prefs`, `setup_prefs_routes()`
`GET /prefs`, `GET/PUT /prefs/{key}`. Gate: `user`. ⚠️ **No key allowlist** (any authenticated user writes arbitrary keys); relative `data/user_prefs.json`; `_load_for_user` exported and used widely.

### `routes/personal_routes.py` — `/api/personal`, `setup_personal_routes(...)`
`GET /personal`, `POST /reload`, `POST /add_directory`, `DELETE /remove_directory`, `POST /upload`, `DELETE /file`. Mostly `admin` ⚠️ **except `/upload` = `user`** (any user adds to shared RAG store; RAG itself disabled — see [08](08-memory-rag-search.md)).

### `routes/preset_routes.py` — no prefix, `setup_preset_routes(preset_manager)`
`GET /presets`, `POST /presets/custom` (admin), `GET/POST /presets/templates`, DELETE template, `POST /presets/expand`, `GET/POST /presets/groups`. ⚠️ GET routes **public**; `/presets/expand` is **unauthenticated LLM call**.

---

## Group B — Documents, email, contacts, calendar, notes, tasks, signatures

### `routes/document_routes.py` — no prefix, `setup_document_routes(...)`
~23 routes: `POST /document`, `/documents/import-pdf`, `GET /documents/library`, `GET /document/{id}` + versions/restore, archive, `/documents/{tidy,ai-tidy,export-zip}`, PDF pipeline (`/export-pdf/preview`, `/render-pages`, `/page/{n}.png`, `/ai-fill-annotations`, `/render-pdf`, `/export-pdf`, `/prepare-signed-reply`). Gate: `priv:can_use_documents` + `owner` (`_verify_doc_owner` → 404). Signature IDs filtered by owner before decode. `VERSION_COALESCE_SECONDS=60`.

### `routes/document_helpers.py` — no router
`_doc_to_dict`, `_verify_doc_owner` (404), `_owner_session_filter` (`filter(False)` when anon), `_locate_upload`, `_derive_title`.

### `routes/editor_draft_routes.py` — `/api/editor-drafts`, `setup_editor_draft_routes()`
`GET/POST /editor-drafts`, `GET/PUT/DELETE /editor-drafts/{id}`. Gate: `user` + `_owns` (⚠️ `_owns` returns True when `user is None`). Stores image-editor layer-state JSON (capped 200 rows).

### `routes/email_routes.py` — `/api/email`, `setup_email_routes()` (starts poller)
~40 routes: list/read/search/folders, attachments (`/attachment-as-doc`, `/attachment-path`), flags (read/unread/answered/spam), move/archive/delete, compose-upload, schedule, send/draft, `extract-style`, summarize, `ai-reply`, style, config, urgency-state, accounts CRUD + test + set-default. Gate: `require_owner` / `_assert_owns_account` (404). 3-layer cache (list 8s, read 60s, IMAP pool). ⚠️ **`attachment-as-doc` for .docx/.txt sets ALL docs `is_active=False`** (destructive bug); `resolve_contact` ignores owner; HTML sanitizer in `_EmailHtmlSanitizer`.

### `routes/email_helpers.py` — no router
IMAP/SMTP plumbing: `_imap`/`_imap_connect` (pooled), `_get_email_config` (5-tier: account_id→default→first→settings→env, Fernet-decrypt), `_send_smtp_message`, `_fetch_sender_thread_context`, `_pre_retrieve_context` (blind-injection guarded), `_EMAIL_REPLY_SYS_PROMPT_BASE`, `_init_scheduled_db` (9 SQLite tables in `data/scheduled_emails.db`).

### `routes/email_pollers.py` — no router
Background passes: `_auto_summarize_pass_single` (summary/reply/calendar-extract/urgency/classify per email, 10/run cap), `_scheduled_poll_once` (sends due scheduled emails). ⚠️ Auto-summarize loop **not started** (`_summarize_task=None`, scheduler owns it); only scheduled-email poller runs (30s). Calendar extraction not owner-scoped.

### `routes/contacts_routes.py` — `/api/contacts`, `setup_contacts_routes()`
list/search/add/import/export/config/clear, edit/delete. **All `admin`** (no per-user isolation). Dual backend: CardDAV (httpx REPORT) or `data/contacts.json`. ⚠️ CardDAV password plaintext in settings; contacts shared across admins; consumed by email `_pre_retrieve_context`.

### `routes/calendar_routes.py` — `/api/calendar`, `setup_calendar_routes()`
config/test/sync, calendars CRUD, events CRUD, import/export ICS, quick-parse (NLP→event). Gate: `_require_user` + null-owner gate (404). `_parse_dt_pair` (tz→naive UTC), `parse_due_for_user` (uses `X-Tz-Offset` ContextVar). ⚠️ `delete_calendar` swallows errors as HTTP 200; ICS export drops UTC flag (round-trip shift).

### `routes/note_routes.py` — `/api/notes`, `setup_note_routes(task_scheduler)`
notes CRUD, pin/archive, item toggle, `POST /fire-reminder`, `POST /reorder`. Gate: `user` + owner. `dispatch_reminder` → browser/email/ntfy channels + LLM synthesis. ⚠️ Notes hard-delete; runtime import of `email_routes._get_email_config` (circular risk).

### `routes/task_routes.py` — `/api/tasks`, `setup_task_routes(task_scheduler)`
~20 routes: list/create/update/delete, pause/resume/revert/run, runs history, notifications, meta (output-targets/actions/events), `POST /{id}/webhook/{token}` (**token-as-auth, no session**), webhook-regenerate, `POST /parse` (NL→draft). Gate: `user` + owner; `_ADMIN_ONLY_ACTIONS={run_local,run_script,ssh_command}`. `internal-tool` treated as admin. Cron validated via croniter.

### `routes/signature_routes.py` — no prefix, `setup_signature_routes()`
`GET/POST /signatures`, `DELETE /signatures/{id}`. Gate: `user` strict owner. ⚠️ When `user is None` (bypass) the owner filter is skipped → all signatures exposed; no PNG size cap.

---

## Group C — Models, cookbook, compare, research, memory, skills, search, embeddings

### `routes/model_routes.py` — `/api`, `setup_model_routes(model_discovery)`
`GET /models` (per-user 30s cache + bg probe), `/model-endpoints` CRUD, `/probe`/`/ping`/`/probe-selected`/`/probe-local` (admin), `/providers`, `/discover`, `GET /default-chat`, `GET/POST /tools` (disabled-tools). Gate: mutations `admin`; `/models` rejects anon when configured. `_curate_models`, `_is_chat_model`, parallel `_refresh_caches_bg` (ThreadPoolExecutor). ⚠️ Per-user scoping fixed a cross-user leak; keyed-probe 401 → empty (no curated fallback).

### `routes/cookbook_routes.py` — no prefix, `setup_cookbook_routes()`
`/api/cookbook/{ssh-key,setup,gpus,kill-pid,state,hf-latest,tasks/status}`, `/api/model/{download,cached,serve}`. **All `admin`** (except `hf-latest`=`user`). tmux/SSH/PowerShell orchestration. ⚠️ Every shell-bound input regex-validated (`cookbook_helpers`); `_validate_serve_cmd` binary allowlist; HF token Fernet-encrypted; PID<100 rejected.

### `routes/cookbook_helpers.py` — no router
Injection firewall: `_REPO_ID_RE`/`_REMOTE_HOST_RE`/`_SSH_PORT_RE`/`_GPU_LIST_RE` etc., `_validate_serve_cmd`, `_safe_env_prefix`, `_parse_serve_phase`.

### `routes/hwfit_routes.py` — `/api/hwfit`, `setup_hwfit_routes()`
`GET /system`, `/models`, `/image-models`. ⚠️ **No auth** — passes `host`/`ssh_port` to `detect_system` (validate downstream). `_apply_manual_hardware` simulation.

### `routes/compare_routes.py` — `/api/compare`, `setup_compare_routes(session_manager)`
`POST /start` (⚠️ no auth gate), `POST /{id}/vote` (owner 404), `POST /record`, `GET /history`, `DELETE /{id}`. Blind mapping in `Comparison` DB.

### `routes/research_routes.py` — no prefix, `setup_research_routes(research_handler, session_manager)`
`/api/research/{active,status,cancel,result,report,hide-image,unhide-images,library,detail,archive,start,stream,result-peek,spinoff}`. Gate: `_require_user` (401) + owner/disk-owner (404); `start`=`priv:can_use_research`. ⚠️ imports `src.database` (inconsistent); legacy ownerless JSON hidden from all.

### `routes/memory_routes.py` — `/api/memory`, `setup_memory_routes(...)`
debug/add/get/search/timeline/by-session/extract/audit/import, `{id}/pin`, GET/PUT/DELETE `{id}`. Gate: `user` + owner (strict); add/import = `priv:can_manage_memory`. Vector index synced on mutation. Wildcard routes last.

### `routes/skills_routes.py` — `/api/skills`, `setup_skills_routes(skills_manager)`
list/index/builtin (GET + admin override PUT/DELETE), add, `{id}` (get/markdown/test/test-status/save/update/delete), `audit-all` (+status/cancel), search. Gate: `user` + owner; builtin overrides `admin`. **Autonomous audit pipeline** (test→judge→self-edit→teacher→demote). Uses default/utility model (not caller's).

### `routes/search_routes.py` — no prefix, `setup_search_routes(config)`
`GET /search/config`, `POST /search`, `GET /search/providers`, `POST /search/query`. ⚠️ **No auth** (open web search). Uses `services.search`.

### `routes/embedding_routes.py` — `/api/embeddings`, `setup_embedding_routes()`
models list/download/status/delete, endpoint get/set/clear. ⚠️ **No auth** — model downloads + `os.environ` mutation + RAG/Chroma singleton reset open to anon.

---

## Group D — Admin, infra, MCP, shell, voice, media, misc

### `routes/admin_wipe_routes.py` — `/api/admin`, `setup_admin_wipe_routes(session_manager)`
`DELETE /wipe/{kind}` (chats/memory/skills/notes/tasks/documents/gallery/calendar). Gate: `admin`. ⚠️ **Irreversible, no confirmation token**; gallery wipe misses `data/generated_images`.

### `routes/backup_routes.py` — no prefix, `setup_backup_routes(...)`
`GET /export`, `POST /import`. Gate: `admin`. ⚠️ **Import `dict.update()` on settings/features = arbitrary settings injection** (could overwrite keys/endpoints); no size limit.

### `routes/vault_routes.py` — `/api/vault`, `setup_vault_routes()`
config/login/unlock/lock/logout. Gate: `admin`. Bitwarden `bw` CLI subprocess. ⚠️ **`BW_SESSION` stored plaintext** in `data/vault.json` (chmod best-effort); inherits full `os.environ` into `bw`.

### `routes/cleanup_routes.py` — `/api/cleanup`, `setup_cleanup_routes(session_manager)`
`GET /preview`, `POST /` — Gate: `user` (own data only).

### `routes/diagnostics_routes.py` — no prefix, `setup_diagnostics_routes(...)`
`GET /db/stats`, `/rag/stats`, `/test/youtube`, `POST /test-research`. ⚠️ **No auth**; `test-research` hardcodes `gpt-oss-120b`@localhost.

### `routes/mcp_routes.py` — `/api/mcp`, module-level router
servers CRUD + reconnect, tools list/disable, Google OAuth (authorize/callback/exchange). Gate: `admin`. ⚠️ **Adding a stdio server = arbitrary code execution** (documented); OAuth tokens written plaintext; host-header used in form action.

### `routes/webhook_routes.py` — `/api`, module-level router
webhooks CRUD + test (admin), **`POST /api/v1/chat`** (API token `chat` scope — for n8n/Make). `sync_chat` accepts inline `api_key` (⚠️ may persist to session on disk). SSRF-validated URLs; secrets encrypted.

### `routes/shell_routes.py` — no prefix, `setup_shell_routes()`
`POST /shell/exec`, `/shell/stream` (admin), `GET /cookbook/packages` (none), `POST /cookbook/packages/install` (admin). ⚠️ **Highest-risk surface** — arbitrary OS commands as the server user. Local `_require_admin` is weaker than `core.middleware`. **`pty`/`fcntl` are Unix-only → `setup_shell_routes` ImportErrors on Windows.** `venv` query param unquoted → injection on `/cookbook/packages` (no auth).

### `routes/stt_routes.py` / `tts_routes.py` — `/api/stt`, `/api/tts`
`/stats`, `/transcribe` | `/synthesize`, `/clear-cache`. ⚠️ **No auth** on any (resource exhaustion; no size/length limits). Delegate to injected services.

### `routes/upload_routes.py` — `/api/upload`, `setup_upload_routes()` (returns tuple!)
`POST /upload` (user, rate-limited), `/cleanup`+`/stats` (admin), `GET /{id}` (owner-or-admin), `/{id}/vision` (GET/PUT). ⚠️ When auth unconfigured, `download_file` has no access control; rate-limit logic possibly bypassable. **Returns `(router, cleanup_coro)` — caller must unpack.**

### `routes/gallery_routes.py` — no prefix, `setup_gallery_routes()` (~33 routes)
gallery upload/replace/rename/rotate, library/tags/albums/stats, ai-tag(-batch), patch/delete, download-zip, clear/dedupe tags; `/api/image/{inpaint,harmonize,sharpen,denoise,upscale-local,remove-bg,enhance-face}`. Gate: gallery routes `owner`; **`/api/image/*` = none** ⚠️ (GPU/CPU exhaustion + **SSRF**: `_endpoint`/`_model` from body route to arbitrary servers). Real-ESRGAN/GFPGAN/rembg optional.

### `routes/gallery_helpers.py` — no router
`GalleryPatch`, `_extract_exif` (GPS DMS→decimal), `_image_to_dict` (⚠️ `tags`==`user_tags` dup), `_owner_filter` (`filter(False)` when anon).

### `routes/emoji_routes.py` / `font_routes.py`
`GET /api/emoji/{code}.svg` (OpenMoji CDN proxy + cache, regex-validated, none); `GET /api/fonts/custom` (lists `static/fonts/custom/`, none).

### `routes/__init__.py`
Empty package marker.

---

## Cross-cutting auth patterns
- **Identity** stamped by `AuthMiddleware` ([03](03)), read via `src/auth_helpers` ([05](05)). `require_privilege` **fails open** on unknown keys.
- **404-not-403** for cross-owner access (anti-enumeration) — consistent across documents/sessions/research/compare/email/assistant.
- **Owner filters** return `filter(False)` for anonymous (empty result) — gallery/documents.
- **Internal-tool token** + `X-Odysseus-Owner` lets agent tools call back impersonating a user ([04](04-core-layer.md)).

## Oddities / security highlights
1. **Unauthenticated endpoints:** `/api/search/*`, `/api/embeddings/*`, `/api/hwfit/*`, `/api/image/*`, `/api/stt`, `/api/tts`, `/api/compare/start`, `/api/presets[/expand]`, diagnostics. Several mutate process state or burn resources.
2. **`attachment-as-doc` deactivates all documents** (destructive bug, `email_routes.py`).
3. **`shell_routes` imports break on Windows** (`pty`/`fcntl`).
4. **Backup import = arbitrary settings overwrite.**
5. **`/api/image/*` SSRF** via body-supplied endpoint.
6. **`prefs` has no key allowlist**; **contacts admin-shared**; **vault session plaintext**.
7. Duplicate `compact`/`history` endpoints (session vs history routes) with divergent behavior.
