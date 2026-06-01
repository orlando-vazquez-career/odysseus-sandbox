# 14e — Frontend: Memory, Skills, Settings, Sessions, Research & Admin

> The remaining tool panels: the memory/skills modal, the large settings panel, the chat-session sidebar, the research panel, admin tools, and the onboarding tour system.

**Files covered:** `memory.js` (~1245), `skills.js` (~1775), `settings.js` (~3931), `presets.js` (~1004), `admin.js` (~1761), `sessions.js` (~2796), `research/panel.js` (~1141), `research/jobs.js`, `researchSynapse.js`, `tourAutoplay.js`, `tourHints.js`.

---

## Overview
Each module manages a tool modal/panel, fetches via REST, renders imperatively, and persists via `/api/auth/settings` (POST) or `/api/prefs/:key` (PUT). `memory.js` + `skills.js` share the `#memory-modal` tabs. `settings.js` runs the multi-tab settings panel and delegates admin tabs to `admin.js`. Research is split across `panel.js` (UI) + `jobs.js` (queue/EventSource) + `researchSynapse.js` (SVG viz). `sessions.js` (largest) drives the entire chat sidebar. Tours (`tourAutoplay`/`tourHints`) are wired but mostly disabled for v1.

---

## Per-file

### `memory.js`
Memory CRUD (Browse/Add tabs). `loadMemories` (`/api/memory`, `:276`); `renderMemoryList` (inline-edit, pin, select, `:579`); `tidyMemories` (`POST /api/memory/audit` + diff animation, `:397`); bulk delete; `addNewMemory`/`deleteMemory`/`togglePin`/`extractMemory`/`exportMemories`/`importMemories` (FormData + session). `syncToggles` (`:89`) — **owns ALL six memory+skills prefs** (`memory_enabled`, `skills_enabled`, `auto_*`, `auto_approve_skills`, `skill_min_confidence`, `skill_max_injected`) via `/api/prefs/:key`. Lazy-loads skills.js on tab click. ⚠️ inline-edit PUT uses URLSearchParams (not JSON); dropdowns appended to body.

### `skills.js`
Skills tab. `loadSkills` (`/api/skills`, `:80`); `renderSkillsList`; `_expandSkillCard` (markdown cache, Firefox height-pinning workaround, `:908`); `_saveSkillEdit` (`POST /api/skills/:name/markdown`); `_setSkillStatus` (draft/publish); `_testSkill` (`POST /api/skills/:name/test` + SSE poll `test-status`); `_auditAllSkills` (`POST /api/skills/audit-all`, 1500ms poll); `_duplicateMeta` (Jaccard ≥0.38). Endpoints: full `/api/skills/*` + `/api/prefs`. ⚠️ `showBuiltin=false` hardcoded (builtin section never rendered); `_auditDot` stub.

### `settings.js`
The big panel. `initAll` (`:2017`) inits all subsections (lazy, once). Sections: Default/Utility/Teacher/Image/Vision models, TTS/STT, Search (provider+keys+fallback chips+test), Research, Agent (`agent_max_tool_calls`), Appearance (`[data-ui-key]` visibility, sensitive blur, peek), Shortcuts (20 actions, live rebind → `window._odysseusKeybinds`), Account (password, **2FA** setup/disable/backup), Email (multi-account + legacy + CardDAV + writing style), Reminders (browser/email/ntfy channel), Integrations (old `initIntegrations` + new `initUnifiedIntegrations`, both wired). Primary R/W via `GET/POST /api/auth/settings`; plus `/api/model-endpoints`, `/api/email/*`, `/api/contacts/config`, `/api/calendar/config`, `/api/mcp/servers`, `/api/vault/config`, `/api/auth/2fa/*`, `/api/tts/*`, `/api/notes/fire-reminder`. Admin tabs → `window.adminModule.open(tab)`. ⚠️ Teacher model stored as `model@endpoint` string; legacy `/api/email/config` + modern `/api/email/accounts` both called; both integration forms render same backend.

### `presets.js`
Character/system-prompt presets. `PROMPT_TEMPLATES` (5 built-in characters, `:12`); `loadPresets` (`/api/presets`); `saveCustomPreset` (`POST /api/presets/custom` + auto-template); `openCustomPresetModal`; `onSessionSwitch` (persistent-chat character lock via localStorage `odysseus-char-sessions`); accessors `getCharacterName`/`getSelectedPreset`/`getInject` (read by chat.js). Endpoints: `/api/presets[/custom,/templates,/expand]`, `/api/memory`, `/api/session`. ⚠️ `_mergeUserMemories` defined but never called.

### `admin.js`
Admin-only panel (delegated from settings). `open(tab)`; `loadUsers` (`/api/auth/users`, collapsible privilege panels: 7 booleans + daily limit + per-model allowlist, `:31`); model-endpoints CRUD + "Find" discovery; MCP/RAG/embedding/tokens/webhooks/feature-flags; backup (`GET /api/export`, `POST /api/import`); **danger zone** double-confirm wipes (`POST /api/admin/wipe/:kind`). Endpoints: `/api/auth/users`, `/api/model-endpoints`, `/api/export`, `/api/import`, `/api/admin/wipe/:kind`, `/api/{calendar,contacts}/config`, `/api/mcp/servers`, `/api/vault/config`.

### `sessions.js`
The chat sidebar (largest, ~3060 lines). `loadSessions` (`GET /api/sessions`, prefetch, priority cascade URL-hash→current→last→most-recent, `:1305`; checks `/api/default-chat`); `selectSession` (detach bg streams, `/api/history/:id`, render, restore group/compare, reload memory, `:1452`); `createDirectChat`/`materializePendingSession` (pending → `POST /api/session` on first send). Incognito (sessionStorage, deleted next load). Folders (`PATCH /api/session/:id`, localStorage order/state, drag-sort). Sort modes. Bulk select (archive/delete). Research/stream indicators (3 Sets + dots; 5s `/api/research/status` poll; `/api/chat/stream_status` recovery). ⚠️ dropdown leak on re-render; `Assistant`/`Tasks` folders treated as transient.

### Research panel (`research/panel.js` + `jobs.js` + `researchSynapse.js`)
- **`panel.js`** — `#research-pane` modal; settings persisted localStorage; Start / Start-All picker; `_buildJobCard` (queued/running/done/error); done → `GET /api/research/report/:id`; `_chatAboutResearch` → `POST /api/research/spinoff/:id`; CSS orbit animation.
- **`jobs.js`** — state manager; `init` reconnects via `/api/research/active` + `/api/research/library`; live `EventSource /api/research/stream/:id` (fallback poll `/status`); `startJob` → `POST /api/research/start`; sequential mode polled chain; dismissed IDs in localStorage. ⚠️ sequential `setInterval` never cleared if modal closes mid-run.
- **`researchSynapse.js`** — 520×220 SVG: root (query) → sub-question nodes per round → source leaves (≤6/ring). `setPhase/setRound/setSourceCount/complete`.

### Tours (`tourAutoplay.js` + `tourHints.js`)
- **`tourAutoplay.js`** — maps 7 modal IDs → `/tour-*` commands via MutationObserver. ⚠️ **`init()` is a no-op stub** (disabled for v1; "opening windows must never auto-spawn tours"). Manual `/tour-x` still works.
- **`tourHints.js`** — one global "drag title bar to snap" hint, shown once on first modal open (desktop only), auto-dismiss 14s. ⚠️ Both files copy-paste the modal-watching scaffolding (ROADMAP wants a shared `tour-core.js`).

---

## Cross-references & oddities
Backend: memory/skills [08](08-memory-rag-search.md)/[11](11-services-layer.md)/[10](10-routes-http-api.md); settings/admin → `auth_routes`/`model_routes`/`admin_wipe`/`backup` [10](10); research → `research_handler` [09](09-feature-modules-src.md).
1. **`memory.js` owns skills prefs** (synced only when memories load).
2. **Disabled/dead:** `tourAutoplay.init()` no-op; `skills.showBuiltin=false`; `presets._mergeUserMemories` uncalled; `memory.editMemory` (prompt fallback) unused.
3. **Dual integration forms** + dual email config (legacy + modern) both wired in settings.
4. **`sessions.js` dropdown leak** on re-render while open.
5. **`research/jobs.js` sequential interval** never cleared on close.
6. **Shared globals** `window.adminModule`, `window.presetsModule`, `window._researchJobsActive`.
