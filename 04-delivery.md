# Delivery gates and open decisions

## Current workspace-build gate

The expanded approved nine-task implementation is **incomplete and paused after existing workers finish**. Read [Workspace UX session and remaining gates](12-workspace-ux-session.md) before using the older planning sections below. Its linked report contains the exhaustive task/worktree inventory; states are timestamped, not live.

Release blockers include the unwaived approval-write contract, Critical policy authority/durability/restart findings, repository destination isolation, held contract-dependent UI branches, missing recovery/settings/history/navigation integration, and final exact-SHA CI/browser/security/phone evidence. Latest report-time Base deployed but its Actions run failed on an unhandled error. Neither deployment nor scoped approval establishes release completion.

No new agents, fixes, merges, pushes or cleanup are authorized by a report or wiki-ingestion request. Finish all implementation and independent/integrated acceptance before asking for user live-view QA.

## Planning required before implementation
Do not restart broad planning. Finish a concise build contract:
1. First-release scope and real end-to-end acceptance workflows.
2. Application API and agent authorization/review contract, including operation outcomes and idempotency.
3. X storage, conflicts, trash/history and backup/restore contract.
4. Shared cloud/laptop development setup and fixture strategy.
5. Screen/navigation specification grounded in remaining comparative research.

## Proposed coherent initial release
- Hosted-ready authenticated shell; Today, real Hermes Kanban and Work sessions.
- X file tree, search, Markdown edit/preview, file/folder CRUD, attachments, trash/restore and conflict protection.
- Explicit note/task/session/output provenance.
- Calendar read view first unless event writes are essential to initial daily use; decide after workflow research.
- Agents and Jobs can initially emphasize read/inspect; mutations gated on verified contracts and tests.
- Thin agent API for first-release operations, no UI-only hidden mutation path.

## Acceptance fixtures
Use disposable vaults/boards/calendars, not private notes or the default task board. Test stale saves, rename impacts, duplicates, traversal/symlinks, preview XSS, attachment permissions, conflicts, crash recovery, restore, expired tokens, duplicate submissions, disconnects and model quota failures. Read back exact mutation targets. Record both successful and refused operations.

## Decisions with proposed defaults
- API vs MCP: versioned API domain layer with optional thin MCP adapter; user intends agent control but has not chosen protocol.
- Agent permissions: full capability coverage, scoped identities; explicit policies for irreversible actions and external effects.
- Laptop vault replica: optional Syncthing, not required for hosted operation; writable replica needs tested conflict semantics.
- Stack and deployment: unresolved; choose after a small integration spike, not from unverified existing prototype assumptions.
- Migration: copy reviewed X subset or full ordinary-file tree using explicit scope; no autonomous prune/import.

## Remaining product research
Select a small set of relevant official product sources for daily planning, agent execution/observability and knowledge editing. Compare end-to-end interaction patterns, not feature counts. Finish annotated screen behavior, responsive/mobile scope, state model and phased acceptance criteria. Only visual input so far is Cuberto Blue Flower; no additional user videos supplied.
