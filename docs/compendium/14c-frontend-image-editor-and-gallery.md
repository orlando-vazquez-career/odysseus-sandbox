# 14c — Frontend: Image Editor & Gallery

> A full in-browser Photoshop-like editor (layers, masks, transforms, filters, AI inpaint/rembg/upscale/harmonize) plus the photo gallery. ~50 files under `static/js/editor/` orchestrated by `galleryEditor.js`.

**Files covered:** `gallery.js` (~2691), `galleryEditor.js` (~3602), `editor/state.js`, and the editor subtree: `canvas-*`, `layer-*`, `history-panel`, `mask-utils`, `harmonize-masks`, `composite-helpers`, `stroke-pipeline`, `snap`, `tools/*`, `filters/*`, `fx/*`, `build/*`, `ai-*`, `wire-*`, `keyboard-shortcuts`, `clipboard-and-drop`, `slider-ux`.

---

## Overview
The editor is canvas-based with an unlimited layer stack, non-destructive per-layer adjustments (B/C, H/S, Levels, Color Balance), mask sub-layers, and tools (Move/Crop/Transform/Brush/Eraser/Clone/Lasso/Wand/Flood-fill). Four AI flows hit the backend image endpoints. Architecture separates **shared state** (`editor/state.js`), **tool logic** (factory functions in `tools/`), **UI construction** (`build/`), **AI wiring** (`ai-*.js`), and **event/panel wiring** (`wire-*.js`). `gallery.js` is the photo library (albums, tags, EXIF, favorites, AI tagging, bulk upload); it launches the editor via `openEditor()` in `galleryEditor.js`. Drafts persist server-side (`/api/editor-drafts`, debounced 800ms).

---

## Architecture & state model
**`editor/state.js`** — single exported `state` object (migrated from ~110 module `let`s so tool modules can mutate across ES boundaries). Slices: transform (`transformActive`, `transformPending*`), wand (`wandMask`, `wandTolerance`), brush/eraser/clone (`brushSize`, `cloneSource*`), inpaint/mask (`maskCanvas`, `compositeMaskUnion`, `rembgLive*`), document (`layers[]`, `activeLayerId`, `tool`, `zoom/pan`, `imgWidth/Height`, `layerOffsets` Map), undo (`undoStack`/`redoStack`, `MAX_HISTORY=20`), draft (`draftId`, `persistTimer`).

**Compositing** — `composite()` (`galleryEditor.js:524`): clear → checkerboard → walk layers bottom-up (`_renderLayerWithAdjLayers` resolves adjustment stack, `drawImage` at offset with layer alpha) → mask union overlay (`lighter` → `source-in` tint) → overlay passes (transform handles, lasso, crop, snap guides, wand tint). Adjustments: fast path (B/C/H/S) via CSS `filter`; slow path (Levels/Color Balance) via per-pixel LUT cached in `layer._adjCache`.

**Undo/history** — `_saveState(label)` snapshots all layers as `ImageData` (+masks, wand mask, dims, adjLayers JSON); `history-panel.js` shows a labeled timeline; `jumpToHistory(offset)` chains undo/redo.

## Tool system
Tools are factory functions returning `begin/drag/end`, reading/writing `state` directly; dispatched by `state.tool` in `galleryEditor.js`. Tools: **Move** (snap via `snap.js`), **Crop** (`_applyCrop` slices each layer), **Transform** (`transform-session/handles/drag` — non-destructive re-render from `transformOrigCanvas`), **Brush/Eraser/Inpaint** (`stroke.js`→`stroke-pipeline.strokeTo`, soft radial alpha), **Clone** (aligned-mode stamps from frozen snapshot), **Lasso** (freehand polygon + feather/grow), **Wand** (`flood-fill` BFS, replace/add/subtract), and mask-targeting variants. `build/*` builds toolbar/topbar/controls/right-panel/popups (pure DOM). `wire-*.js` binds events (topbar/menus/overflow, import, inpaint-controls, selection-controls, merge-buttons). `keyboard-shortcuts.js` = full shortcut table (V/B/E/L/W/M/T/K, Ctrl+Z, [ ], etc.).

## AI integrations
- **`ai-inpaint.js`** — `POST /api/image/inpaint` with `{image, mask(dilated padPx), prompt, strength, _endpoint, _model}`. Builds union mask, dilates buffer, flattens layers, creates `Inpaint:` layer, post-gen feather/edge sliders. Remove/outpaint variants (OpenAI vs SDXL branch by URL string).
- **`ai-rembg.js`** — `POST /api/image/remove-bg` (+ optional `hint_mask`); auto-hides underlying layers; sharpen via `/api/image/sharpen`.
- **`ai-models.js`** — `GET /api/model-endpoints`; populates gen/inpaint/tool model selects; `modelCaps` heuristic classification; "+ Serve in Cookbook" sentinel.
- **`ai-tool-runner.js`** — generic `createApplyImageTool` (sharpen/harmonize/upscale/style/rembg): flatten → `POST <endpoint>` → new layer.
- **`ai-tools-misc.js`** — Harmonize (`/api/image/harmonize`, body/seam masks from `harmonize-masks.js`), canvas upscale (in-browser bicubic), AI upscale (`/api/image/upscale-local`, Real-ESRGAN), Style transfer (`POST /api/gallery/style-transfer`, **FormData multipart** — inconsistent with others' JSON).

## Gallery (`gallery.js` + `galleryEditor.js`)
**`gallery.js`** — library browsing: `GET /api/gallery/library` (paginated, sort/filter/album/favorites/shuffle-seed), albums CRUD, `PATCH/DELETE /api/gallery/:id`, favorite, ai-tag(-batch), bulk upload (concurrency 4, `POST /api/gallery/upload`), drag-drop (folders→albums via `webkitGetAsEntry`), editor-drafts list (`/api/editor-drafts`), detail view (EXIF/GPS/tags/rotate via PATCH/next-prev). Stale-while-revalidate grid; domino-in animation. ⚠️ `#gallery-detail-face-overlay` is a stub (no client-side face detection).

**`galleryEditor.js`** — `openEditor(imageUrl, imageId, presetSize, name, draftId)` (`:3483`): reset → `_buildEditor` → load draft/blank/image. Draft persistence (`:753`, debounced 800ms, PUT/POST `/api/editor-drafts`, layers as PNG dataURLs, thumbnail). Save paths: `POST /api/gallery/:id/replace` (JPEG/PNG `toBlob`), export to gallery (`POST /api/gallery/upload`), download PNG, `.geproj.json` project file. ⚠️ `closeEditor` guarded by `window.__galleryAllowCloseEditor`.

## Per-group breakdown
- **Coordinate/canvas:** `canvas-coords.js` (client→canvas px), `canvas-events.js` (mouse/touch/pinch/pan), `canvas-transforms.js` (`rotateAll`/`flipAll`).
- **Mask/composite:** `mask-utils.js` (`dilateMask`, `applyInpaintFeather`), `composite-helpers.js` (`buildThumbnail`, `buildMergedMaskCanvas`), `harmonize-masks.js` (`seamMask`, `layerBodyMask`), `checkerboard.js`.
- **FX:** `fx/pixel-pass.js` (`applyAdjustment` LUTs), `fx/filter-string.js`, `fx/adj-popup.js` (per-type adjustment popups + histogram), `fx/histogram.js`, `layer-helpers.js` (pure helpers).
- **Filters:** `filters/blur.js` (gaussian/zoom/motion), `filters/edge-feather.js` (chamfer distance transform).
- **Layers/history:** `layer-panel.js` (drag-sort rows, opacity, FX, mask, merge), `history-panel.js`.
- **Snap/sliders:** `snap.js` (`computeSnap`, 6/zoom px), `slider-ux.js`, `stroke-tool-sliders.js`.

## Cross-references & oddities
Backend: gallery/image routes → `routes/gallery_routes.py` (note `/api/image/*` is **unauthenticated + SSRF-prone**, [10](10-routes-http-api.md)). Diffusion server: `scripts/diffusion_server.py` ([15](15-scripts-and-tooling.md)).
1. **Backend coupling embedded in client** (`ai-inpaint.js` detects `api.openai.com` in URL string; `ai-models.js` regex model classification).
2. **Dead code:** inpaint-prompt popup, text tool (comments retained).
3. **`layerOffsets` is a Map**, not on the layer object — callers must resolve.
4. **Draft persistence bakes pixels** — adjLayers + mask sub-layers are NOT saved (round-trip loses FX/masks).
5. **Style transfer uses multipart** while other AI tools use JSON.
6. **`openEditor` returns Promise sometimes, undefined otherwise** (await works for blank, not image edits).
7. Editor flagged as rough in ROADMAP (popups/positioning in transformed modals).
