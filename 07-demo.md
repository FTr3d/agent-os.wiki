# Interactive demo v1

Artifact: `/opt/data/agent-os/demo/agent-os-demo.html`.

Self-contained offline HTML/CSS/JavaScript interaction demo, not production code and not a live Hermes client. All data is clearly labelled sample/simulated and persists in browser localStorage. No API, MCP, authentication, actual X filesystem or Google synchronization is implemented.

Primary surface: Operate, with monitoring on Today and inspection in Work/X. Dark default, optional light, subdued blue/purple identity and independent semantic colours.

Implemented demo paths: task capture → ready → simulated Work → reviewed Markdown output and task outcome; scripted Chat → editable handoff → simulated Work; note create/edit/save/basic preview/rename/move/trash/restore/history; sample event draft; profile inspection and sample job toggle; search and state export/reset. Folder create is illustrative; full recursive folder CRUD, attachments, link rewrites and concurrency protection are not implemented.

Verification: Chromium automated interactions passed for task flow, output creation, note editing, escaped HTML preview, trash/restore, reload persistence, Chat handoff, sample event creation and theme switch. No page errors. Mobile Today tested at 390px with no document overflow; primary desktop screenshot inspected at 1440px. Not a full accessibility/security audit or every-route mobile audit.

Visual audit: no full-surface gradients, accent rails, stat monuments, icon grids or centered marketing composition. User-specified blue/purple used deliberately; small flower-inspired brand mark. Platform sans selected for offline portability. No claim of finished comparative research.

**Retired as a shipped path (2026-12-10, ruling R20).** The app's `VITE_DATA_MODE=demo` selection is gone: `isDemo` is constant `false`, `vercel.json` no longer builds sample data, and the DEMO badge is removed. The HTML artifact above and `starter/src/demo.ts` survive as a design artifact and as the in-memory API double the tests import directly — neither is reachable from a build. See [18](18-app-shell-minimal-rebuild.md).

Use as a design conversation artifact. Never put private vault data or credentials into this demo. localStorage is not backup or durable hosted X.
