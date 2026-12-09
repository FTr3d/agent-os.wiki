# Workspace UX, recovery and repositories — session ingestion

Ingested 2026-12-08 from the session report, not a new product verification run. **Project incomplete; implementation paused after already-running assignments finish.** This page supersedes older build-status descriptions for this session, not the underlying historical evidence.

## Sources and how to use them

- [Full session report](sources/2026-12-08-workspace-ux/report.md): original scope, nine tasks, models, detailed implementation/review chronology, mistakes and exhaustive TODO matrix.
- [Report-time branch/worktree/CI snapshot](sources/2026-12-08-workspace-ux/report-time-state.md): collected 2026-12-08 12:06:45 UTC; **historical snapshot, recheck before acting**. The last worker was still active then.
- Full evidence archive remains at `/opt/data/agent-os/session-reports/2026-12-08-workspace-ux/agent-os-full-session-report.zip`. It contains assignments/results, original review reports and machine-readable inventories. Raw conversation and subagent transcripts are deliberately **not copied into the wiki**.
- Source plan/spec: `/opt/data/agent-os/starter/docs/superpowers/`. Their original proposed/pending headers are historical; actual later approvals and exact scoped review reports govern.

This wiki ingestion authorizes only knowledge-base edits. It does not authorize implementation resumption, another review/fix agent, merges, pushes, deployment, worktree cleanup or accepting a weaker safety contract.

## Established scope

The user requested actual product UX improvement using already-installed shadcn/ui and Animate UI across Today, Notes, Review, Projects, Kanban and Work. Through the 35-question interview, scope expanded to ordinary-file editing, safe Markdown/Obsidian links, private raw-byte Git recovery outside workspaces, previewed non-destructive restore, explicit retention/purge and repository registration/cloning to chosen workspace destinations. Native Git metadata must remain untouched; simulated execution remains honestly labelled. Full desktop/phone workflows, draft safety, keyboard/focus and reduced motion are requirements, not optional polish.

Approval must authorize exactly one reviewed proposal without a persistent folder grant, through the existing validated/audited/protected write path. Automatic capture requires explicit review of effective recovery policy before bytes enter history. No automatic pruning, secure-erasure claim, off-device backup claim or arbitrary external-writer atomicity claim is permitted.

## Report-time implementation status

| Area | Recorded state | Evidence boundary |
|---|---|---|
| General files, raw Git history, journals/restore, clone backend | Implemented/merged; original scoped findings closed in their historical review rounds | Later changed policy/read contracts have their own open findings; original approval is not blanket approval of later code. |
| Shell, Today, Notes/history race fixes, Projects/Kanban/Work | Implemented/merged; Notes four-round and workflow five-round scoped repairs approved | Full rendered/browser/physical acceptance still open. |
| Permissions panel and real-shell registration | Merged; component and wiring scoped-approved | Task-bound contract adoption remains on a dependent unmerged branch; integration minors remain. |
| Repository dialog | Standalone component approved and merged | Destination shell wiring rejected for workspace-isolation defects; final fixer was still active at snapshot. |
| Workspace contracts | `parallel/workspace-contracts` at `2e4e9b3`, CI-green but **unapproved** | Critical review-authority durability/restart issues, multi-workspace policy identity, excluded-file demo restore and demo allocation limits remain. |
| UI contract adoption | A `18a7604`, B `db14dc8`, scoped-approved | Both unmerged, dependent on the unapproved contracts; overlapping integration must be verified. |
| Approval publication patch | `parallel/approval-authority-fix` at `0f47e95`, held | Residual final-check→rename overwrite/recreation race requires explicit user contract decision; no waiver received. Earlier unsafe approval versions already exist on Base; holding a patch is **not** technical disabling. |
| RecoverySettings / final acceptance | Not delivered | Workspace/general-file history reachability, Review URL persistence and Task 9 evidence/docs remain incomplete. |

## Canonical source and verification correction

**At report time**, canonical `Base/V0.0.1` and remote matched `ebe6fcf2f36c88afb7781c96acf68196eeb6880f`; working tree was clean. `main` remained `4a3f481`. There were 22 registered worktrees; see the snapshot for exact tips and dirty files.

Latest canonical Actions run [48050157331](https://github.com/FTr3d/agent-os/actions/runs/48050157331) **failed**: 393 assertions passed, but an unhandled navigation-fixture `ENOENT` in clone initialization/persistence caused verification failure. Vercel separately reported success. **Deployment success, assertion counts, exact-SHA CI success, scoped review approval and whole-product acceptance are distinct gates.** Do not call the latest source CI-green based on the preceding checkpoint.

Some original commits were cherry-picked: `markdown-reader` and `recovery-demo-fixes` have equivalent patches upstream although original SHAs are not ancestors. The old `history-panels` worktree contains untracked saved tests. Do not delete or re-merge based only on ancestry.

## Final worker outcome — drain complete

The last already-running assignment (repository-wiring fix round 1, `sa-0-c8fbd605`, DeepSeek1017) finished after the pause took effect. Worker-reported result: R1 full workspace-activation transition; R2 workspace-namespaced general-file drafts (`file:<ws>:<path>`) preserving canonical `note:`/`file:` keys; R3 no canonical create/daily/trash/search actions or handlers in foreign workspaces; R4 discovery-failure reads via the selected workspace's file API rather than `api.note`; R5 listing generation guards with visible Retry; folder-reveal subtree fix. Files: `XWorkspace.tsx`, new `tests/repository-workspace-identity.test.tsx` (9 tests), one navigation-test race wait. Worker-reported exact SHA `e3e16e20ed4d08360ed78b23ecf5bad8f26003fe`, CI `48056769810` green only on rerun attempt 4 after three unrelated timing flakes. Report: `repository-wiring-fix-report.md` (SDD directory). No Base push, no API/demo/types/drafts edits.

Absorption was read-only reporting: no re-review, merge, push, fix loop or cleanup. The branch remains unmerged and unreviewed; jsdom/mock evidence is not clone/browser/phone acceptance. Read back exact final SHA/CI before any future authorized action, and reapply the UI-adoption-a XWorkspace hunks during any future merge. **All session subagents have now finished; every further action requires fresh user authorization.**

## Outstanding safety findings at the snapshot

1. **Approval contract:** final content check and rename are not CAS against arbitrary external writers. GPT reproduced overwrite/recreation while marking Applied. No risk waiver or new storage/ownership contract was chosen.
2. **Policy authority:** committed marker visible before final fsync; failed fsync/readback can authorize a fresh instance; retry fence recovery incorrect. Existing restore `preSnapshotId` can bypass current review before effects (source-open, not restart-fault-injected).
3. **Policy isolation/parity:** global review marker revokes unrelated workspaces; DTO can mix reviewed signature and unreviewed includes; demo whole restore can delete currently excluded `.env`.
4. **Demo byte limits:** UTF-8 encoding before admission, character-based legacy caps, unverified stored sizes and allocating note metadata remain incomplete. Search accounting/traversal findings F2/F3 were independently closed.
5. **Repository destination isolation:** initial wiring retained old editors/draft keys across workspaces, exposed canonical creation and routed unknown identity incorrectly. Fix worker output needs recording/review only after fresh authorization; source snapshot was provisional.

## Models and operating decisions

Read-only session DB enumeration recorded **93 direct child conversations**: 50 `openai/gpt-6.1-sol`, 40 `deepseek/deepseek-v4.1-flash-1017`, 3 early `anthropic/claude-opus-5.5`. These are child conversations, not simultaneous counts, dispatches, costs or completed tasks. Opus fallback preceded the user's explicit ban; it must not be repeated. Initial same-model reviews preceded the user's reviewer-separation rule.

Established subsequent workflow: DeepSeek implementation, distinct stronger GPT independent review, no Anthropic fallback; blocked GPT waits for user-reported availability. Concurrency ceiling six, prefer useful independent work; user trialled three. OOM/restart causation was suspected, not established. CI-only verification replaces local Vitest/tsc/build and temporary flock/heap caps. Workers push only their own branch; parent consolidates verified/review-cleared dependencies into Base after authorized pushes. Five fix rounds maximum without a new decision; scoped approval does not close integration or browser evidence.

User later requested **finish every task before manual live view**, then **stop after current subagents finish**. Reporting and this ingestion do not resume work.

## Remaining work — roadmap, not execution authorization

- Record final existing worker outcome and maintain the pause. Resolve current canonical failed CI without dismissing unhandled errors when resumption is authorized.
- Obtain approval-write contract decision; repair/re-review Critical policy authority, restart admission, per-workspace marker/DTO, demo restore and byte-admission findings.
- Review repaired repository destination isolation; integrate contracts and both approved UI branches semantically, retaining workspace+path identity, draft protection, bounded reads and listing warnings.
- Build/wire RecoverySettings with actual first-capture review, health/usage, exclusions/includes and confirmed purge; expose workspace/general-file history; complete Review URL/Back-Forward and selected-workspace behavior.
- Complete exact consolidated CI, actual HTTP/Git/journal/security/download tests, desktop/390px/light/dark/reduced-motion/keyboard/auth/browser workflows, final Impeccable detector, evidence docs and whole-branch review. Physical S25/host reachability/private SSH remain separately verified limitations.

The exhaustive per-finding and per-worktree TODOs are in [report §8](sources/2026-12-08-workspace-ux/report.md#8-exhaustive-remaining-todo-matrix). Do not silently narrow them to the summary above.
