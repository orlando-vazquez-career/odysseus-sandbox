# 08 — Memory, RAG, Embeddings & Web Search

> Two long-term memory tiers (JSON + vector), the **disabled** document-RAG subsystem, the embedding backend, and the modular web-search pipeline.

**Files covered:** `src/memory.py`, `src/memory_vector.py`, `src/embeddings.py`, `src/chroma_client.py`, `src/rag_manager.py`, `src/rag_singleton.py`, `src/rag_vector.py`, `src/search/{__init__,core,providers,query,ranking,content,cache,analytics}.py`. *(The parallel `services/memory/*` and `services/search/*` copies are covered in [11-services-layer](11-services-layer.md).)*

---

## Overview & the key runtime fact

Odysseus has **two independent long-term memory tiers**:
1. **`MemoryManager`** (`memory.py`) — flat JSON store `data/memory.json`, exact-dedup, owner filtering, Jaccard relevance. **Active.**
2. **`MemoryVectorStore`** (`memory_vector.py`) — ChromaDB collection `odysseus_memories`, semantic search. **Active** (initializes independently).

**Document RAG (`VectorRAG`/`RagManager`) is permanently DISABLED at runtime.** `app.py` hard-codes `rag_manager = None` / `rag_available = False`, and `rag_singleton.get_rag_manager()` unconditionally `return None` — citing a `chromadb 1.4.1` / `pydantic 2.12` incompatibility plus "0 directories ever indexed." So semantic *memory* works (ChromaDB collection `odysseus_memories`) while *document* RAG (collection `odysseus_rag`) does not. Personal-doc routes degrade to keyword-only.

Embeddings: HTTP OpenAI-compatible endpoint first (`EMBEDDING_URL`, default Ollama `all-minilm:l6-v2`, 384-dim), local fastembed/ONNX fallback (`sentence-transformers/all-MiniLM-L6-v2`). Web search: 6-provider pipeline (SearXNG, Brave, DuckDuckGo, Google PSE, Tavily, Serper) with fallback chain, caching, ranking, SSRF-guarded content fetching.

---

## Per-file breakdown

### `src/memory.py`
`MemoryManager` flat-file CRUD. `load_all`/`load(owner)` (`:107`,`:123`); `add_entry(text, source, category, owner)` (does NOT persist alone) (`:193`); `save` (atomic) (`:174`); `increment_uses(ids)` (post-injection counter) (`:210`); `find_duplicates` (exact, case-insensitive) (`:225`); `get_relevant_memories(query, …, threshold=0.05)` Jaccard + category boosts, identity always 0.9 (`:269`). Legacy `.txt` migration. ⚠️ `extract_memory_from_chat` is dead-code fallback (empty `elif` bodies).

### `src/memory_vector.py`
`MemoryVectorStore` over ChromaDB `odysseus_memories` (cosine HNSW). `add`/`remove`/`search(query,k=8)`/`find_similar(threshold=0.92)`/`rebuild` (`:65`-`:134`); `_embed` delegates to embedding client. `_healthy` guards all ops → silent degrade if Chroma down. **Active at runtime.** Byte-identical to `services/memory/memory_vector.py`.

### `src/embeddings.py`
`EmbeddingClient` (HTTP OpenAI `/v1/embeddings`, batches 64, 3s connect/10s read) (`:30`); `FastEmbedClient` (ONNX, `data/fastembed_cache/`) (`:93`); `get_embedding_client()` factory with process-level `_http_embed_down` latch (HTTP→fastembed, never retries HTTP until `reset_http_embed_state()`) (`:176`). `_load_persisted_endpoint` reads `data/embedding_endpoint.json` (admin-set). ⚠️ No dimension-mismatch detection — switching models silently corrupts collections.

### `src/chroma_client.py`
Singleton `get_chroma_client()` → `chromadb.HttpClient(CHROMADB_HOST:PORT)` with `heartbeat()` check; `reset_client()` (`:16`,`:45`). Shared by memory vectors and (disabled) RAG. Soft-optional import.

### `src/rag_manager.py`
`RAGManager` thin pass-through wrapper around `VectorRAG`. ⚠️ **Never instantiated at runtime** (only `scripts/index_documents.py` and `services/docs/`).

### `src/rag_singleton.py`
`get_rag_manager() → None` — the **kill switch** (`:15`). `_get_rag_manager_legacy()` (30s-throttled lazy init) kept "for easy re-enable." `routes/personal_routes.py` calls this → always `None`.

### `src/rag_vector.py`
Full `VectorRAG`: ChromaDB `odysseus_rag`, hybrid `0.7·vector + 0.3·keyword`, sentence-aware chunking (1000/200), directory indexing (txt/md/py/json/yaml/csv/html/css/js/pdf). ⚠️ **Never instantiated** (RAG disabled). Hash-based doc IDs `hash(text)%10^16` (non-deterministic across restarts).

### `src/search/__init__.py`
Re-exports `comprehensive_web_search`, `searxng_search_results`, `fetch_webpage_content`, `update_search_config`, `PROVIDER_INFO`, exceptions.

### `src/search/core.py`
`searxng_search_results(query,count,time_filter)` — disk cache → provider chain (2 attempts each) → rank → cache (`:115`). `comprehensive_web_search(...)` — search → rank → filter → parallel `ThreadPoolExecutor` fetch → structured output with `IMPORTANT INSTRUCTIONS` block + sources + key points + TL;DR (`:226`). `_build_provider_chain` = primary + `search_fallback_chain` setting or `["duckduckgo"]` (`:94`).

### `src/search/providers.py`
SearXNG (JSON API + HTML fallback; up to 4 retry variants: news→general engines→no-language→no-engines; `_GENERAL_ENGINES="bing,mojeek,presearch"`), Brave, DuckDuckGo (lib + HTML), Google PSE, Tavily, Serper. `PROVIDER_INFO` registry (`:20`). Keys from settings (`brave_api_key`, etc.) with legacy `search_api_key` fallback.

### `src/search/query.py`
`enhance_query` (site: extraction, conjunction split, entity `OR "X"` boosts, question-type keywords) (`:69`); `_cache_duration_for_query` (30min news / 24h else) (`:124`). ⚠️ Only Brave uses the enhanced form.

### `src/search/ranking.py`
`rank_search_results` = `2.0·title + 1.0·snippet + 1.5·domain + 1.0·recency + news_adj` (`:37`). Trusted domains hardcoded (AP/Reuters/BBC/CBC/CTV/Guardian/DW/government.se). Sports on non-sports queries −1.5.

### `src/search/content.py`
`fetch_webpage_content(url)` — 2h disk cache, **SSRF guard `_public_http_url`** (blocks localhost/private/metadata IPs, re-checks each redirect hop), manual redirect follow (≤8), PDF via pdfminer, BeautifulSoup main-content extraction (`:210`). Summarizers: `extract_key_points`, `get_tldr`, `extract_quotes`, `extract_statistics`.

### `src/search/cache.py`
SHA-256 keyed file cache under `src/cache/{search,content}/`; LRU eviction >1000 entries; in-memory index not persisted (old files accumulate across restarts).

### `src/search/analytics.py`
`search_analytics.json` per-query counters; exception hierarchy (`RateLimitError` on 429); dedicated `search_engine_error.log`. ⚠️ Synchronous write on every query (incl. cache hits), no lock.

---

## Memory subsystem (active)
Entry shape: `{id(uuid), text, timestamp(epoch int), source, category, uses, pinned?, owner?, session_id?}`. Extraction is LLM-driven (`services/memory/memory_extractor.extract_and_store`, called every 4th message pair from `routes/chat_helpers.py`). Retrieval (`chat_processor._hybrid_retrieve`): pinned always included; vector search (`memory_vector.search`, k≤20) + keyword Jaccard, merged + deduped + top-k. Categories: identity/preference/fact/contact/project/goal. Import/export via `routes/memory_routes.py`.

## RAG subsystem — DISABLED
- **Disabled by:** `app.py:354` (`rag_manager=None`) + `rag_singleton.get_rag_manager()→None`.
- **Re-enable path:** point `get_rag_manager` at `_get_rag_manager_legacy`, fix the chromadb/pydantic conflict, set `rag_available=True`.
- Degradation is graceful (`if self.rag_manager:` guards everywhere) → keyword-only personal docs, no RAG diagnostics, MCP `rag_server` non-functional.

## Embeddings
`get_embedding_client()` → HTTP (`EMBEDDING_URL`/`EMBEDDING_MODEL`) → fastembed (`FASTEMBED_MODEL`). Both expose `.encode(texts, normalize=True) → np.ndarray`. Default model is 384-dim MiniLM. Admin can persist a custom endpoint to `data/embedding_endpoint.json` (env vars injected per call). The `_http_embed_down` latch keeps a process on fastembed for its lifetime after one HTTP failure.

## Web search
Active provider from `search_provider` setting (default `searxng`). Fallback chain → each provider 2 attempts. Output of `comprehensive_web_search` is a structured string injected (sandboxed) into the LLM context — see [06](06-llm-and-chat-pipeline.md). Caching two-tier (search 30min/24h, content 2h). SSRF protection in `content.py`.

## Cross-references
- Memory/search consumed by `chat_processor` ([06](06)), agent `web_search` tool ([07](07)), deep research ([09](09-feature-modules-src.md)). Routes: `memory_routes`, `search_routes`, `embedding_routes` ([10](10-routes-http-api.md)). `services/*` duplicates: [11](11-services-layer.md). MCP `memory_server`/`rag_server`: [12](12-mcp-servers.md).

## Oddities / risks
1. **RAG disabled but MemoryVectorStore active via the same ChromaDB** — the stated chromadb/pydantic incompatibility would hit both; memory degrades silently if Chroma truly fails.
2. **`src/search` vs `services/search` are true copies** with **separate cache + analytics directories** — admin search stats (services) don't reflect chat-pipeline queries (src).
3. **`services/*/service.py` facades are broken dead code** (call non-existent methods) — see [11](11).
4. **Hash-based RAG doc IDs** non-deterministic across restarts.
5. **Unbounded** analytics `query_patterns`, cache index per-session only.
