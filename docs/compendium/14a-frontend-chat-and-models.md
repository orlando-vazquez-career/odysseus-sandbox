# 14a — Frontend: Chat UI, Streaming & Models

> The client side of the chat turn: sending, SSE consumption, progressive rendering, slash commands, model picking, voice/TTS.

**Files covered:** `chat.js` (~4177), `chatRenderer.js` (~2144), `chatStream.js`, `slashCommands.js` (~5520), `assistant.js`, `search-chat.js`, `search.js`, `modelPicker.js`, `models.js`, `providers.js`, `codeRunner.js`, `voiceRecorder.js`, `tts-ai.js`, `fileHandler.js`, `emojiPicker.js`, `colorPicker.js`, `dragSort.js`, `rag.js`.

---

## Overview
`chat.js:handleChatSubmit` (`:229`) is the central ~2000-line send path: slash-command intercept → session materialize → `FormData` (message, attachments, toggles, mode) → `POST /api/chat_stream`. The SSE body is consumed by a `while(true)` reader loop that branches on 20+ `json.type` events. Text deltas accumulate and re-render every delta via `chatRenderer`/`markdown`. Agent turns build `.agent-thread` tool-timeline nodes. Runs are **detached** via `agent_runs` (backend) so switching tabs mid-stream is safe (browser Notification + toast on completion). `slashCommands.js` is a client-side command system parsed before any AI call. `modelPicker.js`/`models.js` manage model selection; `voiceRecorder.js`/`tts-ai.js` handle voice in/out.

---

## Per-file

### `chat.js`
Orchestrator + SSE reader. `handleChatSubmit` (`:229`); `abortCurrentRequest(stopServer)` (`:2767`, → `POST /api/chat/stop/{sid}`); `_tryAutoRecover` (resume nudge ≤3, `:2800`); stall watchdog (60s); exports on `window.chatModule` (delete/edit/regenerate/rewrite/fork/resend). **Endpoints:** `/api/chat_stream`, `/api/chat/stop/{id}`, `/api/session/{id}/{mark-stopped,merge-last-assistant}`, `/api/default-chat`, `/api/models`, `/api/research/{cancel,status,result}`. Sends `X-Tz-Offset`. Web Lock during stream. Background-stream detection: if current session ≠ stream session, writes go to `_backgroundStreams` Map instead of DOM. Document-fence detection opens a live doc panel for ` ```create_document` blocks.

### `chatRenderer.js`
Rendering utilities: `addMessage` (history replay; reconstructs multi-round agent timeline from `metadata.tool_events`, `:1869`); `createMsgFooter` (MRU-sorted action buttons, `:1254`); `displayMetrics` (tok/s + cost + context ring, accumulates session cost, `:1575`); `buildSourcesBox`/`buildRagSourcesBox`/`buildFindingsBox`; `buildImageBubble` (`:1043`); `applyModelColor` (deterministic HSL + provider logo + pricing popup, `:549`); `stripToolBlocks` (`:767`); `MODEL_INFO` pricing table (~40 models, `:399`); jump-to-entity click delegate (`#session-*`/`#document-*`/… dynamic import). **Endpoints:** `/api/upload/{id}[?thumb=1]`, `/api/upload/{id}/vision`, `/api/session/{id}/context_info`, `/api/session/{id}/compact`, `/api/research/{report,spinoff}`, `DELETE /api/gallery/{id}`. ⚠️ `window.toggleSources` must stay global (inlined `onclick` persisted to DB).

### `chatStream.js`
SSE side-effects: `handleUIControl(uiData)` (`:15`) — AI-driven UI (toggle/set_mode/switch_model/set_theme/create_theme/open_panel/open_email_reply/highlight); `notifyStreamComplete`/`notifyResearchComplete` (browser Notification when tab hidden/other session); `insertStreamDoneToast`. `open_panel` uses dynamic `import()` with duck-typing.

### `slashCommands.js`
Client-side command system. `handleSlashCommand` dispatcher (`:5706`); `COMMANDS` registry (`:5291`); `handleSetupWizard` (endpoint/theme/features setup); `typewriterReply`/`slashReply`; `detectProvider` (key-prefix regex). **Commands:** `/session` (new/delete/archive/rename/star/fork/truncate/switch/sort/export…), `/toggle` (web/bash/research/doc/sidebar), `/memory`, `/rag`, `/todo`/`/remind`/`/event` (NLP time), `/setup`, `/mode`, `/theme`, `/settings`, `/open`, `/models`, 11 `/tour-*`, utilities (`/search`, `/find`, `/compact`, `/sh`, `/tts`, `/stats`, `/probe`…), and easter eggs (`/flip`, `/roll`, `/8ball`, `/matrix`, `/cowsay`…). Falls through to server-side **skill invocation** (`GET /api/skills/{name}/markdown`). ⚠️ `_cmdWebSearch` returns `false` to fall through to AI; 10 tours duplicate halo/tooltip scaffolding; typed API keys CSS-blurred.

### `assistant.js`
Personal-assistant entry. `openAssistantChat` (→ `GET /api/assistant/session`), `openAssistantSettings` (name/personality/timezone/model/tools/check-ins). Endpoints: `/api/assistant/{session,settings,available-timezones,run,run-status}`, `/api/model-endpoints`, `/api/presets`.

### `search-chat.js` / `search.js`
`search-chat.js` = Ctrl+K history palette (`GET /api/search?q=`). `search.js` = caches active web-search provider label from `/api/auth/settings` for the chat spinner.

### `modelPicker.js` / `models.js` / `providers.js`
`modelPicker.js` = chatbox inline picker; `_pick` creates/PATCHes session, `_refreshLocalProbe` (`/api/model-endpoints/probe-local`), dispatches `odysseus:model-picked`. ⚠️ won't auto-pick favorite[0] on shared browsers. `models.js` = sidebar model list (drag-sort, favorites, `+Chat`/`+Image`), central cache `getCachedItems()` (`/api/models`, 30s TTL). `providers.js` = `providerLogo(modelId)` SVG matcher.

### `codeRunner.js`
In-browser execution: Python via Pyodide (CDN), JS via Web Worker, HTML via sandboxed iframe. "Run" buttons on `<pre>` blocks; `.code-runner-output` panels. No backend.

### `voiceRecorder.js` / `tts-ai.js`
`voiceRecorder.js` = mic + 4 STT modes (disabled/browser/local/endpoint); `/api/stt/{stats,transcribe}`. `tts-ai.js` = `window.aiTTSManager` (Kokoro `/api/tts/synthesize` or Web Speech); client cache; streaming sentence-by-sentence; strips think/code before synth.

### `fileHandler.js` / `emojiPicker.js` / `colorPicker.js` / `dragSort.js` / `rag.js`
`fileHandler.js` = attachment strip + `POST /api/upload`. `emojiPicker.js` = emoji insert. `colorPicker.js` = theme color editor. `dragSort.js` = reusable drag-sort (sidebar models). `rag.js` = personal-docs panel (`GET /api/personal`, delete, upload).

---

## The send → stream → render flow (frontend)
1. **Send** (`:229`): guards (compare/streaming/setup/empty/slash) → preset → file upload → FormData (mode chat/agent, web/bash/research/incognito/preset_id) → AI bubble + context-aware spinner → 10s processing probe → `POST /api/chat_stream` (`X-Tz-Offset`).
2. **Reader loop** (`:955`): `TextDecoder` + line split; dispatch by `json.type` — `delta` (accumulate, think-tag detect, render), `tool_start`/`tool_progress`/`tool_output` (agent thread nodes), `agent_step` (new bubble), `doc_stream_*`/`doc_update`/`doc_suggestions` (→ documentModule), `ui_control`, `research_*`, `web_sources`/`rag_sources`/`memories_used`, `attachments`, `compacted`, `message_saved` (wire `dataset.dbId`), `model_fallback`, `teacher_takeover`, `skill_saved`, `[DONE]`, `error`.
3. **Think-blocks** (`:1396`): live `.thinking-section` with timer + whirlpool; closes on `</think>` or `[DONE]`; heuristic detection of Qwen/Gemma untagged reasoning.
4. **Final render** (`:2225`): final markdown + sources/findings; footer; TTS; metrics; continue-merge if `_pendingContinue`; session refresh after 3s (auto-name).

## Slash commands & oddities
Detection: leading `/` or `!`. Setup-mode intercepts non-command input. Skill fall-through pins the skill's markdown to the message. ⚠️ Inline `onclick="window.toggleSources()"` requires the global to exist at load; model-color hash can collide; `_pendingRegenAttachments` module-global; research toggle auto-unchecked after send (frontend-only). SSE contract coupling: `delta.thinking:true` (vLLM), `tool_output.{image_url,screenshot,ui_event}`, `agent_step` ordering determines bubble assignment.

## Cross-references
Backend chat pipeline: [06](06-llm-and-chat-pipeline.md); routes: [10](10-routes-http-api.md); shell/globals: [13](13-frontend-architecture.md). Documents (`doc_stream_*`): [14d](14d-frontend-productivity-apps.md).
