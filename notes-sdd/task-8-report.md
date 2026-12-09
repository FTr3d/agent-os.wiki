# Task 8 report — Server backlink index + GET /api/backlinks

**Status:** DONE_WITH_CONCERNS
**Commit:** `ef391e9` `feat(server): backlink index and GET /api/backlinks` (local only, not pushed)
**Files:** `server/links.ts`, `server/app.ts`, `shared/types.ts`, `tests/backlinks-api.test.ts` (created)

> Note: `.superpowers/sdd/2026-12-08-notes-notion-ux/task-8-brief.md` did not exist in
> the worktree (only task-1/2/3 briefs are present). Requirements were taken verbatim
> from the plan's Task 8 section — `docs/superpowers/plans/2026-12-08-notes-notion-ux.md:187-204`
> — which matches the parent's briefing exactly (DTO shapes, function signature,
> route, fixture description, commit message).

## What shipped

- `shared/types.ts` (appended at end, nothing reformatted):
  `BacklinkHit = { source: string; line: number; context: string }`,
  `BacklinksResult = { linked: BacklinkHit[]; unlinked: BacklinkHit[] }`.
- `server/links.ts`:
  - `buildBacklinkIndex(files: { path: string; content: string }[], settings: WorkspaceLinkSettings): Map<string, BacklinksResult>` — pure, keys every file, hits sorted by source then line, 1-based `line`, one-line `context` (trimmed line; windows to 240 chars around the match on very long lines).
  - A behavior-identical port of `resolveObsidianNotePath` (`src/components/NotePreview.tsx` + `isSafeNotePath` from `src/navigation.ts`, copied verbatim) so link resolution matches the reader exactly. The server build (`tsconfig.server.json` includes only `server/` + `shared/`) cannot import the JSX reader, so the contract lives here; a 21-case equivalence battery in the test pins both implementations to identical results. Task 17's planned `shared/links.ts` extraction can later deduplicate this.
- `server/app.ts`: `GET /api/backlinks?path=<workspace-relative>` route next to the other note-read routes (same `/api` auth middleware and request queue; reads only, so no WriteGate involvement — same as `/file`, `/note/meta`). Reads vault link settings via `readLinkSettingsDetail`, builds the index per request from `store.list()` + `store.read()` (the tree's own listing, so `server/workspace.ts:6-11` exclusions apply verbatim — verified by a `node_modules/` fixture that produces no hits). Unknown path → `{ linked: [], unlinked: [] }` with 200; missing/invalid `path` → 400 via `store.validate`, mirroring `/note/meta`. Unreadable/oversized notes are skipped rather than failing the request. No cache, per the brief.

## TDD

1. Wrote `tests/backlinks-api.test.ts` first; ran it — 7 failures (missing exports, no route). 
2. Implemented DTOs + index + route.
3. Scoped gate: `npx vitest run tests/backlinks-api.test.ts` → **7/7 pass**;
   `npx tsc --noEmit` → clean; `npx tsc -p tsconfig.server.json --noEmit` → clean.
4. Full suite `npx vitest run` → **40 files, 546 tests, all pass** (includes the
   concurrent task's WIP files present in the tree at run time; nothing was flaky).

## Semantic decisions (brief left these open — pinned in tests)

- **Classification is exclusive:** link-shaped source (`[[…]]`, `[…](…)`) counts as linked
  when it resolves, and is never a "plain-text occurrence" for unlinked — so alias text
  (`[[Beta|the beta note]]`) does not double-report. Unresolved/ambiguous link source is
  inert: neither linked nor unlinked (matches "render inert, never guessed"). Escaped
  `\[[…]]` renders as literal text, so it is plain text for unlinked.
- **Code:** fenced blocks (``` / ~~~) and inline code spans are excluded from both scans
  (the reader never renders links or prose semantics there).
- **Unlinked mentions are name-based** (brief's literal definition, and Obsidian's):
  occurrences of the target's basename (case-insensitive, word-boundary matched) outside
  code/link source; every note sharing the basename sees them. Consequence: the root
  `Beta.md`'s own `# Beta` text appears in `Archive/Beta.md`'s unlinked hits (and vice
  versa) — pinned in tests. Alternative (excluding same-basename notes entirely) was
  rejected as a deviation from the brief's definition.
- **Self-mentions excluded** (a note is never a source for itself, linked or unlinked) —
  otherwise every note with a `# Title` heading shows itself in its own backlinks pane.
- One hit per (source, line, target): context is the line, so per-occurrence duplicates
  add nothing. `[[#Heading]]`-style local targets are skipped (no cross-note meaning).
  `note:` URLs (the reader's own resolved-link form) resolve by exact path.

## Concerns

1. The brief file was missing (above) — requirements sourced from the plan; if a
   `task-8-brief.md` was intended with extra verbatim values, re-check against it.
2. Resolution is a verbatim port of the client resolver, not a shared import (server
   build cannot compile JSX). Drift risk is covered by the equivalence battery, but the
   duplication is real until Task 17 extracts `shared/links.ts`.
3. Semantics in the list above are my rulings on brief-ambiguity; the name-based
   duplicate-basename attribution is the one most likely to be debated by a reviewer.
4. Full-suite run included the concurrent Task 3 agent's uncommitted WIP
   (`src/components/notes/decorations.ts`, `note-decorations.test.ts`, `NoteEditor.tsx`,
   `styles.css`); all green at run time. My commit contains only my four files.

---

# Fix round 1/5 report (review findings 1–5)

**Status:** DONE_WITH_CONCERNS
**Commit:** `42c1805` `fix(server): backlink index — AST-derived links, full listing namespace, note: exact paths` (pushed; `server/links.ts`, `server/app.ts`, `tests/backlinks-api.test.ts` — `shared/types.ts` needed no change)
**CI run:** https://github.com/FTr3d/agent-os/actions/runs/48129568311 — **conclusion: success** for `42c1805` (npm test ✓, npm run build ✓).

## Finding-by-finding

1. **CRITICAL — CI red on ef391e9 (review-ui "could not find # Today"): flake, not my code.**
   First step done as instructed: `gh run rerun 48122453411` → the rerun of the *same SHA*
   concluded **success** (https://github.com/FTr3d/agent-os/actions/runs/48122453411),
   so the failure does not reproduce on identical code. Local `npx vitest run tests/review-ui.test.tsx`
   on the current worktree is currently blocked by the concurrent task's uncommitted WIP
   (module-load crash at `src/components/notes/decorations.ts:340`, `Facet.define` — not my
   files), but the committed state runs review-ui green (see clean-worktree run below).
   No review-ui change made (constraint: only if root-caused to my code — it is not).
   Note for the controller: CI flakes again on the fix run — `tests/permissions-wiring.test.tsx`
   failed once with `ENOTEMPTY … rmdir '/tmp/agent-os-permissions-wiring-…/data'` (the suite's
   own afterEach rm racing the app's async storage init — the same pre-existing race class my
   own suite now hardens with `maxRetries` + awaiting `app.locals.ready`). Rerun of the same
   SHA went green. The hardening for that suite is a one-line afterEach change in a file
   outside this task's allowed set (`tests/permissions-wiring.test.tsx`), so it is reported
   here rather than changed.

2. **IMPORTANT — unreadable notes no longer shrink the resolution namespace.**
   `buildBacklinkIndex` now takes `content: string | null` (widened, backward compatible for
   callers); `null` = listed but unreadable: the path stays in the namespace — a duplicate
   basename still makes a bare target ambiguous — while contributing no hits. `server/app.ts`
   pushes `{ path, content: null }` instead of dropping the entry. Regression tests:
   `keeps listed-but-unreadable paths in the resolution namespace` (unit: 250-char nested dir
   duplicate; bare `[[Beta]]` stays ambiguous in shortest mode, resolves exactly in absolute)
   and `GET /api/backlinks — full listing namespace > an unreadable duplicate keeps a bare
   target ambiguous` (HTTP, real Store with the over-limit path).

3. **IMPORTANT — links, references and code boundaries now come from the Markdown syntax tree.**
   The regex scanner is replaced by a parse through the reader's own pipeline
   (`unified` + `remark-parse` + `remark-gfm` — already in the dependency tree via
   react-markdown / remark-gfm; pure ESM JS, no DOM, server-safe; `tsc -p tsconfig.server.json`
   compiles it). Link nodes and link-reference nodes (resolved through `definition` nodes by
   normalized identifier) yield link tokens at their rendered position; `code` (fenced AND
   indented), `inlineCode`, `html`, `definition`, image nodes and link labels are never links
   and never plain text. Wikilinks are still split out of text nodes exactly as the reader does.
   Fixed and pinned: `[label][b]` + `[b]: Beta.md` → linked hit at the usage line, definition
   line no longer an unlinked mention; `[label](Beta(v2).md)` → linked hit; four-space-indented
   `[[Beta]]` → no hit (indented code). Test: `derives links, references and code boundaries
   from the Markdown tree`.

4. **IMPORTANT — `note:` destinations are exact paths.**
   `classifyDestination` splits format-dependent targets from the reader's `note:` form; exact
   `note:` paths match the notes list directly (never `resolveObsidianNote`), so
   `[x](note:Beta.md)` links root `Beta.md` even with `Archive/Beta.md` present in shortest
   mode. Test: `note: destinations are exact paths, not format-dependent targets` (includes an
   encoded `note:Archive%2FBeta.md` case).

5. **IMPORTANT — equivalence battery gaps closed.**
   Battery adds qualified shortest-unique suffix resolution (`Alpha/Plan` among three `Plan.md`
   in shortest mode → `A/Alpha/Plan.md`) and pins that absolute format has no suffix fallback.
   Index-level test `resolves heading destinations, anchors and qualified suffixes per the
   reader` covers `[[Beta#Heading|alias]]`, `[s](Beta.md#Section)`, local-only `[top](#beta)` /
   `[[#Local]]` (never hits), and the qualified suffix end-to-end.

## Tests

- Covering file: `tests/backlinks-api.test.ts` — **12 tests, all passing**.
  `npx vitest run tests/backlinks-api.test.ts` → `Test Files 1 passed (1) / Tests 12 passed (12)`.
- `npx tsc --noEmit` → clean; `npx tsc -p tsconfig.server.json --noEmit` → clean.
- Full suite in a clean worktree at `42c1805` (the exact committed state, isolated from the
  concurrent task's uncommitted WIP): `npx vitest run` → **Test Files 41 passed (41) / Tests
  563 passed (563)** — includes `tests/review-ui.test.tsx` green.
- Full suite in the shared worktree: 565 passed, 1 failed — the failure is the concurrent
  task's uncommitted `tests/note-decorations.test.ts` WIP, not this task.

## CI

- Fix commit run: https://github.com/FTr3d/agent-os/actions/runs/48129568311 (`42c1805`).
  First attempt: `npm test` failed on `tests/permissions-wiring.test.tsx` with the afterEach
  `ENOTEMPTY` temp-dir race described under finding 1 (562 passed / 1 failed) — unrelated to
  this diff, same SHA green locally in a clean worktree. `gh run rerun 48129568311` →
  **conclusion: success** (`npm test` ✓, `npm run build` ✓).
- Prior SHA flake check: `gh run rerun 48122453411` (`ef391e9`) → **success**.

## Concerns

1. CI has a recurring single-test flake class on jsdom suites (review-ui assertion once;
   permissions-wiring `ENOTEMPTY` teardown race once). Both flaked once and went green on rerun
   of the same SHA; neither traces to this task's diff. The teardown race has a known fix
   (`maxRetries` on `rm`, await `app.locals.ready` — used in `tests/backlinks-api.test.ts`)
   but applying it to `tests/permissions-wiring.test.tsx` is outside this task's allowed file
   set — recommend the controller assign it or widen the constraint.
2. `buildBacklinkIndex`'s `content` type widened to `string | null` vs the plan's quoted
   signature — required by finding 2; callers passing `string` are unaffected.
3. Reference-link hits are recorded at the rendered usage line (the definition line is link
   machinery); a definition with no usage produces no hit. Documented ruling, pinned in tests.

---

# Fix round 2/5 report (residual: duplicate reference definitions)

**Status:** DONE_WITH_CONCERNS
**Commit:** `56ab6cf` `fix(server): backlink index — first reference definition wins` (pushed; `server/links.ts`, `tests/backlinks-api.test.ts`)
**CI run:** https://github.com/FTr3d/agent-os/actions/runs/48132544617 — **conclusion: success** for `56ab6cf` (npm test ✓, npm run build ✓).

## Residual defect (finding 3)

`collectDefinitions` (`server/links.ts`) overwrote on duplicate normalized labels, so the
LAST definition won and `[label][b]` with `[b]: Beta.md` + `[b]: Gamma.md` attributed the hit
to `Gamma.md`. CommonMark (and the reader's rendered href) gives the FIRST definition
precedence. Fix: insert into the definition map only when the normalized label is not already
present — first definition wins, later duplicates ignored, exactly like the reader.

TDD as required: added the regression test first and confirmed it reproduced the defect
(`expected [] to deeply equal [ Array(1) ]` — Beta.md got no hit), then applied the fix.

Regression test `the first of duplicate reference definitions wins, like the reader`
(fixture exactly as in the review): the linked hit is attributed to `Beta.md` (first
definition's target) at the usage line, `Gamma.md` gets no hit, and the definition lines
themselves remain link machinery — no unlinked mentions of either basename.

## Tests

- Covering file: `tests/backlinks-api.test.ts` — **13 tests, all passing** (12 round-1 tests
  unchanged and green + the new regression).
  `npx vitest run tests/backlinks-api.test.ts` → `Test Files 1 passed (1) / Tests 13 passed (13)`.
- `npx tsc --noEmit` → clean; `npx tsc -p tsconfig.server.json --noEmit` → clean.
- Full suite in a clean worktree at `56ab6cf` (exact committed state, isolated from the
  concurrent task's WIP): `npx vitest run` → **Test Files 41 passed (41) / Tests 573 passed
  (573)** — all round-1 behaviors green, review-ui and permissions-wiring included.

## CI

- Run: https://github.com/FTr3d/agent-os/actions/runs/48132544617 (`56ab6cf`).
  First attempt: `npm test` 572 passed / 1 failed — the ONLY failure was the ledgered,
  out-of-scope jsdom teardown flake `tests/permissions-wiring.test.tsx`
  (`ENOTEMPTY … rmdir '/tmp/agent-os-permissions-wiring-4fYXSV/data'`), not this diff.
  Per instruction: rerun once → **conclusion: success** on the same SHA (npm test ✓,
  npm run build ✓). Evidence above; nothing changed in that file (outside this task's set).

## Concerns

1. The `permissions-wiring.test.tsx` ENOTEMPTY teardown race has now flaked twice across my
   runs (round 1 fix commit, round 2 first attempt) and is ledgered separately — still
   unfixed because the file is outside this task's allowed set. Its known fix (rm with
   `maxRetries` + awaiting `app.locals.ready` in afterEach) is one line.
2. No behavior changes beyond the definition precedence fix; round-1 semantics and tests
   untouched.
