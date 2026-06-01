# 15 — Scripts & Tooling (`scripts/`)

> The operational layer alongside the web app: a 20-command `odysseus` CLI, shell completions, a standalone diffusion server, demo-email seeding, and one-shot migration/maintenance scripts.

**Files covered:** `scripts/_lib/{cli,__init__}.py`, `scripts/odysseus` + 19 `odysseus-*` wrappers, `scripts/_completion/{odysseus.bash,odysseus.zsh}`, `scripts/diffusion_server.py`, `scripts/hf_download.py`, `scripts/add_hwfit_models.py`, `scripts/claim_ownerless.py`, `scripts/update_database.py`, `scripts/migrate_faiss_to_chroma.py`, `scripts/fix_paths.py`, `scripts/index_documents.py`, `scripts/encode_previews.sh`, `scripts/demo_email/*`.

---

## Overview
`scripts/` provides: (1) a git-style `odysseus` CLI dispatching to 19 `odysseus-*` sub-tools that talk to the same SQLite DB / JSON files / service classes **directly (no HTTP)**; (2) bash/zsh tab-completion auto-discovering subcommands from `--help`; (3) `diffusion_server.py`, a standalone OpenAI-images-API server launched by Cookbook serve; (4) `demo_email/` for staged demos; (5) one-shot migrations and the `hf_download.py` pipe-friendly downloader.

---

## The `odysseus` CLI

**`scripts/_lib/cli.py`** — shared scaffolding: `REPO_ROOT` (climbs to repo, injects `sys.path` so `from core.database import …` works regardless of CWD, `:43`), `quiet_logs` (force WARNING, `:48`), `emit` (JSON to stdout, auto-pretty on TTY, `default=str`, `:61`), `fail` (stderr + exit, `:75`), `common_parser` (`--pretty`/`--version`, `:84`), `run` (dispatch + error handling, `:99`). Version hardcoded `"0.1.0"`.

**`scripts/odysseus`** — umbrella dispatcher: `_list_subcommands` scans for `odysseus-*` siblings (`:33`), `os.execv`s into them (prefers `venv/bin/python`, `:125`); `odysseus help <name>` uses subprocess.

**The 19 `odysseus-*` wrappers** (each a self-contained Python CLI importing `core.database`/`routes.*`/`services.*`, JSON output):

| Command | Backing store | Summary |
|---|---|---|
| `odysseus-backup` | `data/` + tar.gz | Snapshot/restore (sqlite `.backup()`, path-traversal guarded restore) |
| `odysseus-calendar` | `CalendarCal`/`CalendarEvent` | Event CRUD |
| `odysseus-contacts` | CardDAV (route helper) | Contacts list/search/add |
| `odysseus-cookbook` | `cookbook_state.json` + tmux | Download/serve/GPU mgmt (mirrors `TMUX_LOG_DIR`) |
| `odysseus-docs` | `Document`/`DocumentVersion` | Doc CRUD + version export |
| `odysseus-gallery` | `GalleryImage`/`GalleryAlbum` | Photo read-mostly + soft-delete |
| `odysseus-logs` | `logs/` + `/tmp/odysseus-tmux/` | Unified log viewer (`tail -f` via execvp) |
| `odysseus-mail` | IMAP/SMTP + `EmailAccount` | Email CRUD + poll-scheduled/summary (cron-safe) |
| `odysseus-mcp` | `McpServer` | MCP config (env redacted unless `--reveal`) |
| `odysseus-memory` | `data/memory.json` | Memory CRUD |
| `odysseus-notes` | `Note` | Notes CRUD |
| `odysseus-personal` | `PersonalDocsManager` | Personal RAG dirs |
| `odysseus-preset` | `data/presets.json` | Preset CRUD (no app import) |
| `odysseus-research` | `data/deep_research/*.json` | Research inspection |
| `odysseus-sessions` | `Session` | Session mgmt (hard-delete needs `--yes`) |
| `odysseus-signature` | `signatures` (raw SQL) | Signature PNG export (no ORM model) |
| `odysseus-skills` | `data/skills/<cat>/<name>/` | Skill mgmt (rmtree delete) |
| `odysseus-tasks` | `ScheduledTask`/`TaskRun` | Task pause/resume/inspect (webhook token masked) |
| `odysseus-theme` | `user_prefs.json` + `theme.js` | Per-user theme (Node subprocess to read presets) |
| `odysseus-webhook` | `ScheduledTask.webhook_token` | Webhook token lifecycle |

**Completions** (`_completion/odysseus.{bash,zsh}`) — parse each tool's `--help` argparse `{cmd1,cmd2}` token for two-level completion.

⚠️ Most wrappers redefine `quiet_logs`/`emit`/`fail` locally (shadowing the `_lib/cli` imports) — a maintenance hazard. Network-touching: only `odysseus-mail` (IMAP/SMTP), `odysseus-contacts` (CardDAV). `odysseus-mail` uses deprecated `datetime.utcnow()`.

---

## The diffusion server (`scripts/diffusion_server.py`)
Standalone FastAPI/uvicorn image-gen server (separate from the app), launched via `odysseus-cookbook serve … --cmd 'python scripts/diffusion_server.py --model … --port 8006'`. OpenAI-compatible `/v1/images/generations`, `/v1/models`, `/health` + custom `/v1/images/{inpaint,harmonize}`. Auto-detects pipeline from `model_index.json` (SD/Flux/SDXL), LoRA support, CPU-offload cascade, meta-tensor fix (`_fix_meta_tensors`), VAE fp32 upcast (SDXL grey-output bug), Reinhard color-transfer harmonize (pure numpy). xformers deliberately disabled at startup.

---

## Migrations & maintenance (mostly one-shot/legacy)
- **`hf_download.py`** — pipe-friendly HF downloader; monkeypatches tqdm → `FILE [bar] pct%` lines for tmux tailing; `snapshot_download` + `hf_transfer`. **Active** (Cookbook download backend).
- **`add_hwfit_models.py`** — bulk-add quantized models to `hf_models.json` (author scan `cyankiwi` + explicit repos; regex param parsing; `.bak` backup). Maintenance.
- **`claim_ownerless.py`** — assign ownerless data to a user post-multi-user-migration. ⚠️ references legacy `data/skills.json` (now directory-based); Document update is a no-op.
- **`update_database.py`** — early SQLite migration (adds `last_accessed`/`is_important`/`message_count` to sessions). ⚠️ **two duplicate copies** of the function; imports `database` (old path, not `core.database`) — would fail on current installs.
- **`migrate_faiss_to_chroma.py`** — one-time FAISS→ChromaDB; needs live embedding endpoint.
- **`fix_paths.py`** — 2-line `fileinput` patch of `app.py` BASE_DIR (obsolete).
- **`index_documents.py`** — RAG indexer for `data/personal_docs/` (superseded by `odysseus-personal reload`).
- **`encode_previews.sh`** — ffmpeg VP9/MP4 landing-page clip encoder.

## Demo email (`scripts/demo_email/`)
- **`demo_account.py`** — creates/removes the `Demo` `EmailAccount` (Fernet-encrypted, SMTP→dead port 2525 anti-footgun).
- **`seed_demo_emails.py`** — seeds 8 hand-crafted fake emails (recruiter/invoice-PDF/ICS/urgent/spam/thread) into local Dovecot; pre-seeds an AI reply in `scheduled_emails.db` keyed by `LOOKUP_MSGID`; wipe guarded to `@odysseus.local`.
- **`manage.sh`** — orchestrates Dovecot user + demo account + seed (`setup`/`reseed`/`teardown`).

## Cross-references & oddities
- CLI talks directly to DB/files — same models as [04](04-core-layer.md)/[17](17-data-model-and-conventions.md); cookbook scripts mirror `routes/shell_routes.TMUX_LOG_DIR` ([10](10-routes-http-api.md)); diffusion server consumed by gallery editor ([14c](14c-frontend-image-editor-and-gallery.md)).
1. **`update_database.py` duplicated + stale import path.**
2. **`claim_ownerless.py` references obsolete skills.json.**
3. **Local shadowing** of `_lib/cli` helpers across wrappers.
4. **`odysseus-backup restore`** possible `UnboundLocalError` when `data/` absent.
5. **Hardcoded `/tmp/odysseus-tmux`** implicit contract with shell routes (Windows-incompatible).
6. **`migrate_faiss_to_chroma`/`index_documents`** use relative paths (must run from repo root).
