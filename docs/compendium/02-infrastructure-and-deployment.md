# 02 — Infrastructure & Deployment

> How Odysseus is packaged, deployed, configured, and what external services it depends on.

**Files covered:** `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `docker/entrypoint.sh`, `config/searxng/settings.yml`, `install-service.sh`, `odysseus-ui.service`, `.env.example`, `requirements.txt`, `requirements-optional.txt`, `pyproject.toml`, `package.json`, `package-lock.json`, `setup.py`, `.gitignore`, plus project-meta docs (`README.md`, `ROADMAP.md`, `SECURITY.md`, `ACKNOWLEDGMENTS.md`, `LICENSE`, `licenses/`).

---

## Overview

Odysseus is a FastAPI/Python app served by **uvicorn**, with a vanilla-JS frontend (no JS build step). The canonical deployment is **Docker Compose**, orchestrating four services:

| Service | Image | Purpose | Host port |
|---|---|---|---|
| `odysseus` | built from `Dockerfile` | the app | `7000` |
| `chromadb` | `chromadb/chroma:latest` | vector store (semantic memory) | `8100` → container `8000` |
| `searxng` | `searxng/searxng:latest` | meta web search | `127.0.0.1:8080` only |
| `ntfy` | `binwiederhier/ntfy` | self-hosted push notifications | `8091` → container `80` |

Two non-Docker paths exist: a **bare-metal** install driven by `setup.py` (creates `data/` tree, initializes SQLite, writes an initial admin password to `data/auth.json`) and a **systemd** unit (`odysseus-ui.service` + `install-service.sh`). Configuration is entirely `.env`-driven; Compose injects service-to-service hostnames (`chromadb`, `searxng`) as env overrides on top of the user's `.env`.

---

## Per-file breakdown

### `Dockerfile`
Single-stage build on `python:3.12-slim` (`Dockerfile:1`). Installs system packages (`Dockerfile:11-21`): `build-essential`, `cmake` (llama.cpp builds), `git`, `nodejs`/`npm` (for `npx`-launched Browser MCP server), `tmux` (Cookbook background downloads/serves), `openssh-client` (remote-server probing/key setup for Cookbook), `gosu` (privilege drop). Layer-cached `pip install -r requirements.txt` before `COPY . .` (`Dockerfile:26-29`). `EXPOSE 7000`; `ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]`; `CMD ["uvicorn","app:app","--host","0.0.0.0","--port","7000"]` (`Dockerfile:44-47`).
- **Gotchas:** no multi-stage build — dev tools (cmake, git) ship in the production image. `requirements-optional.txt` is intentionally **not** installed at build time.

### `docker-compose.yml`
- **odysseus** (`:7-30`): `build: .`, `7000:7000`, bind-mounts `./data:/app/data`, `./logs:/app/logs`, `./data/ssh:/app/.ssh`, `./data/huggingface:/app/.cache/huggingface`. Loads `.env`, then hard-wires `SEARXNG_INSTANCE=http://searxng:8080`, `CHROMADB_HOST=chromadb`, `CHROMADB_PORT=8000`, `PUID=${PUID:-1000}`, `PGID=${PGID:-1000}`. `depends_on`: searxng (healthy), chromadb (started). `restart: unless-stopped`.
- **chromadb** (`:38-46`): `8100:8000`, named volume `chromadb-data:/chroma/chroma`, `ANONYMIZED_TELEMETRY=FALSE`. **No healthcheck.**
- **searxng** (`:48-63`): bound to `127.0.0.1:8080:8080` (loopback only), bind-mounts `config/searxng/settings.yml`, healthcheck via Python `urllib` GET (interval 5s, 20 retries).
- **ntfy** (`:65-74`): `serve`, `8091:80`.
- Named volumes: `searxng-data`, `chromadb-data`, `ntfy-cache`.
- **Security note:** SearXNG is loopback-only, but ChromaDB (`:8100`) and ntfy (`:8091`) bind all interfaces — firewall the host or they may be LAN-reachable.

### `docker/entrypoint.sh`
Solves the root-owned-bind-mount problem. Reads `PUID`/`PGID` (default 1000) (`entrypoint.sh:14-15`), idempotently creates an `odysseus` user/group (`:20-25`), chowns only files **not** already owned by the target UID via `find ... -not -uid $PUID | xargs chown` (`:40-46`), then `exec gosu "$PUID:$PGID" "$@"` (`:52`) so signals reach uvicorn directly.

### `config/searxng/settings.yml`
Minimal overlay: `use_default_settings: true`; enables `formats: [html, json]` so the backend can query SearXNG's JSON API (`settings.yml:7-9`). **Risk:** a static `server.secret_key` is committed in plaintext (`settings.yml:4`) — shared across all clones; rotate for shared deployments.

### `install-service.sh` / `odysseus-ui.service`
Copies the unit to `/etc/systemd/system/`, `daemon-reload`, `enable`, `start` (`install-service.sh:16-20`). The unit is `Type=simple`, `Restart=always`, `EnvironmentFile=-.../.env` (non-fatal if missing). **Inconsistency:** the systemd `ExecStart` binds **port 8000** (`odysseus-ui.service:12`) while Docker/README use **7000**. Placeholder `YOURUSER` must be hand-edited.

### `.env.example` — full variable list
| Variable | Default | Meaning |
|---|---|---|
| `LLM_HOST` | `localhost` | Primary LLM server host |
| `LLM_HOSTS` | — | Comma-separated extra hosts for model discovery |
| `OPENAI_API_KEY` | — | OpenAI key (prefer adding providers in-app) |
| `RESEARCH_LLM_ENDPOINT` | — | Override LLM endpoint for research |
| `SEARXNG_INSTANCE` | `http://localhost:8080` | SearXNG URL (Compose → `http://searxng:8080`) |
| `DATABASE_URL` | `sqlite:///./data/app.db` | SQLAlchemy connection string |
| `AUTH_ENABLED` | `true` | Enable/disable auth |
| `LOCALHOST_BYPASS` | `false` | Skip auth for loopback (dev only) |
| `ODYSSEUS_ADMIN_PASSWORD` | — | Pre-seed admin password; else random token generated |
| `ALLOWED_ORIGINS` | — | CORS allowed origins |
| `CHROMADB_HOST` | `localhost` | ChromaDB host (Compose → `chromadb`) |
| `CHROMADB_PORT` | `8100` | ChromaDB port (Compose → `8000`) |
| `EMBEDDING_URL` | `http://{LLM_HOST}:11434/v1/embeddings` | OpenAI-compatible embeddings endpoint |
| `EMBEDDING_MODEL` | `all-minilm:l6-v2` | Embedding model name |
| `FASTEMBED_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Local ONNX fallback embedder |
| `FASTEMBED_CACHE_PATH` | `~/.cache/fastembed` | fastembed cache dir |
| `CLEANUP_INTERVAL_HOURS` | `24` | Periodic cleanup interval |
| `ODYSSEUS_INPROCESS_POLLERS` | `1` | In-process email pollers (0 to drive via cron) |
| `ODYSSEUS_INPROCESS_TASKS` | `1` | In-process scheduled-task runner (0 for external) |
| `ODYSSEUS_SCRIPT_HOST` | `localhost` | SSH host alias for `run_script` task action |

### `requirements.txt` (grouped)
Web: `fastapi`, `uvicorn`, `python-multipart`, `httpx`, `pydantic`, `pydantic-settings`. Config: `python-dotenv`. DB: `SQLAlchemy`. PDF/docs: `pypdf`. Scraping: `beautifulsoup4`, `charset-normalizer`. Numerics: `numpy`. Vector/RAG: `chromadb-client`, `fastembed`. Video: `youtube-transcript-api`. Render: `markdown`. Calendar: `icalendar`, `caldav`. Auth/crypto: `cryptography`, `bcrypt`, `pyotp`, `qrcode[pil]`. MCP: `mcp`. Scheduling: `croniter`. Testing: `pytest`, `pytest-asyncio` (ship in the prod image — minor bloat).

### `requirements-optional.txt`
`duckduckgo-search` (extra search provider) and **`PyMuPDF`** (AGPL-3.0 — enables PDF form-filling; documented AGPL network-clause risk at `requirements-optional.txt:12-17`). Not installed by default; features degrade gracefully.

### `pyproject.toml`
Only `[tool.pytest.ini_options]` (`testpaths=["tests"]`, `asyncio_mode="auto"`). **Not** a packaging manifest — no `[project]`/`[build-system]`.

### `package.json` / `package-lock.json`
`name: odysseus-ui`. Prod dep: `@anthropic-ai/sdk ^0.98.0`; dev dep: `@antithesishq/bombadil ^0.3.2` (fuzz/property testing). **No build/start/test scripts.** All transitive deps MIT/Unlicense.

### `setup.py`
Bare-metal first-run. Creates the full data tree (`setup.py:15-27`): `data/{uploads,personal_docs,personal_uploads,tts_cache,generated_images,deep_research,chroma,rag,memory_vectors}` + `logs/`. `init_database()` imports `core.database` and runs `Base.metadata.create_all()` (`:36-43`). `create_default_admin()` writes bcrypt-hashed creds to `data/auth.json`; password from `ODYSSEUS_ADMIN_PASSWORD` or a random `secrets.token_urlsafe(18)` **printed to stdout** (`:46-73`). `check_deps()` verifies importability + `tmux` on non-Windows.

### `.gitignore` / `.dockerignore`
Both exclude `.env`, `data/`, `logs/`, generated media, `node_modules/`, `.claude/`. `.gitignore` un-excludes demo media (`docs/*.jpg`) and `services/hwfit/data/hf_models.json`. `.dockerignore` additionally excludes `tests/` and `api/` from the image.

### Project-meta docs
- **README.md** — feature catalog + Docker/bare-metal quick-starts + topology + Cookbook SSH workflow.
- **ROADMAP.md** — candid help-wanted backlog (bug squashing, fresh-install smoke tests, integration audit, Cookbook reliability, CSS cleanup, dead-code pass).
- **SECURITY.md** — keep `AUTH_ENABLED=true`; HTTPS/reverse-proxy; protect `data/`/`.env`; admin-gate high-risk tools; rotate leaked keys; pre-push secret-scan checklist.
- **ACKNOWLEDGMENTS.md** — attributions: opencode (MIT, agent loop), llmfit (MIT, Cookbook), Tongyi DeepResearch (Apache-2.0); bundled SearXNG (AGPL-3.0)/ChromaDB (Apache-2.0)/ntfy; vendored `static/lib/` JS; fonts; Python deps.
- **LICENSE** — MIT, "© 2025 Odysseus Contributors". **licenses/** holds the three upstream texts (DeepResearch Apache-2.0, llmfit MIT, opencode MIT).

---

## Boot order & host-vs-Docker config

**Docker boot:** chromadb + searxng + ntfy start → searxng healthcheck passes → `odysseus` starts → `entrypoint.sh` fixes ownership → `gosu` execs uvicorn → FastAPI reads env for all service connections.

| Aspect | Docker | Bare-metal |
|---|---|---|
| App port | 7000 | 8000 (systemd unit) ⚠️ |
| SearXNG | `http://searxng:8080` | `http://localhost:8080` |
| ChromaDB | `chromadb:8000` | `localhost:8100` |
| ChromaDB storage | named volume | local `data/chroma/` |
| Data ownership | `gosu` PUID/PGID | systemd `User=` |

**`data/` layout** (bind-mounted, gitignored): `app.db` (SQLite), `auth.json`/`sessions.json` (credentials/tokens), `uploads/`, `personal_docs/`, `tts_cache/`, `generated_images/`, `deep_research/`, `chroma/` (bare-metal fallback), `rag/`, `memory_vectors/`, `ssh/` (Cookbook keypair), `huggingface/` (model cache). See [17-data-model-and-conventions](17-data-model-and-conventions.md).

---

## Cross-references
- App reads these env vars across `core/constants.py`, `src/constants.py`, `core/database.py` (`DATABASE_URL`), `app.py` (auth/CORS). See [04-core-layer](04-core-layer.md) and [05-src-foundation](05-src-foundation.md).
- ChromaDB/SearXNG/embeddings wiring is consumed by the memory/RAG/search layer — see [08-memory-rag-search](08-memory-rag-search.md).

## Oddities / risks
1. **Port 7000 (Docker/README) vs 8000 (systemd unit).**
2. **Hardcoded SearXNG `secret_key`** committed in the repo.
3. **ChromaDB has no healthcheck**; odysseus depends on it only as `service_started`.
4. **`CHROMADB_PORT` default 8100 in `.env.example`** but 8000 inside Compose (intended, but confusing).
5. **`setup.py` prints the admin password to stdout** → visible in `docker compose logs`.
6. **`tests/` and `api/` excluded from the image**, yet pytest ships in core requirements.
7. **`@anthropic-ai/sdk` is a prod npm dep with no scripts** — invocation path unclear (possibly `npx`-launched).
