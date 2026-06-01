# 14b — Frontend: Compare & Cookbook

> Two model-ops UIs embedded in the SPA: **Compare** (blind side-by-side multi-model testing) and **Cookbook** (hardware scan → fit ranking → download → serve, with tmux/SSH session tracking).

**Files covered:** `static/js/compare/*` (index, state, models, panes, probe, scoreboard, selector, stream, vote, icons), `cookbook.js`, `cookbook-diagnosis.js`, `cookbookDownload.js`, `cookbook-hwfit.js`, `cookbookRunning.js`, `cookbookServe.js`.

---

## Compare

### Overview
A blind multi-model test harness. `selector.js` picks 2–8 models + mode (blind/parallel/sequential/shuffle/save) + type (chat/agent/search/research). On start, `index.js` creates per-model `[CMP]` sessions (`POST /api/session`), hides normal chat UI, builds a CSS grid of panes, streams the prompt to all panes (`stream.js`), supports voting (`vote.js`) + scoreboard (`scoreboard.js`).

### Per-file
- **`index.js`** (`:54`) — orchestrator: `toggleMode`/`deactivate` (saves to "Compare: X vs Y" folder or bulk-deletes), `_buildCompareUI`, `handleCompareSubmit`→`_executeCompare` (parallel `Promise.all` or sequential), `_buildComparisonMarkdown` (export), eval-picker. `window.compareModule`. ⚠️ `deactivate` always hard-reloads (`location`); `_exportComparison` is dead duplicate.
- **`state.js`** — shared singleton (`API_BASE`, `_blindMode`, `_parallel`, `_paneSessionIds`, `_abortControllers`, `_compareMode`, `_expectedAnswer`, `_probed` Set). `reset()` keeps config. ⚠️ `_voted` assigned dynamically, absent from initial state.
- **`models.js`** — `fetchModels` (`/api/models`, 30s cache), `classifyModel`, display-name disambiguation, shuffle-pool exclusion (localStorage). ⚠️ excludes `-online`/`deep-research` suffixes.
- **`panes.js`** — pane lifecycle: stop/reroll/expand/preview(HTML iframe)/copy/add/remove/swap-model/shuffle/reset. `_removePane` rebuilds grid. Uses `POST /api/session`, `DELETE /api/session/:id`, `/api/search/query`.
- **`probe.js`** — `_checkUnprobed` pre-compare connectivity via `POST /api/probe-selected` (image models auto-approved).
- **`scoreboard.js`** — vote-history modal (Win%/W-L-T/$ per 1k), per-mode tabs; reads localStorage `odysseus-compare-votes`.
- **`selector.js`** — model-selection modal; `_buildSearchablePicker` (appended to body to escape clipping); pre-start probe overlay (15s/model, shuffle auto-swap; search providers via `/api/search/providers`+`/api/search/query`). z-index computed from modal's effective z.
- **`stream.js`** — `streamToPane` (`POST /api/chat_stream` with `compare_mode=true`); throttled live render (80ms); `_stampGradeBadge` (✓/✗ vs `_expectedAnswer`); synthesis sub-session. Idle timeout reset per chunk.
- **`vote.js`** — `handleVote` (reveal names, confetti, `.winner`/`.loser`); `_saveVote` (localStorage + `POST /api/compare/record`); double-vote guard.
- **`icons.js`** — SVG constants, `WAVE_FRAMES`, storage keys, `EVAL_PROMPTS` (chat/code/agent/html/search; graded prompts with `answer`). ⚠️ `code` category has no tab (dead content).

### Compare flow
Activate → configure → pre-start probe → create sessions → submit (shared pre-search for web-chat) → parallel/sequential SSE → blind shuffle → finish badges + auto-grade → vote (reveal + confetti + record) → save-to-folder or bulk-delete → scoreboard.

---

## Cookbook

### Overview
Full self-hosted-LLM lifecycle. Hardware scan (`cookbook-hwfit.js` → `/api/hwfit/models`) → fit ranking → download (`cookbookDownload.js`, SSE to tmux) → serve (`cookbookServe.js`, backend-specific CLI) → running-task monitor (`cookbookRunning.js`, poll tmux/SSH) → error diagnosis (`cookbook-diagnosis.js`, ~30 patterns + auto-fix).

### Per-file
- **`cookbook.js`** (`:74`) — `_envState` (env/hfToken/gpus/remoteHost/servers/platform); `_buildServeCmd` (vLLM/SGLang/llama.cpp/Ollama/Diffusers, `:322`); `_detectBackend` (ROCm→SGLang, Windows→llama.cpp, AWQ/GPTQ/FP8→vLLM, GGUF→llama.cpp, `:241`); `_detectModelOptimizations` (MoE specs/spec-decoding, `:175`); `_detectToolParser`; `_sshCmd`; `_buildEnvPrefix`; tab wiring; `_applyServerSelection` (syncs 4 server dropdowns). ⚠️ strips `hfToken` before localStorage.
- **`cookbook-hwfit.js`** — `_hwfitFetch(fresh)` (`/api/hwfit/models`, 6h cache, `_hwfitFetchToken` race guard, `:344`); `_renderGpuToggles` (RAM/1-GPU/N-GPU, power-of-2 TP, `:91`); manual-hardware simulator; `/api/model/cached` for downloaded markers. ⚠️ imports `_serverEntryHtml` from cookbook.js (possibly undefined).
- **`cookbookDownload.js`** — `_buildDownloadCmd` (injects tqdm-patching Python emitting `FILE [bar] pct%`, `:60`); `_runPanelCmd` (SSE via `POST /api/shell/stream` → `_diagnose`); `_runModelDownload` (`POST /api/model/download`). Late-binding injected deps.
- **`cookbookRunning.js`** — running-tasks tab: `_parseServePhase` (regex on tmux capture-pane, `:72`); `_addTask`/`_removeTask` (tombstones, 24h TTL); background monitor (10s poll → `tmux capture-pane`/Windows `Get-Content`); `_syncFromServer`/`_syncToServer` (`/api/cookbook/state`, merges with tombstones, preserves per-device fields); `_autoSaveWorkingConfig`; `_nextAvailablePort`. ⚠️ strips `hfToken` always; per-host download serialization.
- **`cookbookServe.js`** — cached-model list (`/api/model/cached`), tag chips, serve panel with preset slots + backend form; `DELETE /api/model/cached/:repoId`, `POST /api/model/serve`. ⚠️ reads `localStorage['cookbook-tasks']` raw to avoid import cycle.
- **`cookbook-diagnosis.js`** — `ERROR_PATTERNS` (~30 OOM/gated-repo/port/NCCL/missing-pkg patterns + fix functions, `:41`); `_diagnose`/`_showDiagnosis`; `_runQuickCmd` (`POST /api/shell/stream`); Traceback tail check suppresses false alarms.

### Cookbook flow
Scan (`/api/hwfit/models` + `/api/model/cached`) → fit list → expand row → download (`/api/model/download`, tmux SSE, per-host queue, hf-transfer retry) → monitor (`/api/cookbook/state` sync, 10s poll, phase parsing) → serve (`/api/model/serve`, backend CLI, ≤5 presets/model) → diagnose (auto-retry flag patches). Cross-device sync via `/api/cookbook/state` with tombstones; HF token stripped everywhere.

---

## Cross-references & oddities
Backend: compare → `routes/compare_routes.py` + `chat_routes`; cookbook → `routes/cookbook_routes.py`, `hwfit_routes`, `model_routes`, `shell_routes` ([10](10-routes-http-api.md)); hwfit scoring → `services/hwfit` ([11](11-services-layer.md)).
1. **Circular-import late-binding** (compare `register*Actions`).
2. **`_serverEntryHtml` possibly-missing export** (cookbook-hwfit).
3. **`code` eval category dead** (no tab); **`_voted` not in initial state**.
4. **`cookbookServe` reads raw localStorage key** (tight coupling).
5. **`deactivate` hard-reloads** (loses unsaved UI state); **orphan `[CMP]` sessions** on navigation blip.
6. **Download double-launch guard** is a sync flag before async POST.
