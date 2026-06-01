# 14d — Frontend: Productivity Apps (Documents, Notes, Tasks, Calendar, Email)

> Five vanilla-JS apps. The **document editor** is the hub (receives AI doc-stream SSE + suggestions); email/document are tightly coupled at the "open reply draft" boundary.

**Files covered:** `document.js` (~8606, largest JS file), `documentLibrary.js` (~3138), `notes.js` (~4767), `tasks.js` (~2381), `calendar.js` (~3154) + `calendar/{reminders,utils}.js`, `emailInbox.js` (~1122), `emailLibrary.js` (~4425) + `emailLibrary/{signatureFold,state,utils}.js`, `signature.js`.

---

## Overview
The **document editor** (`document.js`) is a multi-tab side panel receiving AI content via `streamDocOpen`/`streamDocDelta`/`streamDocFinalize`/`handleDocUpdate` (SSE `doc_*` events from [14a](14a-frontend-chat-and-models.md)) and agent edits via `handleDocSuggestions` (inline cards) + diff-mode review. **Notes** = Keep-style cards with reminders (browser + email via `/api/notes/fire-reminder`). **Tasks** = scheduled LLM/research/action jobs across cron/event/webhook triggers. **Calendar** = month/week/year/agenda backed by CalDAV. **Email** = threaded reader + AI triage/reply, opening `language:email` documents in the editor.

---

## Document editor (`document.js`)
**State:** `docs` Map (docId→doc), `activeDocId`, `_diffChunks`, `_streamDocId`, `_activeSuggestions`, `_pdfPaneFieldsByDoc`. **Lifecycle:** `createDocument`/`loadDocument`/`switchToDoc`/`injectFreshDoc` (skips GET race after POST, `:5605`); `renderTabs` (drag-reorder, scroll arrows, `:253`); `saveDocument` (debounced 2s, `:7634`); `swapSide`; `openPanel`/`closePanel`.
- **Streaming:** `streamDocOpen(title, lang)` (temp `_streaming_<ts>` id, `:8498`) → `streamDocDelta(content)` (`:8666`) → `streamDocFinalize` (`:8702`); `handleDocUpdate` migrates temp→real id (`:8718`).
- **Suggestions:** `handleDocSuggestions` queues `{id,find,replace,reason}` cards (`:6506`); `_showCurrentSuggestion` (Accept/Skip/Reject); survive tab switch via localStorage.
- **Diff mode:** `enterDiffMode(old,new)` (`:6834`) → `_computeLineDiff` (O(n), no Myers) → per-chunk Accept/Reject → `exitDiffMode`.
- **PDF forms:** `_isFormBackedDoc` detects `<!-- pdf_form_source -->`; **Export modal** (`/api/document/:id/export-pdf/preview` → fields, signature widgets → `GET /export-pdf`); **Live PDF pane** (iframe + absolutely-positioned overlays from markdown annotation comments `% of page`, undo stack). Signatures via `signature.js`.
- **Languages:** `HLJS_TO_DROPDOWN`, `_isRenderLang` (HTML/SVG iframe), `_hasViewToggle` (CSV table / code-runner); auto-detect 500ms after typing.
- **Endpoints:** `GET/POST/PUT /api/document[/:id]`, `/versions`, `/export-pdf[/preview]`, `/render-pdf`, `GET /api/email/accounts`, `POST /api/session`, `/api/upload`.

## Document library (`documentLibrary.js`)
Modal browser (also Chats/Research/Archive tabs). `libraryFetch` (`/api/documents/library`, 20/page, `:289`); `libraryCreateCard`/`libraryExpandCard` (full content, syntax-highlight cap 20KB, PDF iframe for form docs); infinite scroll; bulk select. `_copyChatById` (`/api/history/:id` → `User:/Assistant:` clipboard). Endpoints: library, `GET /api/document/:id`, `/render-pdf`, archive, `DELETE`, `/api/history/:id`, `/api/sessions`.

## Notes (`notes.js`)
Keep-style draggable/dockable window. Notes: `note_type` note/todo/goal, `items[]`, `due_date`, `repeat` (normalized), `color` (preset or `bg:<url>`). **Reminder engine:** 30s `_startReminderLoop`; `_checkReminders` fires overdue → `POST /api/notes/fire-reminder` (+ browser Notification + toast) → `_advanceRecurring` for recurring; 5000-iteration catch-up guard. "Agent" button injects note into chat via `_ensureAgentMode`. Undo stack (20). Color picker w/ custom bg image (`POST /api/upload`). Endpoints: `GET/POST/PUT/DELETE /api/notes`, `/fire-reminder`, `/api/upload`.

## Tasks (`tasks.js`)
Scheduled-task UI. Tasks: `task_type` llm/research/action, `trigger_type` schedule/event/webhook, `schedule` daily/weekly/monthly/once/cron. In-place form (`_showForm`), category chips (`_CATEGORY_MAP` 10 cats), run history, pause/resume/revert, AI draft (`POST /api/tasks/parse`, local→UTC time). `check_email_urgency` reveals `urgent_email_prompt` (stored in `/api/auth/settings`, not the task). Endpoints: full `/api/tasks/*` (CRUD, run, runs, meta, onboarding, parse), `/api/auth/settings`. ⚠️ `409` already-running surfaced; custom time/date pickers (avoid native datetime-local).

## Calendar (`calendar.js` + `calendar/*`)
Month/week/year/agenda. `_fetchEvents` (range-cached pool `_allEvents`, ±2-month prefetch, `:110`); `_syncCaldav` (one pull/load, `:195`); optimistic create/update/delete with rollback; `_render` with stale-token guard; multi-day bars via CSS `--col/--span/--slot`. `_createEventReminder` → `POST /api/notes` (label=calendar, `event_dtstart` UTC). **`calendar/reminders.js`** = separate 60s poller (`GET /api/notes?label=calendar` → fire). **`calendar/utils.js`** = pure date helpers; `_localDateOf` is the tz bridge (Z-suffix→local day, naive→literal). Endpoints: `/api/calendar/{events,calendars,sync}`, `/api/notes`, `/api/upload`. ⚠️ Two reminder pollers (notes 30s + calendar 60s) can double-fire the same note.

## Email (`emailInbox.js` + `emailLibrary.js` + `emailLibrary/*`)
- **`emailInbox.js`** — sidebar list, swipe-to-archive, sender-color avatars, urgency dot (`/api/email/urgency-state`). `_openEmail` builds `language:email` document (reply/reply-all/forward/ai-reply) and `injectFreshDoc`s it. `_refreshUnreadCount` 60s loop. Endpoints: `/api/email/{list,read,folders,archive,delete,mark-*,unflag-spam,urgency-state,ai-reply}`, `/api/notes`, `/api/document`. `window.__odysseusActiveEmailAccount` drives `account_id`.
- **`emailLibrary.js`** — full threaded bubble reader; side-by-side email+document split via `:root` CSS vars + forced `position:fixed` on `#doc-editor-pane` (fragile). Folder/search/filter, multi-account chips, scheduled tab. `_libLoadSeq` race guards. Endpoints: `/api/email/{list,read,folders,search,accounts,scheduled,mark-*,odysseus/reminders}`, `/api/auth/settings`.
- **`emailLibrary/signatureFold.js`** — folds quoted history + signatures into `<details>` (7 strategies incl. per-sender cached signature from the `learn_sender_signatures` task — closes a tasks↔email loop). Multilingual regex; bails >80k chars.
- **`emailLibrary/{state,utils}.js`** — shared `state` singleton; pure helpers incl. `_sanitizeHtml` (DOMParser allowlist, strips script/on*/js:/data:, wraps highlights in `<mark>`), `_senderColor` (dup of emailInbox's).
- **`signature.js`** — canvas signature capture (EMA-smoothed Catmull-Rom + Chaikin); `GET/POST/DELETE /api/signatures`; used by PDF export.

## Cross-references & oddities
Backend: documents [09](09-feature-modules-src.md)/[10](10-routes-http-api.md); email/calendar/notes/tasks routes [10](10); scheduler/caldav/email-parse [09](09).
1. **Email↔Document tightest coupling** (constructor injection + `injectFreshDoc`).
2. **Duplicate reminder polling** (notes 30s + calendar 60s) → possible duplicate `/fire-reminder`.
3. **Duplicate `_senderColor`** (emailInbox vs emailLibrary/utils).
4. **Implicit globals** `window.__odysseusActiveEmailAccount`, `_myEmailAddress`, `_emailUrgencyState`.
5. **PDF annotation coords are % of page** — drift if server re-renders at different size.
6. **Email+document split** bypasses normal layout (most fragile FE coupling).
7. **`check_email_urgency` config global** (one prompt regardless of task count).
