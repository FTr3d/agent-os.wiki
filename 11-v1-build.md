# v1 build — ingestion and review slice

> **Historical checkpoint, not current status.** The branch names, 41-test result and grant-based Review description below describe the earlier ingestion slice. Later work, exact report-time branch/CI state and unresolved gates are recorded in [Workspace UX session](12-workspace-ux-session.md). Do not use this historical green result as present release evidence.

Status: implemented on `feat/ingestion-review` (local commits, not pushed).
Base `main` 4a3f481 plus `feat/projects-tab` 4e44172. Working tree may be ahead;
check `git log --oneline` in `/opt/data/agent-os/starter`.

## What shipped

| Area | Implementation | Evidence |
|---|---|---|
| Contract | `starter/docs/ingestion-contract.md` — ids, status, cursor, dedupe, extraction limits | reviewed in tests |
| Hermes normaliser | flat messages → turns at user boundaries; explicit status or `unknown`; quota → `usage_limited` | synthetic fixtures |
| Hermes local reader | `mode=ro`, explicit columns, per-session cursor, 2k item cap | synthetic SQLite + hosted `state.db` (12 sessions, 67 turns) |
| Hermes cloud reader | `/api/sessions`, `/api/sessions/:id/messages`, defensive shape mapping | mocked payload only |
| Codex reader | `state_5.sqlite:threads`, `thread_history_1:thread_turns/thread_items`, PRAGMA-discovered columns, per-thread pagination | synthetic SQLite |
| Extraction | user/assistant text only; decisions, actions, files, tool counts; no tool output stored | unit tests |
| Proposals | one per session cursor, daily-note target, exact Markdown, apply/reject/rebase | API + UI tests |
| Permissions | default deny, principal × scope × verbs × binding, most-specific, conflict denies, revoke, audit | unit + API tests |
| Workspace | id/name/root/excludes/daily pattern, `AGENT_OS_WORKSPACE`; default `Daily/YYYY-MM-DD.md` | API test |
| Notes | content search, daily note, existing CRUD/conflict lifecycle | UI tests |
| Review UI | rail, filters, source states, digest, proposal text, apply/reject, denial → grant | jsdom + Chromium |
| Auth | optional single-user password, signed HttpOnly cookie, host/origin allowlists, static UI in production | HTTP tests + curl |
| Probe | `npm run probe` prints paths, columns, counts, roles/types — no text | not run on the user's host |

Verified commands: `npm test` → 41 passing across 8 files; `npm run build`
passes; Chromium at 1400 and 390 shows no horizontal overflow; production
`/` + login + authenticated `/api/files` exercised with curl.

## Not verified (needs the Omarchy host)

- Real Hermes cloud payload shapes and token.
- Real Hermes message status fields; absent → turns stay `unknown`.
- Real Codex column drift beyond the verified four.
- Tailnet reachability from the S25; TLS; Obsidian opening generated links.

## Branch plan

One branch currently carries foundation + ingestion + Review because the shared
contract would otherwise be reimplemented twice. When the user approves pushes,
split follow-up screen work by surface:

- `feat/ingestion-review` — this slice (foundation, ingestion, Review, auth).
- `feat/notes-hardening` — real-vault rename/move impact, folder operations.
- `feat/shell-mobile` — sign-out, expiry messaging, 390px detail polish.
- Kanban cards only after explicit approval; record each branch + dependency.
