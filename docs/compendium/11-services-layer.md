# 11 — Services Layer (`services/`)

> The `services/` package: the Skills system (unique), hardware-fit/Cookbook scoring, STT/TTS, and **duplicate copies** of memory/search/research/youtube that routes use while the chat pipeline uses the `src/` originals.

**Files covered:** `services/memory/*` (memory, memory_extractor, memory_vector, skills, skill_extractor, skill_format, service), `services/search/*` (core, providers, query, ranking, content, cache, analytics), `services/hwfit/*` (hardware, fit, models, image_models, data/hf_models.json), `services/docs/service.py`, `services/research/*`, `services/shell/service.py`, `services/stt/stt_service.py`, `services/tts/tts_service.py`, `services/youtube/youtube_handler.py`, `services/faces/`.

---

## The `src/` vs `services/` split (read this first)

Many files exist in **both** `src/` and `services/`. The rule:
- **Chat/agent pipeline & app init** use `src.*` (`src/memory.py`, `src/memory_vector.py`, `src/search/*`, `src/research_handler.py`, `src/youtube_handler.py`).
- **Route handlers** import `services.*` (`services.memory.MemoryManager`, `services.memory.skills`, `services.search`, `services.memory.memory_extractor`).
- **Skills** (`services/memory/skills.py`, `skill_extractor.py`, `skill_format.py`) and **hwfit**, **stt**, **tts** are **unique to `services/`** (no `src/` twin) — these are the *real* home.

| File | Relationship to `src/` |
|---|---|
| `services/memory/memory.py` | **Divergent** — lacks `increment_uses`, adds `claim_ownerless` |
| `services/memory/memory_vector.py` | **Byte-identical** to `src/memory_vector.py` (same Chroma collection `odysseus_memories`) |
| `services/search/{query,ranking,cache,analytics}.py` | **Byte-identical** to `src/` |
| `services/search/{core,providers,content}.py` | **Divergent** (comments, SSRF checks; `src` adds `og_image`) |
| `services/research/research_handler.py` | **Stale partial copy** (463 vs 801 lines, missing 11 methods); app uses `src/` |
| `services/youtube/youtube_handler.py` | **Byte-identical** to `src/youtube_handler.py` |
| `services/memory/skills*.py`, `services/hwfit/*`, `stt`, `tts` | **Unique** |

⚠️ **Separate cache/analytics directories:** `services/search` writes `services/cache/` + `services/search_analytics.json`; `src/search` writes `src/cache/` + `src/search_analytics.json`. The admin search-stats endpoint (services) does NOT reflect chat-pipeline queries (src).

⚠️ **Dead service facades:** `services/memory/service.py` (`MemoryService`) and `services/search/service.py` (`SearchService`) and `services/research/service.py` call **non-existent methods** / wrong signatures → would raise at runtime. They are never imported by any route. `services/docs/service.py` and `services/shell/service.py` are fully implemented but **never wired**. `services/faces/` is an **empty stub**.

---

## Memory & extraction

### `services/memory/memory.py`
`MemoryManager` (divergent copy). The live instance is actually built from `src.memory` by `app_initializer` and passed into routes; the route-side `services.memory.MemoryManager` import is used mostly for type/signature. CRUD over `data/memory.json`, Jaccard relevance, owner filter. Adds `claim_ownerless()` (`:130`).

### `services/memory/memory_extractor.py` (unique)
- `extract_and_store(session, …)` (`:225`) — every-4th-pair LLM extraction (≤2 durable facts, JSON), vector dedup (`find_similar` 0.72) + exact + Jaccard 0.6 dedup, auto-pin identity, fires `memory_added`. `EXTRACT_SYSTEM_PROMPT` (`:65`).
- `audit_memories(…)` (`:364`) — consolidation: fingerprint skip-if-unchanged (`data/memory_tidy_state.json`), `max_tokens=16384`, 3-strategy JSON parse, **50% over-deletion safety net**, rebuilds vector index. `AUDIT_SYSTEM_PROMPT` conservative (`:85`).
- Module global `_extractions_since_audit` is **process-global** (audit threshold 5 fires for whoever crosses it).

### `services/memory/memory_vector.py`
Identical to [08](08-memory-rag-search.md)'s `src/memory_vector.py`. Imports `src.chroma_client`/`src.embeddings` at runtime.

---

## Skills system (unique to services/)

On-disk: `data/skills/<category>/<slug>/SKILL.md` + sidecar `data/skills/_usage.json` (usage counters kept out of SKILL.md to avoid churn). Legacy `data/skills.json` read-only.

### `services/memory/skill_format.py`
`Skill` dataclass (`:319`) + minimal YAML parser (no PyYAML). SKILL.md schema:

| Field | Default | Notes |
|---|---|---|
| `name`(slug), `description`, `version`(1.0.0), `category`(general) | — | |
| `tags`, `platforms`, `requires_toolsets`, `fallback_for_toolsets` | `[]` | gate `index_for()` |
| `status` | `draft` | `draft`/`published` |
| `confidence`(0.8), `source`(learned), `teacher_model`, `owner`, `created` | — | |
Body `##` sections: When to Use / Procedure / Pitfalls / Verification → `body_extra`. `from_markdown`/`to_markdown` (`:402`/`:431`); back-compat aliases `title/problem/solution/steps`. `slugify` (`:65`).

### `services/memory/skills.py`
`SkillsManager` (`:65`): CRUD with creation-time Jaccard dedup (0.82), owner-scoped `load(owner)`, `index_for()` (system-prompt index; gates on status/platform/toolsets; **teacher-escalation skills bypass publish gate** to appear next turn, `:516`), `get_relevant_skills` (Jaccard + tag/desc boosts, confidence/use bumps, `:553`), `record_use`, `set_audit`/`set_necessity` (sidecar), `backfill_owner`. Dir-rename on name/category change.

### `services/memory/skill_extractor.py`
`maybe_extract_skill(session, …, round_count, tool_count, owner)` (`:51`) — auto-extracts a reusable procedure when an agent run used ≥2 rounds OR ≥2 tool calls; strips `<think>`; writes via `skills_manager.add_skill` (draft). ⚠️ dup-check by `title.lower()` may miss new-schema names.

---

## Web search (services copy)
Same behavior as [08](08-memory-rag-search.md): SearXNG (4-variant retry) + Brave/DDG/Google PSE/Tavily/Serper, fallback chain, ranking, SSRF-guarded content fetch, disk cache. `services/search/content.py` **lacks the `og_image` field** the `src` version extracts. Used by `routes/search_routes.py`.

---

## Cookbook hardware-fit (deep)

### `services/hwfit/hardware.py`
`detect_system(host, ssh_port, platform, fresh)` (`:366`) — local or SSH probe, 30-min per-host cache. NVIDIA via `nvidia-smi` (3-tier PATH fallback, `:71`), AMD via sysfs `mem_info_vram_total` (`:132`), Windows via one PowerShell CIM round-trip (`:287`, can't detect mixed GPUs). `_group_gpus` builds homogeneous pools for tensor-parallel (`:40`). ⚠️ Module-level globals (`_remote_host`,…) not thread-safe; SSH uses `StrictHostKeyChecking=no`, default key only.

### `services/hwfit/fit.py`
`rank_models(system, use_case, …)` (`:368`) → per-model `analyze_model` (`:212`): VRAM budget (GGUF→single-GPU; prequant→all GPUs), quant cascade down `QUANT_HIERARCHY`, 4 sub-scores (quality/speed/fit/context) weighted by `USE_CASE_WEIGHTS`. `_estimate_speed` = bandwidth/size heuristic (`GPU_BANDWIDTH` table 60+ SKUs, `:9`). `too_tight` models returned (rendered red) not dropped.

### `services/hwfit/models.py` + `image_models.py`
`get_models()` loads/caches `hf_models.json` (`:164`); `params_b`, `estimate_memory_gb` (KV cache scales with active params for MoE), `best_quant_for_budget`, `infer_use_case`; quant tables `QUANT_{BPP,SPEED_MULT,QUALITY_PENALTY}`. `image_models.py` = hardcoded registry of 15 diffusion models + `rank_image_models` (single-GPU VRAM, BF16→FP8→Q4). ⚠️ `_models_cache` no invalidation (restart to reload catalog).

### `services/hwfit/data/hf_models.json`
**898 models**. Fields: name, provider, parameter_count, parameters_raw, min/recommended_ram_gb, min_vram_gb, quantization, context_length, use_case, capabilities, pipeline_tag, architecture, hf_downloads/likes, release_date; MoE adds `is_moe`/`active_parameters`/`gguf_sources`. Quant distribution: Q4_K_M 494, AWQ-4bit 237, AWQ-8bit 116, FP8 22, …. 199 MoE, 104 with gguf_sources. Maintained by `scripts/add_hwfit_models.py` ([15](15-scripts-and-tooling.md)).

Consumed by `routes/hwfit_routes.py` ([10](10-routes-http-api.md)); Cookbook UI calls those HTTP endpoints.

---

## STT / TTS / YouTube / Docs / Shell / Research

- **`services/stt/stt_service.py`** — `get_stt_service()` singleton; providers `disabled`/`browser`(client-side)/`local`(faster-whisper, CUDA/int8)/`endpoint:<id>` (`/audio/transcriptions`). Reads settings fresh per call.
- **`services/tts/tts_service.py`** — `get_tts_service()`; `local` Kokoro-82M (CUDA-only) / `endpoint:<id>` (`/audio/speech`) / browser. SHA-256 disk cache `data/tts_cache/`. ⚠️ Header comment says `# src/tts_service.py` (wrong path); stats count only `.wav`.
- **`services/youtube/youtube_handler.py`** — byte-identical to `src` copy. `app.py` calls `init_youtube()` on the **services** copy; the `src` copy (used by chat) has its own uninitialized global ⚠️ (transcripts may be off unless that copy is initialized).
- **`services/docs/service.py`** — `DocsService` over `RAGManager` (RAG disabled) — **unused** by routes.
- **`services/research/research_handler.py`** — stale partial copy; app uses `src/research_handler.py` ([09](09-feature-modules-src.md)). `services/research/service.py` calls it with wrong assumptions — dead.
- **`services/shell/service.py`** — full `ShellService` (execute/stream) — **never wired** (shell routes exec subprocesses directly).
- **`services/faces/`** — empty stub ("Face detection + embedding service" docstring only).

---

## Cross-references
- Routes → `services.memory` (memory/skills), `services.search`, `services.hwfit`, `services.stt/tts` ([10](10-routes-http-api.md)). Chat pipeline → `src.*` equivalents ([06](06-llm-and-chat-pipeline.md), [08](08-memory-rag-search.md), [09](09-feature-modules-src.md)). Skills consumed by `agent_loop`, `tool_implementations`, `builtin_actions` ([07](07-agent-and-tools.md)). MCP `memory_server`/`rag_server` import `src.*` directly ([12](12-mcp-servers.md)).

## Oddities / risks
1. **src/services duplication** — bug fixes must be applied twice; separate caches/analytics; identical Chroma collection shared.
2. **Dead facades** (`*/service.py` in memory/search/research) call non-existent methods.
3. **YouTube double-init** — only the services copy is initialized at startup.
4. **hwfit globals not thread-safe**; catalog cache needs restart.
5. **Skills `index_for` teacher-bypass** of the publish gate (intended, but means unvetted skills appear immediately).
6. **Process-global audit counter** in memory_extractor.
