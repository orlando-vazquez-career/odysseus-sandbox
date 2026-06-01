# 13 — Frontend Architecture (`static/`)

> The vanilla-JS SPA shell: no framework, no build step. How scripts load and communicate, the window/tile/modal system, theming via CSS custom properties, and the PWA. Per-feature modules are in [14a](14a-frontend-chat-and-models.md)–[14e](14e-frontend-panels-and-settings.md).

**Files covered:** `static/index.html`, `login.html`, `landing.html`, `manifest.json`, `sw.js`, `static/style.css` (characterized), `static/lib/*` (vendored), and core JS: `MODULE_SUMMARY.md`, `init.js`, `storage.js`, `ui.js`, `modalManager.js`, `modalSnap.js`, `tileManager.js`, `windowDrag.js`, `sidebar-layout.js`, `section-management.js`, `group.js`, `spinner.js`, `theme.js`, `keyboard-shortcuts.js`, `markdown.js`, `langIcons.js`, `censor.js`, `providers.js`.

---

## Overview

A single-page app served by FastAPI. **No framework, no bundler, no import maps.** All modules load as native `<script type="module">` tags in a fixed order at the bottom of `index.html`. Cross-module communication is two-fold: ES6 `import` for tight coupling, and `window.*` globals (`window.chatModule`, `window.modelsModule`, `window.syncRailSide`, `window.styledConfirm`, …) for loose coupling — modules attach themselves to `window` on init, and `app.js` (loaded last but one) wires everything together by passing dependency bags to each module's `init()`. A 33,000-line `style.css` handles all styling/theming through CSS custom properties set on `:root` by `theme.js`. The layout is a flex row: icon-rail + collapsible sidebar + `<main>`; on mobile (≤768px) the sidebar becomes a bottom sheet. A floating-window subsystem (`modalManager` + `tileManager` + `modalSnap` + `windowDrag`) gives every tool modal minimize/restore, 9-zone tiling snap, and edge docking. A service worker (`sw.js`) makes it an installable PWA with network-first JS/CSS caching.

---

## `index.html` structure
- **`<head>`** — inline pre-paint theme script (reads `localStorage['odysseus-theme']`, sets all `--*` vars + derives syntax colors via HSL before first paint to prevent flash); per-route favicon injection; `highlight.min.js` deferred; KaTeX/Mermaid lazy; self-hosted Inter `@font-face`; `style.css`; `modulepreload` hints.
- **`<body>` panels** — `#app-loader` (ASCII wave), `#memory-modal` (4 tabs), `#theme-modal`/`#theme-popup`, `.icon-rail#icon-rail`, `<nav#sidebar>` (sessions/email/models/tools/user-bar), `<main#chat-container>` (top-bar, `#welcome-screen`, `#chat-history`, `#attach-strip`, input bar with model picker + toggles + send), `#settings-modal` (left-nav: Add Models/AI Defaults/Search/Integrations/Email/Reminders/Appearance/Shortcuts/Account + admin: Agent Tools/Users/System), `#search-overlay` (Ctrl+K), `#toast`.
- **Script load order** (bottom of body): `storage → ui → markdown → dragSort → sessions → memory → skills → tourHints → tourAutoplay → fileHandler → voiceRecorder → models → rag → presets → search → spinner → tts-ai → document → gallery → chatRenderer → codeRunner → chatStream → chat → cookbook → search-chat → compare/index → theme → censor → settings → admin → assistant → app.js → init.js`. SW registration last.
- **Boot:** modules self-init on import; `app.js` wires cross-module listeners + calls each `init(API_BASE)`; `init.js` runs last (composer-restore guard, user-switch security wipe via `/api/auth/status`, sidebar restore, resizable-sidebar drag, mobile keyboard handling).

---

## Per-file (core/shell modules)

| File | Role | Key globals / notes |
|---|---|---|
| `storage.js` | localStorage wrapper | `KEYS` constants, `getJSON/setJSON`, `getToggle`; default `Storage` export |
| `ui.js` | toasts, scroll, modals, **global Escape arbiter** | `showToast`, `styledConfirm/Prompt` (Promise-based, on `window`), `autoResize`, `debounce`, `el`, `esc`; capture-phase ESC priority chain; mobile swipe-dismiss with carve-outs |
| `init.js` | post-module init | `GET /api/auth/status`; sets `--icon-rail-w`/`--sidebar-w`; resizable sidebar; ⚠️ calls `window.syncRailSide` (order dependency) |
| `modalManager.js` | open/minimize/close lifecycle | `register/toggle`, monotonic z (`_modalTopZ=300`), dock memory; `odysseus:modal-opened` event |
| `modalSnap.js` | left/right edge docking | sets `--right-dock-w`/`--left-dock-w` + `body.{left,right}-dock-active`; auto-collapses sidebar if chat <380px |
| `tileManager.js` | 9-zone desktop tiling | `previewZoneAt`/`snapModalToZone`; `#tile-ghost` preview; mobile excluded |
| `windowDrag.js` | shared drag-to-move | `makeWindowDraggable(modal, opts)`; snap-to-top fullscreen; delegates dock to modalSnap |
| `sidebar-layout.js` | rail/hamburger/backdrop | `syncRailSide` → `window.syncRailSide`; shift-click swaps sidebar side |
| `section-management.js` | sidebar section collapse/reorder | ⚠️ uses key `'section-collapsed'` (≠ `Storage.KEYS.SIDEBAR_COLLAPSED='sidebar-collapsed'`) |
| `group.js` | multi-model group chat | parallel/round-robin; `window.modelsModule`; `setTimeout(500)` init |
| `spinner.js` | ASCII/canvas spinners | `Spinner` class (spinner/wave/sinewave/whirlpool) |
| `theme.js` | full theming engine | 16 preset themes; `applyColors`/`applyFontDensity`/`applyBgPattern`/`applyFrostedGlass`; `PUT/GET /api/prefs/theme`, custom themes; `deriveSyntaxColors` (HSL) |
| `keyboard-shortcuts.js` | dynamic keybinds | `_defaultKeybinds`, `window._odysseusKeybinds`; loads from `/api/auth/settings` |
| `markdown.js` | md→HTML for chat | `hasUnclosedThinkTag`, `normalizePlainThinking`, `safeLinkUrl`; hljs/KaTeX/Mermaid integration |
| `langIcons.js` | language SVG icons | `ICONS` map |
| `censor.js` | sensitive-info blur | 10 regex patterns (emails/keys/tokens/IPs); `GET /api/auth/features` (`sensitive_filter`); MutationObserver on `#chat-history` |
| `providers.js` | provider logos | `providerLogo(modelId)` → SVG (used across chat/compare) |

---

## Theming & CSS (`style.css`)
33,000+ lines, single file (the ROADMAP's "Calypso's island"). Core palette on `:root` (`--bg`, `--fg`, `--panel`, `--border`, `--red`, semantic colors, `--hl-*` syntax tokens). Runtime overrides set by `theme.js` (bubble/sidebar/input/code vars), `init.js` (layout widths), `modalSnap.js` (dock widths), bg-effect vars. Themes are applied by **direct `:root` style mutation** (not class toggling); a `:root.light` block exists as static fallback. Mobile breakpoints: primary `max-width:768px` (40+ uses), plus 820/640/520/460 and short-viewport `max-height` rules; `prefers-reduced-motion` honored; print styles present. `body.theme-frosted` adds `backdrop-filter` blur; `density-compact/spacious` classes scale spacing. Organization (by section): vars/reset/base → drag-drop/controls/themes/compare → components (sessions/markdown/agent UI/tool output) → mobile → research/syntax → modals (preset/memory/skill/document) → tool modals (notes/tasks/calendar/gallery/email/library).

## `static/lib/` (vendored)
`docx.umd.min.js` (~20k lines, DOCX), `highlight.min.js`, `html2pdf.bundle.min.js`, `mammoth.browser.min.js`, `xlsx.full.min.js`, `qrcode.min.js`. (KaTeX/Mermaid load from CDN, not vendored.)

## Module loading & globals
- **ES6 modules** (browser-deferred). **`window.*` globals** are the primary loose-coupling bus (`chatModule`, `modelsModule`, `presetsModule`, `uiModule`, `syncRailSide`, `styledConfirm`, `_odysseusKeybinds`, `toggleSources`, …).
- **`CustomEvent` bus:** `odysseus:modal-opened`, `odysseus-sensitive-blur-change`, `odysseus:model-picked`, `odysseus-integrations-changed`.
- **`MODULE_SUMMARY.md`** documents only ~11 of ~30 modules — **stale**.

## PWA
- **`manifest.json`** — `standalone`, icons 192/512, `theme_color` hardcoded `#282c34` (not dynamic). `index.html` swaps in a per-route Blob manifest so bookmarking `/calendar` installs a calendar-icon PWA.
- **`sw.js`** (`odysseus-v326`): install precaches ~55 URLs (resilient per-URL), `skipWaiting`; activate purges old caches + `clients.claim`; fetch — `/api/*` passthrough, HTML stale-while-revalidate, JS/CSS **network-first**, other static cache-first.

## Cross-references & oddities
- Wires every feature module (chat [14a](14a-frontend-chat-and-models.md), compare/cookbook [14b](14b-frontend-compare-and-cookbook.md), editor/gallery [14c](14c-frontend-image-editor-and-gallery.md), productivity [14d](14d-frontend-productivity-apps.md), panels/settings [14e](14e-frontend-panels-and-settings.md)).
1. **Two stacking systems** (`ui.js` z=1000 ESC arbiter vs `modalManager` z=300) — uncoordinated.
2. **Duplicated logic**: HSL syntax derivation + per-route favicons exist in both the inline `<head>` script and `theme.js`; dock logic in both `tileManager` and `modalSnap`.
3. **`window.syncRailSide` order dependency** between `sidebar-layout.js` and `init.js`.
4. **`section-collapsed` vs `sidebar-collapsed`** key mismatch.
5. **Hidden/dead UI** preserved to avoid null-derefs: TTS button, image-gen admin card, research toggle, group-chat menu entry.
6. `MODULE_SUMMARY.md` materially out of date.
