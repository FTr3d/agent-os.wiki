# Continuing-codebase starter

Supersedes the standalone HTML as the implementation starting point, not as evidence of complete product delivery.

Source `/opt/data/agent-os/starter`; distributable `/opt/data/agent-os/agent-os-starter.zip`. React/TypeScript/Vite frontend and Express/TypeScript backend with shared types, filesystem note service and isolated local fixture tasks. Explicit seed; no private X, credentials or live provider integration. Lockfile and GitHub CI included; not pushed/committed. API and frontend loopback-only, production mode intentionally refused until auth/deployment are implemented. Full target CRUD+ remains broader than current initial note CRUD/folder-create slice.

Parent verified npm test: 9 passing tests; npm run build passed; npm audit reported 0 vulnerabilities. Chromium browser created/saved a Markdown note via real API then reloaded and reopened identical content; no page errors; 390px X viewport no document overflow. Desktop X screenshot inspected. Test data isolated in scratch. Test servers stopped. Archive integrity and CI/lockfile inclusion checked; generated builds, node_modules, runtime data and .env excluded.

AGENTS.md creation was blocked by environment policy during child work; no bypass attempted. README contains contributor guidance. There is no authentication; do not expose this starter publicly or point it at private X. Hermes adapter, Calendar, MCP, history, attachments, full folder CRUD and production recovery remain future work.

## Browser-only hosting adapter

**Superseded 2026-12-10 (R20):** this demo adapter is retired as a shipped path — no build selects `VITE_DATA_MODE`, and `src/demo.ts` remains only as the test double. See [18](18-app-shell-minimal-rebuild.md). The historical description follows.

Source implementation now includes an explicit `VITE_DATA_MODE=demo` adapter using versioned, validated localStorage samples. Normal local mode still uses the Express/filesystem API; no automatic fallback. `vercel.json` builds only Vite with this flag into `dist`; no backend, credentials or private X are deployed. All four current surfaces work with samples and are prominently labeled DEMO/browser-only/disconnected. Storage errors preserve data rather than silently reset it. Details and exact Vercel settings: `starter/docs/vercel-preview.md`.

Implementation verification: 23 tests passed (existing filesystem integration plus browser storage, HTTP error handling and demo UI); normal `npm run build` and explicit demo Vite build passed; npm audit reported zero vulnerabilities. Parent browser review and reviewed GitHub push/deployment verification remain pending. The user-supplied Vercel hostname may be a production alias rather than a branch Preview URL; this is not evidence that the unauthenticated real backend is hosted.

## Projects tab (verified implementation)

Branch `feat/projects-tab` in the canonical checkout `/opt/data/agent-os/starter`; head `4e44172` pushed to `origin/FTr3d/agent-os` and matches local. PR **#1** (https://github.com/FTr3d/agent-os/pull/1) is open against `main`, mergeable; `verify`, `Vercel` and Vercel Preview Comments checks pass. Preview: https://agent-os-git-feat-projects-tab-ftr3ds-projects.vercel.app (team SSO). The earlier `feat/projects` worktree was removed and its duplicate local branch deleted; content is preserved by cherry-pick.

Contract: `Project {id,title,outcome,status,taskIds,notePaths,revision,createdAt,updatedAt,archivedAt}` with statuses `planned`/`active`/`paused`/`completed`; Completed requires a nonempty outcome; links are trimmed/deduplicated references (max 200), not existence-checked, so stale references stay visible. Routes: `GET/POST /api/projects`, `PUT/DELETE /api/projects/:id`, `POST /api/projects/:id/tasks` (create Inbox task + link atomically in one request), `POST /api/projects/:id/notes` (create Markdown + link), `POST /api/projects/:id/archive|restore`. Every write bumps revision and `updatedAt`; DELETE requires prior archive and never cascades.

UI: two-pane workspace (filter/search rail + detail) replacing the card grid. Detail owns status segmented control, outcome, next-action callout (first Ready/Doing task), task rows (add/brief/Ready/Start/Complete/unlink, open Work), note rows (create/link/open in X/unlink), 14-day stale hint on Active projects, archive with undo, delete only when archived. Filters: status chips with counts, archived toggle, text search. Note deep-link goes through App (`openNote`) into XWorkspace `requestedPath`.

Verified: `npm test` **29 passed in 5 files** (HTTP contract, add-task/note endpoints, archive/restore/delete guards, full React workspace lifecycle, filters, demo v1→v3, existing suites); `npm run build` passed; `npx tsc --noEmit` clean; demo build passed. Playwright: dark, light, form and 390px mobile with no page errors or overflow; demo artifact shows three sample projects, stale hint and zero `/api` calls. Screenshots: `/opt/data/agent-os/projects-screens/v2-*.png`. No agent, Hermes or provider IDs are involved; no commit merged to `main`.
