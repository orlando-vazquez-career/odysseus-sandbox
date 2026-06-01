# 05 — `src/` Foundation & Cross-Cutting Layer

> Shared infrastructure consumed by every route, service, and background task: configuration, runtime settings, secret storage, rate limiting, the event bus, request models, LLM endpoint resolution, and identity/privilege helpers. Also the place where the `src/` ↔ `core/` duplication lives.

**Files covered:** `src/config.py`, `src/settings.py`, `src/constants.py`, `src/database.py`, `src/exceptions.py`, `src/secret_storage.py`, `src/rate_limiter.py`, `src/event_bus.py`, `src/request_models.py`, `src/endpoint_resolver.py`, `src/text_helpers.py`, `src/auth_helpers.py`, `src/model_context.py`.

---

## Overview

Two configuration surfaces coexist:
1. **Static `AppConfig`** (`config.py`) — pydantic-settings, env-driven, read-only, built once at import. *Used by relatively little code.*
2. **Runtime settings** (`settings.py`) — admin-mutable, persisted to `data/settings.json` + `data/features.json`, read on hot paths with a 2-second TTL cache. *This is the real config source for most subsystems.*

Plus: a Fernet at-rest encryption facility (`secret_storage.py`), an in-memory sliding-window rate limiter (`rate_limiter.py`), a DB-backed event→scheduled-task bridge (`event_bus.py`), shared Pydantic shapes (`request_models.py`), centralized LLM endpoint/URL/header/fallback resolution (`endpoint_resolver.py` + `model_context.py`), the canonical reasoning-token stripper (`text_helpers.py`), and FastAPI identity/privilege helpers (`auth_helpers.py`).

---

## Per-file breakdown

### `src/config.py`
Pydantic-settings classes: `DataConfig` (`DATA_` prefix — paths, `max_upload_size=10MB`, `allowed_extensions`, `chunk_size=1000`/`overlap=200`, `cleanup_days=30`), `LLMConfig` (`LLM_` — `default_host`, `max_context_messages=90`, `request_timeout=20`, `llm_max_tokens=4096`, `llm_temperature=0.3`), `SearchConfig` (`SEARCH_` — `searxng_instance` default `:8888`, counts, `serpapi/google` keys), `SecurityConfig` (`SECURITY_` — upload rate limits, `allowed_origins=["*"]`, `dangerous_extensions`). `AppConfig` composes them; `config = AppConfig()` at import (`:164`); `validate_config()` is a near-no-op that only calls `create_directories()`. ⚠️ `.py` is in BOTH `allowed_extensions` and `dangerous_extensions`; `validate_config` does no real validation; most code uses `src/constants.py`/`settings.py` instead.

### `src/settings.py`
Runtime settings store. `load_settings()` merges `data/settings.json` over `DEFAULT_SETTINGS`, 2s TTL cache (`:134`); `save_settings()` atomic-writes + invalidates (`:150`); `get_setting(key,default)` (`:157`); `get_user_setting(key,owner,default)` resolves per-user prefs for `_PER_USER_KEYS` (14 keys incl model routing) then global (`:178`); `load_features()`/`save_features()` for `data/features.json` (`:199`,`:215`). `DEFAULT_SETTINGS` (50+ keys, `:31`) groups: image/vision, TTS/STT, search providers+keys, research, **agent** (`agent_max_tool_calls`, `agent_input_token_budget`, `agent_stream_timeout_seconds`), task/utility/default model routing + fallback chains, teacher model, skills thresholds, reminders, email triage, UI keybinds. `DEFAULT_FEATURES` (7 flags, `:121`): `web_search`, `deep_research`, `memory`, `document_editor`, `rag`, `sensitive_filter`, `gallery`. ⚠️ Search API keys stored **plaintext** here (unlike endpoint keys, which are Fernet-encrypted).

### `src/constants.py`
Module constants + `os.getenv` values. ⚠️ Diverges from `core/constants.py`: `APP_VERSION="1.0.0"` (vs `0.9.1`), `SEARXNG_INSTANCE` default `:8888` (vs `:8080`). Evaluated once at import.

### `src/database.py`
Pure **re-export shim** — `from core.database import *` plus an explicit re-export list (`:3-37`). Lets `from src.database import X` keep working. ⚠️ Explicit list omits `Note`, `CalendarCal`, `CalendarEvent`, `Integration`, `GalleryAlbum`, `EditorDraft`, `EmailAccount` (they arrive via `*`, invisible to type-checkers).

### `src/exceptions.py`
Byte-for-byte duplicate of `core/exceptions.py` (see [04](04-core-layer.md)). Distinct class objects → cross-boundary `isinstance` mismatch risk.

### `src/secret_storage.py`
Fernet symmetric encryption. `encrypt`/`decrypt` are idempotent (`enc:` prefix sentinel); decrypt returns `""` on `InvalidToken` (graceful degrade). Key at `data/.app_key`, `chmod 0o600` (`:34`). Used by `EncryptedText` (`core/database.py:37`) on `ModelEndpoint.api_key`, `Signature.data_png`, `Signature.svg`. ⚠️ Email passwords use plain `String` columns encrypted via migration instead (inconsistent); `chmod` is a no-op on Windows; key rotation needs a restart (module singleton).

### `src/rate_limiter.py`
Thread-safe sliding-window limiter keyed by string (usually IP); `check(key)→bool` under `threading.Lock`; periodic stale-entry cleanup. ⚠️ Per-process only (per-worker limits multiply); a minor cleanup heuristic bug prunes by last timestamp only.

### `src/event_bus.py`
`fire_event(name, owner)` (sync/async-safe) → `_handle_event` increments `trigger_counter` on `ScheduledTask` rows with `trigger_type="event"` + matching `trigger_event`; fires `task_scheduler.run_task_now` at threshold (`:31`,`:72`). Ownerless events resolve to first admin from `auth.json` (`:44`, no cache → file I/O per event). ⚠️ Events lost if scheduler not yet wired; a dead-code guard (`if task.next_run > utcnow()` right after setting it to now). Publishers across many routes/handlers; subscribers are `scheduled_tasks` rows. See [09-feature-modules-src](09-feature-modules-src.md).

### `src/request_models.py`
Pydantic v2 shapes: `ChatRequest` (message ≤50000, `use_web/use_research/time_filter/preset_id`; invalid `time_filter` silently → None), `SessionCreateRequest`, `MemoryAddRequest` (unknown category coerced to `fact`), `MemoryUpdateRequest`, `PresetUpdateRequest` (temp 0–2, max_tokens 0–8192), `DirectoryRequest`, plus response models. ⚠️ Many routes define their own local models too.

### `src/endpoint_resolver.py`
Centralized LLM endpoint logic (consolidates 4+ old copies):
- `normalize_base(url)` strips known path suffixes (`:98`); `build_chat_url(base)` → `/v1/messages` (Anthropic) else `/chat/completions`, after Tailscale resolution (`:116`); `build_headers` → `x-api-key`+`anthropic-version` vs `Authorization: Bearer` (`:126`).
- `resolve_endpoint(setting_prefix, …)` reads `{prefix}_endpoint_id`/`{prefix}_model` from settings, queries `ModelEndpoint` with `owner_filter`, auto-picks first chat model; fallback chain `utility → default` (`:139`). `resolve_*_fallback_candidates()` build chat/utility/vision fallback lists from settings.
- `_resolve_tailscale_host` runs `tailscale status --json` on DNS failure, cached (never invalidated) (`:42`). ⚠️ Synchronous subscript on hot path if DNS fails; cache needs restart to refresh.

### `src/text_helpers.py`
Canonical reasoning-token stripper (replaced 6 duplicate copies). `strip_think(text, *, prose=False, prompt_echo=True)` (`:77`) handles `<think>`/`<thinking>` (nested/attributed/dangling/unclosed), Qwen "Thinking Process:", and prompt-echo prefixes; `strip_thinking` is the back-compat alias. ⚠️ `prose=True` is risky on user content; an unclosed `<think>` opener with `DOTALL` can discard a long response.

### `src/auth_helpers.py`
FastAPI identity/privilege helpers used by nearly all routes:
- `get_current_user(request)` reads `request.state.current_user` (`:7`).
- `require_user(request)` rejects unauthenticated but permits loopback in unconfigured/first-run mode (`:12`).
- `require_privilege(request, key)` → `require_user` then privilege check; **unknown keys default `True` (fail-open)** (`:35`).
- `owner_filter(query, model, user, include_shared=True)` adds `(owner==user) | (owner IS NULL)` (`:61`). ⚠️ `include_shared` exposes NULL-owner legacy rows to every user.

### `src/model_context.py`
Context-window lookup + token estimation. `get_context_length(url, model)` cache-first → llama.cpp `/slots` (local) → `/v1/models` → `KNOWN_CONTEXT_WINDOWS` (50+ models) → `DEFAULT_CONTEXT=128000` (`:165`). `estimate_tokens(messages)` ≈ `chars*0.3 + 4/msg` (`:269`). Tailscale `100.x` treated as local. ⚠️ `_context_cache` unbounded.

---

## The `src/` ↔ `core/` duplication (important)

| File | `src/` | `core/` | Verdict |
|---|---|---|---|
| `database.py` | re-export shim (38 ln) | **canonical** (~1777 ln) | core is source of truth |
| `constants.py` | `APP_VERSION=1.0.0`, SEARXNG `:8888` | `APP_VERSION=0.9.1`, SEARXNG `:8080` | **both live & divergent**; `app.py` uses core (reports `0.9.1`) |
| `exceptions.py` | 4 classes | identical 4 classes | core re-exported; `isinstance` mismatch risk |

This is the single most important "gotcha" for navigating the backend: **which constants/version you see depends on which module imported them.**

## Cross-references
- Consumed by virtually all of `src/`, `routes/`, `services/`. `endpoint_resolver`/`model_context` feed the chat & agent pipelines ([06](06-llm-and-chat-pipeline.md), [07](07-agent-and-tools.md)); `event_bus` feeds the scheduler ([09](09-feature-modules-src.md)); `secret_storage` underpins `EncryptedText` ([04](04-core-layer.md)).

## Oddities / risks
1. **`src`/`core` divergence** (version + SEARXNG defaults).
2. **`config.py` largely unused**; `validate_config` is a no-op; `.py` allowed *and* dangerous.
3. **Search API keys plaintext** in `settings.json`.
4. **`require_privilege` fails open** on unknown keys.
5. **Tailscale + context caches never invalidated.**
6. **`event_bus` dead-code guard** + ownerless `auth.json` read per event.
