# 09 — `src/` Feature Modules

> The heterogeneous feature layer: Deep Research, document/PDF processing, uploads, scheduling & background work, CalDAV, email threading, YouTube, webhooks, teacher escalation, and the (now-neutered) assistant log.

**Files covered (24):** `deep_research.py`, `research_handler.py`, `research_utils.py`, `visual_report.py`, `goal_based_extractor.py`, `document_actions.py`, `document_processor.py`, `pdf_forms.py`, `pdf_form_doc.py`, `personal_docs.py`, `upload_handler.py`, `session_actions.py`, `preset_manager.py`, `caldav_sync.py`, `email_thread_parser.py`, `youtube_handler.py`, `webhook_manager.py`, `teacher_escalation.py`, `cleanup_service.py`, `bg_jobs.py`, `bg_monitor.py`, `task_scheduler.py`, `task_endpoint.py`, `assistant_log.py`.

---

## Overview

These modules sit on top of the foundation ([05](05-src-foundation.md)) and chat/agent pipelines ([06](06-llm-and-chat-pipeline.md), [07](07-agent-and-tools.md)). Three loose tiers: **(1) Research & content** (Tongyi-adapted iterative research + HTML report, document hygiene/conversion, PDF AcroForms, uploads, personal docs); **(2) Scheduling & background** (`TaskScheduler` driving cron/event/webhook tasks + built-in actions, detached bash jobs, cleanup); **(3) Integrations** (CalDAV pull, email threading, YouTube, outbound webhooks, teacher-model escalation).

---

## Deep Research pipeline

**`deep_research.py`** — `DeepResearcher` runs an IterResearch-style loop: `_create_plan` (`:361`) → `_classify_category` (product/comparison/howto/factcheck, `:388`) → loop[`_generate_queries` (`:422`) → `_search_and_extract` (parallel search + parallel URL fetch + LLM extract via `EXTRACTOR_PROMPT`, `:467`/`:546`) → `_synthesize` (windowed, last 10 findings, `:607`) → `_should_stop` (`:637`)] → `_final_report` (≥1500 words, retry if <400, `:668`). `min_rounds=2`, `max_empty_rounds=2`, `cancel()` cooperative. Uses `src.search` providers + `src.llm_core.llm_call_async`.

**`research_handler.py`** — `ResearchHandler` orchestration: `start_research` (asyncio task + `asyncio.wait_for(hard_timeout)`, `_active_tasks[session_id]`, persists `data/deep_research/{sid}.json`, fires `research_completed`, `:152`); `synthesize_query`/`generate_plan` (`:52`,`:101`); `get_status/result/sources/raw_findings` (memory→disk fallback) (`:272`); `get_report_html` → `generate_visual_report` (`:492`); `hide_image`/`unhide_all_images` (`:519`). Owner stamped + checked. ⚠️ `get_avg_duration` scans all JSON each call (`:410`); `clear_result` marks `consumed` but keeps file.

**`research_utils.py`** — `strip_thinking` (→ `text_helpers.strip_think`) and `is_low_quality` (14 boilerplate markers, fail-open) (`:12`,`:48`).

**`visual_report.py`** — `generate_visual_report(...)` builds a self-contained styled HTML page from markdown (`:1621`): `_md_to_html` (`:46`), `_extract_headings` TOC (`:66`), `_inject_images` (OG images every 2nd h2, `:105`), `_category_css` (per-category palettes + structural CSS, `:1064`). 1000-line `_TEMPLATE` f-string. Inline JS POSTs to `/api/research/{sid}/hide-image`. ⚠️ Duplicated per-category CSS; orphaned `landscape` category (CSS exists, no prompt key).

**`goal_based_extractor.py`** — single `EXTRACTOR_PROMPT` template (`{webpage_content}`,`{goal}` → JSON `{rational, evidence, summary}`) used per-page in deep research (`:6`).

---

## Documents, PDF & uploads

**`document_actions.py`** — `run_document_tidy(owner)` removes junk/empty docs + content-fingerprint duplicates (`:50`); `_content_fingerprint` strips volatile `upload_id`/`ann-*` tokens (`:27`); email reply-chain junk detection. Scheduled action + tool.

**`document_processor.py`** — `build_user_content(text, att_ids, ...)` converts attachments → LLM content (str or multimodal list) (`:253`); `_process_pdf` (pypdf + VL fallback for image pages, cap 15k chars, `:108`); `_process_text_file` (charset_normalizer, fenced, cap 30k, `:24`); `analyze_image_with_vl_result` (vision fallback chain, `:191`); PDF AcroForm routing → `pdf_form_doc`. Path-traversal guarded. Called from `chat_handler` for every message.

**`pdf_forms.py`** (PyMuPDF/AGPL, optional) — `has_form_fields` (≥3 non-sig widgets, `:55`); `extract_fields` (label inference, checkbox/choice promotion, `:138`); `fill_fields` (`:368`); `stamp_signatures` (`:219`); `stamp_annotations` (page-% coords, 11pt×1.2 stride, `:259`). ⚠️ `stamp_annotations` rewrites whole PDF (`incremental=False`).

**`pdf_form_doc.py`** — bridge: PyMuPDF fields ↔ markdown bullets with hidden `<!-- field=… -->` anchors. `render_form_as_markdown` (`:333`); `parse_markdown_to_values` (recovers values even after label rewrite, `:247`); `parse_markdown_annotations` (`:59`); `create_form/plain_pdf_document` (DB rows + `set_active_document`, `:377`/`:195`); sidecar `{pdf}.fields.json`. ⚠️ Percent-encoding must match `static/js/document.js` (no test enforces).

**`personal_docs.py`** — `PersonalDocsManager` + keyword retrieval (BM-like) with optional `RAGManager` vector fallback (disabled at runtime → keyword only). Indexes `.txt/.md/.json` (PDFs need explicit `extract_pdf_text`). `data/personal_docs/{indexed_directories,excluded_files}.json`. ⚠️ `remove_directory` triggers full RAG rebuild.

**`upload_handler.py`** — `UploadHandler.save_upload` (rate limit 5/min/IP, 10MB cap, MIME/safety check, SHA-256 owner-scoped dedup, store `YYYY/MM/DD/{uuid}{ext}`, EXIF dims) (`:292`); `validate_upload_id` regex `^[0-9a-f]{32}\.[A-Za-z0-9]+$` (`:224`); `inside_base_dir` (`:59`); `secure_filename` (`:13`); `data/uploads/uploads.json`. ⚠️ `uploads.json` read-modify-write has no lock (race under concurrent uploads).

---

## Scheduling & background work

**`task_scheduler.py`** — central `ScheduledTask` engine. `compute_next_run` (cron via croniter / once / daily / weekly / monthly, tz-aware) (`:62`); `_loop` wakes ≤60s (`:460`); `_check_due_tasks` (`:488`); `_execute_task` → semaphore (LLM/research serial via `Semaphore(1)`) → `_execute_task_locked` routes to `_execute_action` / `_execute_research_task` / `_execute_llm_task` (`:513`/`:542`/`:1126`); `_run_agent_loop` streams `agent_loop` with grace summarization (`:1403`); `_execute_checkin` (calendar+notes+RSS+MCP digest, 3-min cached, `:936`); `ensure_defaults`/`ensure_assistant_defaults` (seed `HOUSEKEEPING_DEFAULTS`, singleton assistant CrewMember + pinned session, `:1751`/`:1941`). `_deliver_task_result` → session/email/MCP; chaining via `then_task_id` (cycle-detect depth 10). `HOUSEKEEPING_DEFAULTS` = 11 actions (`:186`). ⚠️ Pure-infra actions bypass the model semaphore; personal-assistant persona is a hardcoded multi-paragraph string (`:1969`).

**`task_endpoint.py`** — 13-line wrapper: `resolve_task_endpoint` → `endpoint_resolver.resolve_endpoint("task", …)` (`:6`).

**`bg_jobs.py`** — detached bash launcher. `launch` (setsid, `<id>.{sh,cmd.sh,log,exit}` under `data/bg_jobs/`, `:72`); `refresh` (reconcile via exit files, timeout kill via `killpg`, `:158`); `pending_followups`/`mark_followed_up` (`:212`/`:220`); `result_text` (head+tail 16k, `:240`). Restart-safe (exit files persist). `_RETENTION_S=3600`.

**`bg_monitor.py`** — always-on asyncio loop (5s) draining `bg_jobs.pending_followups` → re-invokes `agent_loop` headlessly (≤12 rounds) injecting `[Background job finished]` (`:71`,`:131`). Started in `app.py`. ⚠️ Trigger message not persisted (only assistant continuation, raw output in `metadata.bg_result`).

**`cleanup_service.py`** — time-based session archive/delete. `CleanupConfig` (archive 7d, delete 14d, keep ≥20 msgs, preserve recent 10, `:8`); `_apply_owner_filter` (owner-scoped, security-critical, `:18`); `archive_inactive_sessions`/`cleanup_old_sessions`/`get_cleanup_preview` (`:30`/`:71`/`:151`). ⚠️ Preserves creation-time top-10, not last-accessed.

**Event bus interplay:** `src/event_bus.fire_event(name, owner)` increments `ScheduledTask.trigger_counter` for `trigger_type="event"` rows → `run_task_now` at threshold. In-process toggles: `ODYSSEUS_INPROCESS_TASKS`, `ODYSSEUS_INPROCESS_POLLERS`. See [05](05-src-foundation.md).

---

## Integrations & misc

**`caldav_sync.py`** — one-way CalDAV **pull** → SQLite. `_sync_blocking` (DAVClient, ±90/365-day window, upsert by VEVENT uid, `:59`); `sync_caldav(owner)` async wrapper, creds from `prefs_routes._load_for_user` (`:237`); `_stable_cal_id` (SHA-256, `:40`); `_to_utc_naive` (`:47`). No push path. ⚠️ Stale-event pruning is window-scoped (far-future recurring events never pruned).

**`email_thread_parser.py`** — port of talon-style reply-chain parsing (Gmail/Apple/Yahoo/Outlook/Thunderbird/CJK). `parse_thread(html, text)` → list of `{level, body_html, meta}` or None (`:604`); `_parse_html`/`_parse_plaintext` (`:431`/`:256`); `THREAD_PARSER_VERSION=6` (cache key, `:34`). 200k-char short-circuit.

**`youtube_handler.py`** — `init_youtube` (lazy import, `:48`); `extract_youtube_id` (`:65`); `extract_transcript_async` (3 retries, 8k cap, `:80`); `fetch_youtube_comments` (`yt-dlp` subprocess, `:182`); `format_*_for_context` (`:137`/`:247`). ⚠️ Language hardcoded `"en"`; `yt-dlp` non-standard flags. Byte-identical to `services/youtube/youtube_handler.py` — see [11](11-services-layer.md).

**`webhook_manager.py`** — outbound signed webhooks (`session.created`/`chat.completed`/`chat.message`/`webhook.test`). `validate_webhook_url`/`_is_private_url` (SSRF guard: DNS-resolve + RFC1918 + metadata block, `:94`/`:61`); `fire_and_forget`/`fire`/`_deliver` (HMAC-SHA256 `X-Odysseus-Signature`, re-validate at delivery, `follow_redirects=False`, `:151`/`:163`/`:183`); `sanitize_error` strips IPs/URLs (`:120`). ⚠️ Narrow DNS-rebind window.

**`teacher_escalation.py`** — two modes: (1) fire-and-forget skill-writer (`maybe_escalate`→`escalate_and_learn`, regex failure detect, `:402`/`:343`); (2) inline SSE takeover (`run_teacher_inline` re-invokes `agent_loop` with `_is_teacher_run=True`, then distills a skill from the trace, `:447`). `evaluate_turn_regex` (`:90`); `is_self_hosted` (`:48`). ⚠️ Self-hosted-only gate was removed → fires for paid API users if `teacher_enabled`; Tier-2 LLM self-eval is TODO.

**`session_actions.py`** — `run_auto_sort(owner, skip_llm)` two-phase: delete empty/throwaway sessions, then LLM folder clustering (`:27`). Throwaway heuristics (`_THROWAWAY_NAMES`, ≤250 chars, `:95`). Used by `tidy_sessions` action + `/api/sessions/auto-sort`.

**`preset_manager.py`** — `PresetManager` file-backed `data/presets.json`: built-in presets + mutable `custom` + `user_templates` + `group_presets` (`:67`-`:169`). Legacy migration resets old default custom prompt (`:82`). ⚠️ Redundant `name`/`character_name`; no validation.

**`assistant_log.py`** — **dead no-op shim**. `log_to_assistant` logs at DEBUG and returns (`:34`); `set_session_manager` wired in `app.py` but value never read. Still imported by cookbook_routes, tool_implementations, task_scheduler — all silently no-op.

---

## Cross-references
- Research → `routes/research_routes.py`, `chat_routes.py`; scheduler → `routes/task_routes.py`, `assistant_routes.py`, `event_bus`; documents/pdf → `routes/document_routes.py`, `email_routes.py`; uploads → `routes/upload_routes.py`; caldav/email/youtube → `routes/calendar_routes.py`/`email_*`. Built-in actions detailed in [07](07-agent-and-tools.md). Duplicate `services/research`, `services/youtube`: [11](11-services-layer.md).

## Oddities / risks
1. **`assistant_log.py` fully dead** (all call sites no-op).
2. **Teacher escalation fires for paid API models** (self-hosted gate removed).
3. **`uploads.json` / cookbook state** read-modify-write races (no lock).
4. **CalDAV is pull-only**, window-scoped pruning.
5. **`bg_jobs`/`task_scheduler` run arbitrary shell** (owner-scoped only) — see security model in [17-data-model-and-conventions](17-data-model-and-conventions.md).
6. **Deep-research draft persistence loses adjLayers** (frontend note) and `get_avg_duration` O(n) disk scan.
