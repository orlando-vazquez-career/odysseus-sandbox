# 17 — Data Model, Storage & Conventions

> The canonical data dictionary (every SQLite table + column), the `data/` directory layout, the flat-JSON stores, persistence patterns, the security/privilege model, and cross-cutting conventions. Schema source: `core/database.py` ([04](04-core-layer.md)).

---

## Storage topology

| Store | Location | Holds |
|---|---|---|
| **SQLite** | `data/app.db` (`DATABASE_URL`) | Everything except users/sessions: chats, documents, gallery, email metadata, endpoints, MCP, tasks, calendar, notes, memories, … |
| **auth.json** | `data/auth.json` | User accounts (bcrypt), privileges, TOTP secrets + backup codes (⚠️ plaintext) |
| **sessions.json** | `data/sessions.json` | Live login tokens `{token: {username, expiry}}` (7-day TTL) |
| **memory.json** | `data/memory.json` | Long-term memory entries (also mirrored to `memories` table + Chroma `odysseus_memories`) |
| **settings.json / features.json** | `data/` | Admin runtime settings (50+ keys) + 7 feature flags |
| **user_prefs.json** | `data/user_prefs.json` | Per-user prefs (theme, keybinds, CalDAV creds, model defaults) |
| **presets.json** | `data/presets.json` | Chat presets, user templates, group presets |
| **integrations.json** | `data/integrations.json` | 3rd-party API integrations |
| **scheduled_emails.db** | `data/scheduled_emails.db` | 9 email tables (summaries, ai_replies, tags, boundaries, sender_signatures, …) |
| **email_cache.db** | `data/email_cache.db` | MCP email-server AI summary cache |
| **ChromaDB** | `chromadb:8000` / `localhost:8100` | `odysseus_memories` (active), `odysseus_rag` (disabled) |
| **skills/** | `data/skills/<cat>/<slug>/SKILL.md` + `_usage.json` | Agent skills |
| **deep_research/** | `data/deep_research/{sid}.json` | Research run results |
| **uploads/** | `data/uploads/YYYY/MM/DD/{uuid}{ext}` + `uploads.json` | User uploads (`.vision/`, `.thumbs/` sidecars) |
| **generated_images/** | `data/generated_images/` | AI-generated images (served by `app.py`) |
| **vault.json** | `data/vault.json` | Bitwarden `BW_SESSION` (⚠️ plaintext, chmod 0o600 best-effort) |
| **bg_jobs/** | `data/bg_jobs/<id>.{sh,cmd.sh,log,exit}` + `bg_jobs.json` | Detached bash jobs |
| **.app_key / .key** | `data/` | Fernet keys (secret_storage / api_key_manager) |
| **ssh/**, **huggingface/**, **fastembed_cache/**, **tts_cache/**, **personal_docs/**, **rag/**, **memory_vectors/**, **chroma/** | `data/` | Cookbook SSH key, HF cache, ONNX models, TTS cache, personal docs, (legacy FAISS dirs) |

All `data/` is gitignored. JSON config files are written via `core/atomic_io.atomic_write_json` (temp+fsync+`os.replace`; ⚠️ not truly atomic on Windows/NTFS). The SQLite DB is **not** written via atomic_io.

---

## SQLite schema (24 tables)

> `+ts` = `TimestampMixin` adds `created_at`, `updated_at` (DateTime, NOT NULL, default `utcnow`). Most PKs are String UUIDs. `owner` (String, NULL) = username; NULL = legacy/shared.

### `sessions` (Session)
`id`(PK), `name`, `endpoint_url`, `model` (all NOT NULL), `owner`, `rag`(bool F), `archived`(bool F), `folder`, `headers`(JSON `{}`), `last_accessed`(now), `last_message_at`, `is_important`(bool F), `message_count`(int 0), `total_input_tokens`/`total_output_tokens`(int 0), `mode`(agent/chat/research), `crew_member_id`(soft FK), +ts. **Rel:** messages (cascade delete-orphan), documents, gallery_images, scheduled_tasks, crew_member. **Idx:** active(archived,last_accessed), search(name,archived), owner, last_message_at.

### `chat_messages` (ChatMessage)
`id`(PK), `session_id`(FK→sessions CASCADE), `role`(user/assistant/system), `content`(Text), `meta_data`(Text, col alias `metadata`; JSON: model/thinking/sources/tool_events/metrics), `timestamp`(utcnow). **Idx:** (session_id, timestamp).

### `documents` (Document)
`id`, `session_id`(FK SET NULL), `title`("Untitled"), `language`, `current_content`(Text ""), `version_count`(1), `is_active`(T), `archived`(F), `owner`, `tidy_verdict`, `source_email_{uid,folder,account_id,message_id}` (provenance; message_id indexed), +ts. **Rel:** versions (cascade, ordered). **Idx:** source_email_message_id, owner.

### `document_versions` (DocumentVersion)
`id`, `document_id`(FK CASCADE), `version_number`, `content`(Text), `summary`, `source`("ai"/"user"), `created_at`.

### `gallery_albums` (GalleryAlbum)
`id`, `name`, `description`(""), `cover_id`(soft FK), `owner`, +ts.

### `gallery_images` (GalleryImage)
`id`, `filename`(UNIQUE), `prompt`(""), `model`, `size`, `quality`, `tags`/`ai_tags`, `session_id`(FK SET NULL), `album_id`(FK SET NULL), `owner`, `is_active`(T), `favorite`(F), `file_hash`(SHA-256), `taken_at`(EXIF), `camera_make`/`camera_model`, `gps_lat`/`gps_lng`(str), `width`/`height`/`file_size`, +ts. **Idx:** tags, model, active, owner, file_hash.

### `email_accounts` (EmailAccount)
`id`, `owner`, `name`, `is_default`(F), `enabled`(T), `imap_host`/`imap_port`(993)/`imap_user`/`imap_password`(Fernet at rest), `imap_starttls`(T), `smtp_host`/`smtp_port`(465)/`smtp_user`/`smtp_password`(Fernet), `from_address`, +ts. **Idx:** (owner, is_default).

### `model_endpoints` (ModelEndpoint)
`id`, `name`, `base_url`, `api_key`(**EncryptedText**), `is_enabled`(T), `hidden_models`(JSON), `cached_models`(JSON), `model_type`("llm"/"image"), `supports_tools`(NULL=unknown), `owner`, +ts.

### `mcp_servers` (McpServer)
`id`, `name`, `transport`("stdio"/"sse"), `command`, `args`(JSON), `env`(JSON ⚠️ plaintext, incl OAuth), `url`, `is_enabled`(T), `oauth_config`(JSON), `disabled_tools`(JSON), +ts.

### `comparisons` (Comparison)
`id`, `session_id`, `owner`, `prompt`, `model_a`/`model_b`, `endpoint_a`/`endpoint_b`, `response_a`/`response_b`, `metrics_a`/`metrics_b`(JSON), `winner`(a/b/tie), `is_blind`(T), `blind_mapping`(JSON), `voted_at`, +ts. **Idx:** voted_at, owner.

### `signatures` (Signature)
`id`, `owner`, `name`("Signature"), `data_png`(**EncryptedText**), `width`/`height`, `svg`(**EncryptedText**), +ts. *(No ORM model registered — `odysseus-signature` CLI uses raw SQL.)*

### `api_tokens` (ApiToken)
`id`, `owner`, `name`, `token_hash`(bcrypt), `token_prefix`(8-char cache bucket), `scopes`("chat"), `is_active`(T), `last_used_at`, +ts.

### `webhooks` (Webhook)
`id`, `name`, `url`, `secret`(HMAC), `events`(CSV), `is_active`(T), `last_triggered_at`, `last_status_code`, `last_error`, +ts.

### `user_tools` (UserTool)
`id`, `name`, `description`, `icon`, `html_content`(mini-app HTML), `scope`("global"/session_id), `session_id`(FK SET NULL), `owner`, `is_pinned`(F), `is_active`(T), `version`(1), `author`("ai"), +ts. **Rel:** data_entries.

### `user_tool_data` (UserToolData)
`id`(int autoinc), `tool_id`(FK CASCADE), `key`, `value`(Text), `created_at`/`updated_at`. **Idx:** UNIQUE(tool_id, key).

### `crew_members` (CrewMember)
`id`, `owner`, `name`, `avatar`, `user_name`, `personality`(Text system prompt), `model`, `endpoint_url`, `greeting`, `enabled_tools`(JSON/"all"), `session_id`(FK SET NULL), `is_active`(T), `sort_order`(0), `is_default_assistant`(F), `timezone`(IANA), +ts.

### `scheduled_tasks` (ScheduledTask)
`id`, `owner`, `name`("Untitled Task"), `prompt`, `task_type`("llm"/"action"), `action`, `schedule`(once/daily/weekly/monthly), `scheduled_time`("HH:MM" UTC), `scheduled_day`, `scheduled_date`, `trigger_type`("schedule"/"event"), `trigger_event`, `trigger_count`, `trigger_counter`(0), `next_run`(idx), `last_run`, `status`("active"/"paused"/"completed"), `output_target`("session"), `session_id`(FK SET NULL), `model`, `endpoint_url`, `run_count`(0), `cron_expression`, `then_task_id`(self-FK), `webhook_token`(UNIQUE), `crew_member_id`(soft FK), `character_id`(⚠️ orphan), `max_steps`, `email_results`(T), `notifications_enabled`(T), +ts. **Idx:** due(status,next_run), event(trigger_type,trigger_event,status), webhook(token) UNIQUE.

### `task_runs` (TaskRun)
`id`, `task_id`(FK CASCADE), `started_at`(utcnow), `finished_at`, `status`("running"/"success"/"error"), `result`(Text), `error`(Text), `tokens_used`, `steps`(JSON tool-call log), `model`. **Idx:** (task_id, started_at).

### `editor_drafts` (EditorDraft)
`id`, `owner`, `name`("Untitled"), `source_image_id`(soft FK), `width`/`height`, `payload`(Text — full layer-state JSON w/ base64 PNGs), `thumbnail`(data URL), `is_active`(T), +ts. **Idx:** (owner, is_active, updated_at).

### `memories` (Memory)
`id`, `text`(Text), `category`("fact"), `source`("user"), `owner`, `session_id`(FK SET NULL), `timestamp`(**Integer** epoch). **Idx:** lookup(category,timestamp), session, owner.

### `notes` (Note)
`id`, `owner`, `title`(""), `content`(Text), `items`(JSON `[{text,done}]`), `note_type`("note"/"checklist"), `color`, `label`, `pinned`(F), `archived`(F), `due_date`, `source`("user"/"agent"), `session_id`(soft FK), `sort_order`(0), `image_url`, `repeat`("none"/daily/weekly/monthly/yearly), `ai_classification`(JSON), `ai_content_hash`, `agent_session_id`, +ts.

### `calendars` (CalendarCal)
`id`, `owner`, `name`, `color`("#5b8abf"), `source`("local"/"timetree"/"caldav"), +ts. **Rel:** events (cascade).

### `calendar_events` (CalendarEvent)
`uid`(PK), `calendar_id`(FK), `summary`(""), `description`(""), `location`(""), `dtstart`(idx)/`dtend`, `all_day`(F), `is_utc`(F), `rrule`(""), `color`, `status`("confirmed"/"cancelled"), `importance`(low/normal/high/critical), `event_type`(work/personal/…), `last_pinged`, +ts.

### `integrations` (Integration)
`id`, `owner`, `name`, `type`("email"/"rss"/"webhook"), `config`(JSON), `enabled`(T), +ts.

---

## Persistence patterns
- **Engine:** `create_engine(DATABASE_URL, check_same_thread=False)` + `sessionmaker`; SQLite default `StaticPool`. `get_db()` (FastAPI dep) and `get_db_session()` (context manager) in `core/database.py`.
- **Migrations:** **no Alembic** — `init_db()` runs ~25 bespoke functions at module import (`PRAGMA table_info`-guarded `ALTER TABLE`; one full table rebuild; 3 Fernet-encryption migrations; `_migrate_assign_legacy_owner` reassigns NULL-owner rows to first admin on **every boot**).
- **Encryption:** `EncryptedText` TypeDecorator (Fernet via `src/secret_storage`, `enc:` prefix) on `ModelEndpoint.api_key`, `Signature.data_png/svg`. Email passwords use plain columns encrypted by migration. ⚠️ Search API keys + CardDAV password stored **plaintext** in settings; TOTP secrets/backup codes + vault session plaintext in JSON.
- **Soft FKs:** `notes.session_id`, `sessions.crew_member_id`, `comparisons.session_id`, `*.source_image_id` have no DB constraint (app-enforced).

---

## Security & privilege model (summary)
- **Auth:** `data/auth.json` users (bcrypt) + `data/sessions.json` tokens (7-day, orphan-guarded). API tokens `ody_*` (bcrypt + prefix cache). TOTP + 8 backup codes. Globals: `AUTH_ENABLED=false` disables all auth; `LOCALHOST_BYPASS=true` skips auth for loopback (sets no user).
- **Privileges** (per-user in auth.json): `can_use_{agent,browser,bash,documents,research}`, `can_generate_images`, `can_manage_memory`, `max_messages_per_day`(0=∞), `allowed_models`([]=all). Admins → all-true. ⚠️ `require_privilege` **fails open** on unknown keys.
- **Tool gating** (`src/tool_security.py`): `NON_ADMIN_BLOCKED_TOOLS` (bash/python/read/write_file, manage_*, email, vault, model serve, …) + all `mcp__*` blocked for non-admins. Single-user (unconfigured) = admin.
- **Internal-tool token:** per-process `INTERNAL_TOOL_TOKEN`; loopback + `X-Odysseus-Internal-Token` bypasses auth and may impersonate via `X-Odysseus-Owner` (how agent tools call back).
- **Defenses verified by tests** ([16](16-tests.md)): null-owner 404 gating, SSRF (URL+DNS), IMAP injection escaping, path-traversal `Path.name`, prompt-injection (untrusted = `role:user`), at-rest Fernet.
- **Known sharp edges:** several unauthenticated routes ([10](10-routes-http-api.md)); arbitrary shell via `bash`/`ssh_command`/scheduler (admin/owner-scoped); MCP servers bypass middleware; `attachment-as-doc` destructive bug; backup-import settings injection; Windows `pty`/`fcntl` import break.

---

## Cross-cutting conventions
- **`src/` vs `core/` duplication** — `core/database.py` is canonical; `src/database.py` is a re-export shim. `core/constants.py` (`APP_VERSION=0.9.1`, used by app) vs `src/constants.py` (`1.0.0`) diverge. `exceptions.py` duplicated. See [05](05-src-foundation.md).
- **`src/` vs `services/` duplication** — chat pipeline uses `src.*`; routes use `services.*`; separate search caches/analytics; identical Chroma collection. Skills/hwfit/stt/tts unique to services. See [11](11-services-layer.md).
- **RAG disabled** at runtime (memory vectors active). See [08](08-memory-rag-search.md).
- **404-not-403** for cross-owner access; **`filter(False)`** for anonymous owner filters.
- **Naming:** `setup_*_routes()` factories; `do_*` agent tools; `_*` private; `mcp__{server}__{tool}` namespacing; `ody_*` tokens; `enc:` encrypted prefix.

---

## Glossary
- **Agent loop** — multi-round streaming LLM+tool loop (`stream_agent_loop`).
- **Cookbook** — model download/serve UI built on `services/hwfit` (llmfit).
- **Crew member** — an assistant persona (system prompt + model + tools).
- **Detached run** — agent run that survives client disconnect (`agent_runs`).
- **Deep Research** — multi-step iterative research (Tongyi-adapted).
- **Internal-tool token** — loopback bypass for agent→HTTP calls.
- **Skill** — `SKILL.md` reusable procedure injected into the agent prompt.
- **Untrusted context** — retrieved/web/memory content wrapped as `role:user` with anti-injection headers.

## Cross-references
Schema code: [04](04-core-layer.md). Settings keys: [05](05-src-foundation.md). Infra/env/data dirs: [02](02-infrastructure-and-deployment.md). Security tests: [16](16-tests.md). Overview: [01](01-overview-and-architecture.md).
