# Integration evidence and limitations

Evidence below comes from this conversation's source inspection and user-run probes, not a fresh reproduction by every future agent.

## Hermes
Target `https://ohr-fred-1228--dash.agents.nousresearch.com`; public status reported v0.23.6 during investigation. Recheck on implementation: managed versions may change.

**Verified via user-run Omarchy output:** native PKCE login and bearer REST access; status, profiles, active profile, sessions, cron jobs, boards, board, assignees, workers, stats and diagnostics all returned 200. Tokens stay outside vault/repo in local app configuration.

**Verified:** `/api/auth/ws-ticket` ticket works with `/api/ws?ticket=...`. `gateway.ready` received; `session.list` and `profiles.list` succeeded. `runtime.describe` returned -32601 unknown method. Do not use it as a dependency. Proposed capability detection via `gateway.capabilities` has not been demonstrated by supplied output.

**Verified partial execution:** session create → prompt.submit → events → message.complete → cleanup. Turn took 5.1s and ended `status=error`, with a reply beginning “You've hit your dail”. Consistent with daily quota exhaustion; no successful model reply demonstrated. `message.complete` means termination, not success. Error notification was observed. Streaming success, approvals, interruption and reconnect recovery are NOT yet verified.

**Verified Kanban fixture writes:** create board without switching; unassigned task create, comment, priority, block, unblock, ready, done with summary, read task/log and archive board. `todo → done` returned 409. `ready → done` without result/summary returned 400; with summary returned 200. Live events observed: created, commented, reprioritized, blocked, status, completion_blocked_empty_result, completed.

**Source-inspected, not full runtime verification:** session create/resume/history/interrupt/steer; prompt submit; approvals; request answering; event replay; job mutations. Source `hermes_cli/kanban_db.py::complete_task` accepts running/ready/blocked/review, gates dependencies and live claims. Do not infer all workflow behavior from successful HTTP status or allow arbitrary board-state changes.

## X scan
User supplied scan of `/home/ftr3d/X-canonical/`: 33,434 files, 9,810 Markdown files, many code/dependency files; 1,976 duplicate Markdown basenames. Simple regex estimate of unresolved wikilinks was 1,638, NOT validated broken links. No private note content received.

Scanner missed some dependency exclusion categories, used simplified matching and suppressed traversal errors. Plugin enabled flags do not establish active sync. Missing .stversions does not establish no backups. Treat scan as rough sizing, not a clean inventory.

## Ingestion sources (updated)
- **Hermes local/cloud share one schema.** Verified on the hosted instance: `$HERMES_HOME/state.db` has `sessions` (id, source, chat_type, model, cwd, git_branch, title, last_activity_at, message_count, tokens, cost, archived, …) and `messages` (id, session_id, role, content, tool_name, tool_calls, timestamp, display_kind, reasoning, …), plus FTS tables. Hosted Hermes additionally exposes the same data over REST (`/api/sessions`, `…/messages`, `…/timeline`) — already exercised. So one normalizer serves cloud and local.
- **Hosted schema re-verified during v1 build (read-only, aggregates only):** sessions has 67 columns including `started_at`, `ended_at`, split `input_tokens`/`output_tokens`, no single `tokens` column; messages has 30 columns with no `complete_status`/`status`, but `display_kind` values include `failed_turn` and `finish_reason` includes `stop`. 12 sessions / 1,992 messages (user 67, assistant 871, tool 1,054). Adapter run produced 67 turns (59 completed, 6 failed, 2 unknown), 1,058 tool calls, 1,082 tool results, 476 reasoning items. Token totals are summed from input+output.
- **Codex schema verified.** Three tables matter: `state_5.sqlite:threads` (93 rows — title, model, cwd, git_branch, tokens_used, archived, updated_at_ms, project_id, first_user_message, preview), `thread_history_1.sqlite:thread_items` (44,868 rows — `item_json` holds the content, typed by `item_type`, keyed by thread_id/turn_id), and `thread_turns` (893 rows — `status`, `error_json`, `started_at`, `completed_at`, duration). Rollout JSONL files referenced in `threads.rollout_path` have been pruned after the `legacy_to_paginated_v1` migration, so **SQLite is now the source of truth**, not files.
- **Codex is richer than Hermes on outcome**: `thread_turns.status` records per-turn `completed` / `interrupted` plus `error_json`, whereas Hermes only gives `message.complete.status`. `goals_1.thread_goals` even records `usage_limited` — the same quota failure seen on the Hermes side.
- **Codex ingestion constraints**: `item_json` is opaque and typed — parse per `item_type`, tolerate unknown types, paginate per thread (≈482 items/thread average), read-only and incremental. Ignore `logs_2`, `memories_1` (empty), `queue_1`; never scan `.tmp/plugins`.
- **Probe caveat**: the probe's `time_span` heuristic matches any column containing "at", so it picked `thread_turns.status`. Ignore that one field; the real times are `started_at` / `completed_at`.
- **Hermes column drift**: cloud `sessions` has `prompt_cache_clock` which local lacks; otherwise the shapes match. Adapters must select explicit columns and tolerate missing ones — never `SELECT *`.
- **Signal from real data**: local Hermes holds 6 sessions / 432 messages split user 25, assistant 185, tool 222 — roughly half the rows are tool traffic. Sessions are work logs, not conversations, so proposals must be built from user/assistant turns with tool activity summarised, never dumped verbatim into notes.
- **ChatGPT and Dots**: no programmatic history; paste/export only. Excluded from v1.
- Ingestion is read-only over source stores; raw transcripts are never copied into X or Git — only extracted references and summaries reach notes.

## Write policy (user decision: permission-gated)
Grants are explicit and revocable, not implied by "connected". Model: principal × scope × verbs × binding, default deny for agents.

- **Principal** — `agent:<runtime>:<profile>` (hermes-cloud, hermes-local, codex, later others); `user` is full.
- **Scope** — workspace + path globs (`journal/**`), plus optional single-note or task/session binding.
- **Verbs** — `read`, `propose`, `append`, `write`, `delete`, `rename`.
- **Binding** — a grant applies globally, per session, or per task; most specific wins; any conflict resolves to deny.
- **Enforcement** — one chokepoint in the write path; the UI shows the effective permission before an agent acts; ungranted edits return a proposal instead of a write.
- **Audit** — every write records principal, session, grant, revision before/after.

Prior spikes were written under `/workspace/agent-os`; this location is not guaranteed durable across machine restart. This wiki is under `/opt/data`. User holds downloaded copies of connection and vault probe scripts. Existing spike code is experimental: handwritten WebSocket transport, limited validation, incomplete mutation read-back; do not ship as production backend.

## Still unverified
Successful model output; server-enforced Chat capability bounds; approval/clarify UI semantics; cancellation; replay gaps and deduplication; token refresh under failure; job CRUD/run/cancel; Calendar OAuth and conflicts; agent-facing app API/MCP; vault concurrent writes/restore; remote deployment.
