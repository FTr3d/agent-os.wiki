# Decision log

## Established
- Main protection (user, 2026-12-08): approved recommended native GitHub protection/security baseline plus a read-only audit every 72 hours; future changes require explicit approval. **Verified via GitHub readback:** active ruleset [29040048](https://github.com/FTr3d/agent-os/rules/29040048), exact `refs/heads/main`, no bypass actors, PRs required (0 approvals for single-account workflow), resolved threads, strict GitHub Actions `verify` (app 15368), deletion/force-push prohibited. Vulnerability alerts (HTTP 204), Dependabot security updates, secret scanning and push protection enabled. **Verified via cron list:** job `b3dd7a3f490f`, enabled every 4320 minutes, continuable Inbox delivery, first due 2026-12-11 18:09 UTC. No automatic policy writes; scheduled delivery not yet exercised. Settings-only work; no repo branch or code changed. Evidence/plan: `/opt/data/agent-os/main-protection-plan.md`.
- Workspace UX session (user, 2026-12-07/08): all six surfaces receive functional shadcn/Animate UI adoption plus ordinary-file recovery and chosen-destination repository cloning. Preserve native Git metadata, ordinary Obsidian-compatible files, one-proposal approval, explicit persistent grants, first-capture policy review, phone workflows and existing authority boundaries. [Scope and evidence](12-workspace-ux-session.md).
- Session publication (user, updated): incremental verified/consolidated pushes to `Base/V0.0.1` are authorized; workers verify via own-branch GitHub CI, not local Vitest/tsc/build. Publication is not review or release approval. Unapproved dependencies remain held.
- Session review policy (user, updated 2026-12-08): DeepSeek v4.1 Flash 1017 implementation; reviews are independent of the implementer. While GPT is unavailable (user, 2026-12-08): the controller reviews directly instead of dispatching review subagents; no Anthropic/Opus/Fable fallback. Maximum five repair/re-review rounds per task without a new decision. Provider failures are not approval.
- Approval-write contract (user, 2026-12-08): **fail-closed** — live approval is deliberately disabled in this release (implemented and tested, documented in delivery notes) until an enforceable storage/writer-ownership contract exists. The ownership redesign stays deferred with the seam kept, not rejected.
- Resumption (user, 2026-12-08): work on finishing `Base/V0.0.1` resumes per the phased plan (reconcile → contracts → integration → acceptance); the 2026-12-08 pause is lifted.

### Resumption progress (2026-12-08, this session)
- Canonical CI ENOENT diagnosed and fixed: fixture teardown raced async `createApp` init; fixtures now await `app.locals.ready`. Consolidated Base green at `50080b1`.
- Review-UI flake fixed with a real race: the rebase button renders only after async `readTarget` computes stale state; test now waits (`50080b1`).
- Approval contract **fail-closed implemented and merged** (`30b72b7` + fixture fix `f12b28c`): apply/approve refuse by default with typed `approval-disabled` after auth/permission/content checks and audit; opt-in `AGENT_OS_ENABLE_APPROVAL=1` keeps the reviewed write path testable; demo unchanged; docs updated. Controller-reviewed (source probes, no GPT available).
- Repository destination wiring **reviewed and merged** (`1c5d7b5`): all five Important findings fixed with component-level coverage; real-HTTP clone acceptance, Load More reconciliation with UI-A and job reattachment remain open for Task 9/integration.
- Workspace contracts round three (Critical F1/C1, P1–P3, F7) dispatched on `parallel/workspace-contracts-r3`; **implemented, controller-reviewed and merged** (`b5e14ea`, consolidated CI green). All six findings verified in source against their injected-boundary tests; residuals disclosed in `docs/workspace-contract-freeze.md` (double-fault uncertain write, no multi-megabyte F7 fixture, simulated restart evidence). Contracts gate is now clear.
- Phase 3 UI integration dispatched on `parallel/ui-integration`: merge scoped-approved UI-adoption A + B, reconcile XWorkspace with the merged repository wiring, preserve fail-closed approval and Permissions wiring. **Implemented, controller-reviewed and merged** (`b5c6e02`, consolidated CI green, 489 tests). Integration regressions cover bounded foreign reads, metadata-refused oversized files, paged trees, stale-page drops and retryable foreign listing errors. Open carried items recorded in `docs/ui-integration-report.md` (per-workspace link settings, restore metadata preflight, Review URL persistence, no rendered/phone acceptance yet).
- RecoverySettings (last missing surface) dispatched on `parallel/recovery-settings`; **implemented, controller-reviewed and merged** (`e242b86`, consolidated CI green, 503 tests, HTTP+demo parity). Consumes existing contracts endpoints only; no server/demo changes needed. Carried: usage-unavailable covered by DTO-injected test only, no rendered/390px acceptance of the panel yet, snapshot listing stays in the history panels.
- **Phase 3 complete.** Remaining: Phase 4 — Task 9 integrated acceptance (real HTTP edit→checkpoint→restore, restart fault injection), Review URL persistence + restore metadata preflight (carried), real browser/390px workflows, final Impeccable pass, docs, whole-branch review, worktree/branch cleanup.
- Review URL/Back-Forward persistence, restore metadata preflight and workspace-scope live-ref guards **implemented, controller-reviewed and merged** (`88a3a12`, 510 tests): location contract extended through the shared normalizer (Review entityId/filter/source, surface-scoped validation), deep-link/Back/dead-proposal regressions added; the worker's justified XWorkspace deviation (bounded-read reconcile preflight + `foreignWorkspaceNow()` live-ref guards closing the selection-transition window) was reviewed and accepted.
- Task 9 integrated acceptance suite dispatched on `parallel/task9-acceptance` (real-HTTP end-to-end, restart/fault injection, edge corpus, fail-closed approval invariants, demo migration/quota/byte-admission). **Implemented, controller-reviewed and merged** (`7f17fc6`, 519 tests): byte-exact restore chain, native-Git directory hashing, review-admission HTTP gate, restart-token refusal, full-store 503, shutdown unhandled-rejection probe, approval HTTP invariants, demo migration/UTF-8 admission. Service-level fault seams stay in `tests/recovery.test.ts`; disclosed: no OS-level crash injection, prototype-named on-disk entries refused rather than restored.
- **Rendered acceptance done (controller, real browser, HTTP + demo):** sign-in, first-run policy review clearing the capture gate, edit→save→disk-byte match, history timeline/restore preview, 390px no-overflow, Review deep link + dead-id fallback, light/dark, dirty-draft nav/reload/sign-out guards, clean sign-out login focus, demo banner/gate/purge UI. Stacked-dialog observation was a synthetic-click artifact (overlay-bypassing), not user-reachable.
- Final Impeccable detector: static pass clean (48 files); element-level rules could not run (no Chrome on host) — disclosed undercount.
- `docs/status.md` records the consolidated state + disclosed limits (`5a1073d`, CI green). Preserved: `parallel/approval-authority-fix` (0f47e95, seam for the future ownership contract), `history-panels` worktree untracked tests copied to `session-reports/2026-12-08-resumption/`. `markdown-reader`/`recovery-demo-fixes` verified cherry-equivalent. Final whole-worktree cleanup remains a separate user-approved step.
- **Base/V0.0.1 is ready for the user's manual live view.** Remaining known-open items: physical S25/private-SSH user checks, element-level detector on a Chrome host, and deferred ownership-contract work.
- Delivery sequence (user, 2026-12-08): finish all implementation, reviews and integrated acceptance before asking for manual live view.
- Current pause (user, 2026-12-08, 12:06 report): stop after already-running subagents finish; no new agents, repair rounds, controller merges/pushes or cleanup. **Superseded later the same day** by the resumption decision above.
- Hermes sole agent backend; X canonical ordinary-file knowledge; Google Calendar calendar authority.
- Existing local prototype is provisional; research independently.
- Dark default, light optional; blue/purple identity, unrestricted semantic status colours.
- Use current Nous-hosted Hermes first; native sign-in and core connectivity verified.
- Manual cloud/laptop file handoff retained for now; no permanent laptop access configured.
- App and X will ultimately run on hosted infrastructure, superseding local-first assumption.
- Full X CRUD+ inside browser app, not read-only knowledge selection.
- User intends MCP or API allowing agents full application control.
- Develop in cloud and on laptop while awaiting VPS order.
- X is being pruned/reworked; current structure is not a fixed product requirement.
- Projects are implemented as outcome metadata linking existing task IDs and note paths — no second task board or note store.
- Deployment shape (user, current): web app hosted on Omarchy, plus a web app or native app on the Galaxy S25, both using the same account. This is the v1 target, replacing VPS-first planning; a VPS remains deferred, not rejected.
- Multi-tenancy and additional agent integrations come only after a genuinely working product. Until then: one account, one Hermes, one X.
- Agent-agnostic (user, updated): v1 must not be locked to Hermes. Any commercially available subscription, and eventually agent frameworks (Hermes, Codex, Claude Code), should be connectable. Resolved by the adapter layers in `02-architecture.md`: model adapters first, runtime adapters incrementally.
- v1 day-one use case (user): chat to agents from anywhere — including outside the app — and have the day's note updated with references to everything in Agent OS. Daily notes live in X-canonical, which is a workspace in the app.
- Hosting: option A now (Omarchy + private tailnet), option B (VPS) will be set up later.
- "Out of v1" means deferred, not dropped. Runtime adapters (Hermes, Codex, Claude Code) and in-app chat are roadmap items; adapter seams must exist so they are additive.
- v1 adds no messaging layer (user, revised): reach agents where they already run, and ingest their conversation logs to update Agent OS. No new bot/channel to build.
- A daily note is an ordinary note, identical in kind to any other. The notes UI is built from daily-note needs first, then broadened into the rest of the app.
- References must be valid in Obsidian as well; see the reference rule in `02-architecture.md`.
- Available agent surfaces to draw from (user): ChatGPT subscription, Nous subscription (this hosted Hermes), Hermes local on Omarchy, Codex on Omarchy, ChatGPT in cloud (not Codex), Dots. Programmatic/log access must be verified per source before ingestion is promised.
- Initial v1 order (historical): ingestion contract → notes UI → proposals+permissions → shell/auth → mobile pass. The expanded approved nine-task workspace plan now governs this session. Incremental Base pushes were subsequently authorized as recorded above; unrelated live-account writes and Kanban cards are not implicitly authorized.
- Review surface (implementation): recorded sessions become one proposal per session cursor, targeted at the daily note of the day the session ended. Applying is append-only through the single gate; stale revisions surface a rebase action.
- Auth (implementation): optional single-user password with a signed HttpOnly cookie, exact host allowlist for tailnet access, origin allowlist. Production refuses to start without a password.
- Ingestion storage (implementation): `data/state/ingest.json` holds only session metadata and cursors; `proposals.json` holds digests and proposed Markdown; raw transcripts and tool output are not persisted.

## Open
- ~~Approval publication contract~~ — **resolved 2026-12-08 (fail-closed)**; the unresolved external-writer race is documented in the delivery notes and the storage/writer-ownership redesign remains deferred with the seam kept.
- Policy-authority durability/restart, multi-workspace policy identity and demo excluded-file/byte-admission findings remain implementation blockers, not accepted product limitations. Latest report-time dispositions are linked from the session page.
- Phone access requires the Omarchy host to be reachable while it is on. Directly conflicts with the earlier requirement that the app work "without depending on my laptop being online". Unresolved: accept laptop-on for v1, or keep a server-resident component that works when the laptop is off.
- Where X lives during v1 (Omarchy-local files vs a server copy) follows from that decision; it is not yet settled.

## Recommended, not yet established
- One domain/API layer shared by UI and MCP.
- Scoped agent identities and explicit irreversible-action policies.
- Optional laptop vault replica, persistent server volume and off-host backup.
- Reviewable agent proposals by default, configurable task-scoped write grants.

## Superseded
- Session-wide no-push/no-deploy restriction — superseded only for authorized incremental `Base/V0.0.1` demo checkpoints; explicit review/dependency gates remain and the later drain-and-pause currently blocks new controller publication.
- Asking the user to inspect each incremental preview as acceptance — superseded by “complete every task first before I do live view.”
- Temporary local-test flock/heap-cap workflow — superseded by the user's GitHub CI-only verification instruction for CI-verifiable work.
- Local-only single-machine app as target deployment — superseded, but note the pendulum: VPS-first was planned, then deferred; v1 now targets an Omarchy-hosted app reached from a phone (see Established). Reintroducing laptop dependence must be deliberate, not incidental.
- VPS as the v1 host — deferred until the product works; remains the answer if phone access must survive the laptop being off.
- All Hermes integration needs are verified: only specific probes are verified.
- runtime.describe as discovery method: unsupported on observed backend.
- Every Markdown file is a knowledge note, or every regex-unmatched link is broken.
- Creating AGENTS.md in an arbitrary folder automatically loads it in every future session.

## 2026-12-10 — minimal shell (branch `app-shell`, PR #5)
- Shell is a 58px icon strip plus a 260px panel; no top bar, no footer, no breadcrumb, no demo banner. Utilities sit behind one strip icon as a compact menu.
- On phone the strip is a fixed bottom bar with a safe-area inset and the panel is a bottom sheet; measured no horizontal scroll at 390px.
- Destructive palette commands call the same surface handlers and dialogs — one approval path, no second gate.
- `⌘1–6` surface shortcuts abandoned for `g`-`1..6`: browsers own `⌘1–9`.
- Notes Save UI, dirty plumbing and unsaved-change guards removed on this branch (`BREAKING (temporary)`); autosave is the `notes` branch's work. `DraftStore` stays for TaskBoard/Work/Projects.
- Demo mode retired as a shipped path: no build selects sample data; `src/demo.ts` remains only as the test API double. Its full deletion is deliberately deferred.
- The parked panel file-tree task is superseded: the Notes surface portals its own rail into the panel host.
