# Chat-with-agents build record (2026-12-08 → 2026-12-09)

Status: implemented, reviewed, fix-waved, re-reviewed clean. Branch `Agents` (39 commits, `5a1073d..f668786`), PR #2, 669/669 tests across 45 files, `tsc` strict clean. Merge decision pending with the human.

## What was built

Chat-with-agents v1 per spec `starter/docs/superpowers/specs/2026-12-08-agents-chat-design.md` (decisions table there is authoritative) + plan `2026-12-08-agents-chat.md`: config-driven agents (OpenAI-compatible, Hermes cloud/local) + account-proxy agents; chat surface (720px column, session rail, Perplexity-style answer cards with chips sourced only from tool events); Agents config surface; Agent OS-owned transcripts in `chat_sessions`/`chat_messages` stores; native read-only tools (note_search, note_read, date) behind the policy gate with session-bound authorization; env-only keys with status display; intent-before-dispatch turn idempotency; 120s turn deadline; demo twin with full HTTP-contract parity. Two agent kinds replace the Hermes-sole-backend rule (overturned in `01-product.md`, dated 2026-12-08).

## Review history

- 11 task-scoped reviews (each: implementer → reviewer → fix loop; 5 tasks needed fix rounds, all re-reviewed clean).
- Final whole-branch review: NOT ready — 1 Critical (session-bound permission grants bypassed by tool calls) + 9 Important.
- One fix wave (12 commits, single fixer): all re-reviewed; 10/14 ADDRESSED.
- Residuals adjudicated (see below); the load-bearing double-send residual was user-approved pre-merge and fixed (`f668786`), re-reviewed clean.

## Rulings (decisions taken on the human's behalf — cost if wrong noted)

1. Executed directly in `starter` on `Agents` (branch already checked out; no worktree). Cost: none.
2. Concurrency cap 3: implementers sequential on shared files, reviewers parallel on disjoint sets. Cost: none observed.
3. `Sessions.list()` orders by `updatedAt` — rail groups by activity. Cost: sorting differs from a createdAt reading.
4. Mutation races fixed only in the new stores; pre-existing stores unchanged. Cost: Tasks/proposals retain the pre-existing race class.
5. `note_search` filters policy-denied hits (no whole-search 403); `note_read` fails closed. Cost: search hit-lists don't reveal protected-file existence; direct reads deny loudly.
6. Tool selection is subset semantics; unsolicited upstream tool calls fail the whole turn (`driver requested an unavailable tool`). Cost: visible immediately if wrong.
7. Hermes: local port `API_SERVER_PORT` (default 8642); persona rides session-create only; upstream `status:"failed"` fails the turn; `"hermes-default"` model literal. Cost: prompt edits need a new session (session-bound model).
8. Task 8 shell acceptance scoped to syntax safety; unknown-record fallback landed in T9/T10 with tests. Cost: stale URL ids land on an empty view by design.
9. Tool principal = `agent:<driver>:<agent.id>`. Cost: grants recorded against another profile shape won't match.
10. Merge candidate = `447edba`-lineage (final-review package initially built at an older sha — controller error, corrected). Cost: none.
11. Provider thread ids invalidate explicitly on upstream context loss (typed `provider-context-lost`); Hermes chat history is non-resumable from the Agent OS transcript (spec amended). Cost: after upstream loss you start a new session — intended.
12. Turn intent persists before dispatch; uncertain outcomes surface as `turn-outcome-unknown`; resume never re-dispatches (`f668786`). Cost: recovery is explicit start-new-session, never an automatic resend.
13. Demo matches the HTTP error/trash contract; deferral doc corrected (v1 driver interface is request/result, not event-shaped — streaming introduces events). Cost: cosmetic.
14. Deadline ruling: 120s turn deadline with `/api/health` exempted; moving network waits out of the global queue is post-merge. Cost: a stalled provider can hold the queue up to 120s for non-health routes.

## Residual parks (post-merge, in the deferral doc)

- Abort checks between tool-loop iterations (a tool call in flight at timeout completes its read; the turn still fails on time).
- OpenAI envelope validation accepts missing content / array messages → occasional empty reply (degraded, no data loss).
- api.md DELETE `/agents/:id` row conflates force behavior (prose is correct).
- Test polish: timestamp-sleep clock, concurrency barriers, tiebreak test, traversal/hit-limit coverage permutations.
- Rendered desktop/phone acceptance pass not yet performed (mocked/jsdom evidence only).
- Server outcome-unknown prose string is inert ("Retry to resume the same turn") — never rendered by the UI.

## Non-goals honored

Streaming, Stop/steer/approvals, fork, extra drivers, real key storage, in-place model-switch UI, MCP import — all deferred in `2026-12-08-agents-chat-deferrals.md` with revisit points.

## Shell design pass (2026-12-09)

Branch `chat-shell` off `Agents`, PR #4 (base `Agents`), commit `9f4a677`, CI green on that SHA. Layout only; no behavior, contract or store change, so no deferral rows moved.

- The chat owns the viewport instead of sitting in a bordered card under the Chat page heading: `.content:has(.chat-surface)` drops the heading and the footer, `main` becomes a column, and the thread shrinks so the composer stays docked at every height (verified 1440, 1100, 390, both themes).
- Rail: 260px, plus-icon New chat, borderless search, sentence-case day groups; the ✕ close only appears when the rail is a sheet (≤1279px).
- Empty thread: time-of-day greeting, one-line subtitle, three starter pills that seed the composer without sending.
- Composer: floating rounded card (input above; agent picker, model label, circular arrow send below). Assistant answers are full-width prose again — the framed Perplexity-style card and uppercase model header are gone; sources chips stay.
- Rail toggle is icon-only; `aria-label` keeps the "Show sessions" / "Hide sessions" names the tests assert.
- Verified: `tsc` clean, 669/669 tests, CI `48324526700` green, rendered pass in a real browser at the sizes above.

## Composer toolbar (2026-12-09)

Same branch, commit `bf06817`, PR #4. Both CI runs green on that SHA; `tsc` clean, 675/675 tests, build clean.

- Left `+` menu: **Attach file** reads a text file (≤20k chars, FileReader fallback for engines without `File.text`) and folds it into the message as a fenced block — the chat API still has no attachments. **Skills**, **Plugins** and **Camera** render disabled with the reason in the `title`; they need backends (tool registry, plugin host, image transport) that do not exist.
- Right side: reasoning bar, model picker, dictation, send. The model picker follows the Hermes pattern — search, provider groups, stars in `localStorage`, Refresh models, Add custom model — and PATCHes `agent.model`, because that is where Agent OS keeps the model. Reasoning writes `agent.reasoning` (`low|medium|high`, optional: absent means the provider default) and the openai-compatible driver sends it as `reasoning_effort`; Hermes drivers ignore it, so the control is disabled there with a reason.
- Dictation uses the Web Speech API (`SpeechRecognition`/`webkitSpeechRecognition`) and appends into the draft; without a constructor the button is disabled and says so. **Not exercised end to end** — a real microphone plus permission grant is required, which the container cannot provide.
- Phone: below 600px the reasoning pill drops out so five controls fit without truncating the model name.

Residual: reasoning cannot be reset to "provider default" from the UI once set (PATCH keeps the last value); a "Default" row needs explicit `null` handling in `validate`. Custom model ids are stored verbatim and fail at the provider if malformed — the driver surfaces that as `driver request failed`.
