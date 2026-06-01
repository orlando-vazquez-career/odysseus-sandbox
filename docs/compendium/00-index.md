# Odysseus — Technical Compendium

```
 ⊹ ࣪ ˖ ૮( ˶ᵔ ᵕ ᵔ˶ )っ   A complete, file-referenced technical reference for Odysseus v1.0
```

A self-hosted AI workspace (FastAPI + vanilla-JS). This compendium documents **everything in the project as of this fork** — organized by layer/subsystem, with per-file references and `path:line` citations throughout. Built to internalize the codebase and serve as a durable reference.

> **Scope:** ~420 files · ~70.8k lines Python · ~121.9k lines JS · 33k-line CSS. Reflects the repo at commit `051751a` (pre-community-PRs fork).

---

## Document map

| # | Document | Covers |
|---|---|---|
| 01 | [Overview & Architecture](01-overview-and-architecture.md) | What it is, philosophy, features, layered architecture, runtime topology, lifecycles, cross-cutting facts |
| 02 | [Infrastructure & Deployment](02-infrastructure-and-deployment.md) | Docker/compose, entrypoint, `.env` (all vars), requirements, setup.py, bundled services, file inventory |
| 03 | [Bootstrap & App Entry](03-bootstrap-and-app-entry.md) | `app.py`, initializer/helpers, middleware stack, 39 routers, startup background tasks |
| 04 | [Core Layer](04-core-layer.md) | `core/`: auth, DB engine/migrations, middleware, session_manager, atomic_io, exceptions |
| 05 | [`src/` Foundation](05-src-foundation.md) | config/settings, secrets, rate limiter, event bus, endpoint resolver, auth helpers; `src`↔`core` dup |
| 06 | [LLM & Chat Pipeline](06-llm-and-chat-pipeline.md) | Provider abstraction, chat handler/processor, streaming, compaction, prompt-security |
| 07 | [Agent & Tools](07-agent-and-tools.md) | Agent loop, tool catalog, parsing/schemas/security, MCP manager, built-in actions |
| 08 | [Memory, RAG & Search](08-memory-rag-search.md) | Memory tiers, vector store, embeddings, the disabled RAG, web search pipeline |
| 09 | [`src/` Feature Modules](09-feature-modules-src.md) | Deep Research, documents/PDF, uploads, scheduler, bg jobs, caldav, email-parse, webhooks, teacher |
| 10 | [Routes / HTTP API](10-routes-http-api.md) | All ~47 route modules, endpoint tables, auth gating, security notes |
| 11 | [Services Layer](11-services-layer.md) | Skills system, hwfit/Cookbook, stt/tts; `src`↔`services` duplication; dead facades |
| 12 | [MCP Servers](12-mcp-servers.md) | email/image_gen/memory/rag stdio servers + browser; how they bypass HTTP |
| 13 | [Frontend Architecture](13-frontend-architecture.md) | Vanilla-JS module system, shell/modals/tiling, theming/CSS, PWA |
| 14a | [Frontend: Chat & Models](14a-frontend-chat-and-models.md) | chat.js, streaming render, slash commands, model picker, voice/TTS |
| 14b | [Frontend: Compare & Cookbook](14b-frontend-compare-and-cookbook.md) | Blind compare harness; Cookbook scan/download/serve/diagnose |
| 14c | [Frontend: Image Editor & Gallery](14c-frontend-image-editor-and-gallery.md) | Canvas editor (layers/masks/tools/AI), gallery, drafts |
| 14d | [Frontend: Productivity Apps](14d-frontend-productivity-apps.md) | Documents, notes, tasks, calendar, email |
| 14e | [Frontend: Panels & Settings](14e-frontend-panels-and-settings.md) | Memory/skills, settings, sessions sidebar, research panel, admin, tours |
| 15 | [Scripts & Tooling](15-scripts-and-tooling.md) | `odysseus` CLI (20 cmds), diffusion server, migrations, demo email |
| 16 | [Tests & Quality](16-tests.md) | pytest suite, security/ownership invariants, coverage map, Antithesis fuzz |
| 17 | [Data Model & Conventions](17-data-model-and-conventions.md) | Canonical 24-table schema, `data/` layout, security model, glossary, conventions |

---

## Repository map

```
odysseus/
├─ app.py                      FastAPI entry                                  → 03
├─ core/        (9)   auth.py · database.py(24 tables) · models.py · middleware.py · session_manager.py · atomic_io.py · constants.py · exceptions.py   → 04, 17
├─ src/         (77)  llm_core · chat_* · agent_loop · tool_* · mcp_manager · memory* · embeddings · rag* · search/ · deep_research · document_* · pdf_* · task_scheduler · bg_* · caldav_sync · webhook_manager · settings · config · endpoint_resolver · …   → 05–09
├─ routes/      (47)  auth · session · chat · history · document · email · calendar · note · task · model · cookbook · compare · research · memory · skills · gallery · mcp · webhook · shell · stt · tts · upload · vault · backup · admin_wipe · …   → 10
├─ services/    (37)  memory/ (incl. SKILLS) · search/ · hwfit/ (Cookbook) · stt/ · tts/ · research/ · docs/ · youtube/ · shell/ · faces/   → 11
├─ mcp_servers/ (6)   email_server · image_gen_server · memory_server · rag_server · _common   → 12
├─ static/      (150) index.html · app.js · style.css(33k) · js/ (chat, compare/, cookbook*, editor/, document, notes, tasks, calendar, email*, settings, admin, sessions, research/, memory, skills, …) · lib/ · fonts/   → 13–14e
├─ scripts/     (37)  odysseus + 19 odysseus-* CLIs · diffusion_server · hf_download · migrations · demo_email/ · _completion/   → 15
├─ tests/       (18)  pytest + bombadil-spec.ts   → 16
├─ config/ · docker/ · Dockerfile · docker-compose.yml · requirements*.txt · setup.py   → 02
└─ data/        (gitignored)  app.db · auth.json · sessions.json · memory.json · settings.json · uploads/ · chroma/ · skills/ · deep_research/ · …   → 17
```

---

## Reading guides

- **New to the project?** → [01 Overview](01-overview-and-architecture.md) → [03 Bootstrap](03-bootstrap-and-app-entry.md) → [04 Core](04-core-layer.md) → [17 Data Model](17-data-model-and-conventions.md).
- **Understanding a chat/agent turn?** → [06 LLM & Chat](06-llm-and-chat-pipeline.md) → [07 Agent & Tools](07-agent-and-tools.md) → [14a Frontend Chat](14a-frontend-chat-and-models.md).
- **Working on an endpoint?** → [10 Routes](10-routes-http-api.md) → the relevant `src/`/`services/` doc → [17](17-data-model-and-conventions.md).
- **Frontend work?** → [13 Frontend Architecture](13-frontend-architecture.md) → the relevant 14x doc.
- **Security review?** → [16 Tests](16-tests.md) (the de-facto spec) → [17 §Security](17-data-model-and-conventions.md) → [10 §Oddities](10-routes-http-api.md) → `SECURITY.md`.
- **Self-hosting/ops?** → [02 Infra](02-infrastructure-and-deployment.md) → [15 Scripts](15-scripts-and-tooling.md) → `README.md`/`ROADMAP.md`.

---

## Conventions used in this compendium
- `path:line` citations point at the repo as of this fork. **Recalled facts can drift** — verify a file/line still exists before relying on it for a change.
- **"⚠️"** flags an oddity, risk, dead code, or known bug surfaced during the read (not necessarily a defect to fix — often just a sharp edge to know about).
- Each doc ends with **Cross-references** and **Oddities / risks**.
- The two most important recurring themes: **`src/` vs `core/` divergence** and **`src/` vs `services/` duplication** — both explained in [05](05-src-foundation.md) and [11](11-services-layer.md).

## How this was produced
Built by exhaustively reading the codebase in parallel (one reading pass per subsystem) and synthesizing per-layer documents. Coverage spans all 420 source files across `core/`, `src/`, `routes/`, `services/`, `mcp_servers/`, `static/`, `scripts/`, and `tests/`. The `data/` runtime contents are documented structurally (gitignored, not read).
