# Task 9 report — Backlinks rail (linked + unlinked mentions)

**Status:** DONE
**Commit:** `478214b` `feat(notes): backlinks pane with unlinked mentions` (pushed to `Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48146006150 — conclusion **success**
  (watched the run for the exact SHA; `npm test` + `npm run build` both green on the
  first run, no ledgered flakes triggered)
**Files (exactly the five from the brief):**
- created `src/components/notes/BacklinksPane.tsx`
- created `tests/backlinks-pane.test.tsx`
- modified `src/api.ts`, `src/demo.ts`, `src/components/XWorkspace.tsx`

> `shared/types.ts`, `server/**`, `NoteEditor.tsx`, `decorations.ts` untouched.
> `task-9-report.md` itself is left uncommitted per "commit ONLY your five paths".

## What shipped

- **`src/api.ts`**: `getBacklinks(path: string): Promise<BacklinksResult>` on `httpApi`
  (`GET /api/backlinks?path=<encoded>`), `BacklinksResult` added to the existing
  `import type` block. `api: typeof httpApi` now type-forces the demo adapter to
  implement it too.
- **`src/components/notes/BacklinksPane.tsx`**: rail pane following the active note.
  - Sections "Linked mentions" and "Unlinked mentions" (rendered when non-empty),
    each hit a button labelled `Open <source>, line <line>` showing `source:line` and
    the hit's `context` with the matched name wrapped in
    `<mark class="backlinks-highlight">` (whole-word, case-insensitive occurrences of
    the note's basename — the same word-boundary rule the unlinked matcher uses;
    display-only, the context text is never re-parsed).
  - Clicking a hit calls `onOpenNote(hit.source)` (wired to the workspace's existing
    `requestOpen`/`openNote` flow, which carries the unsaved-draft guard).
  - Rail icon (lucide `Link2`) with a count badge (`data-testid="backlinks-count"`,
    total linked + unlinked) — violet `--link`/`--link-soft` connection tokens.
  - Empty state: **"No mentions yet"**; loading/error lines are plain muted text
    (no extra alert roles). Refetches whenever `path` changes (stale responses are
    dropped via an effect-liveness flag).
  - A client API surface without `getBacklinks` (older test stubs) renders nothing
    instead of failing against a surface that cannot answer.
  - Styling is a scoped `<style>` block inside the component: the brief's file list
    admits no CSS file, and the rail needs a third grid column
    (`.x-workspace:has(.backlinks-rail)` at ≥761px) plus mobile hiding (≤760px).
- **`src/components/XWorkspace.tsx`** (scoped additive, +4 lines): imports the pane and
  mounts it after `editor-pane` as the right rail when a note is open —
  `{view === "files" && note && <BacklinksPane path={note.path} onOpenNote={requestOpen} />}`.
  It follows the active note by construction (re-mounts/refetches on note switch).
- **`src/demo.ts`**: `getBacklinks(path)` demo adapter deriving results from the demo
  notes on request (nothing stored, mirroring the server's on-request build). Uses the
  demo's own link settings (`shortest` wikilinks, matching `linkSettings()`). Invalid
  paths → 400 via `pathCheck(path, true)`; unknown valid paths → `{ linked: [], unlinked: [] }`.
  The pure index logic is a client-safe port of `server/links.ts`'s `buildBacklinkIndex`
  (no `server/**` import): same remark-parse + remark-gfm tree (reference definitions
  resolve first-wins, code/HTML/definitions are never links or prose, escaped wikilinks
  inert), resolution delegated to the reader's own `resolveObsidianNote` from
  `src/components/NotePreview.tsx` (the shared-safe original the server port is pinned
  to), same `note:` exact-path form, same basename/unlinked rules, same dedupe keys,
  context windowing and hit sort.

## TDD

1. Wrote `tests/backlinks-pane.test.tsx` first (mock `getBacklinks`: two linked + one
   unlinked hit) — ran it: **fail** (module missing). Assertions cover the brief's
   step 1 exactly (section headers, highlight spans, click → `openNote(hit.source)`),
   plus the count badge, "No mentions yet", and refetch-on-path-change (step 3).
2. Implemented pane + api + demo + rail mount.
3. `npx vitest run tests/backlinks-pane.test.tsx` → **5/5 pass**;
   `npx tsc --noEmit` → clean.
4. Full suite `npx vitest run` → **42 files, 595 tests, all pass** (nothing flaky);
   `npm run build` (CI's second gate) → clean.

## Semantic decisions (brief left these open)

- The match highlighted in a hit's context is the note's **basename**, matched
  whole-word/case-insensitively — for unlinked hits that is exactly the matched text,
  for linked hits it names the link target inside the source line.
- Empty sections are not rendered; the pane shows only sections that have hits, and
  "No mentions yet" only when both classes are empty.
- The rail shows for markdown notes only (`view === "files" && note`); general files
  and read-limit notes get no rail (backlinks are note-scoped).
- Hit navigation opens `hit.source` only — no line-scroll target exists in `openNote`,
  and the brief asks for `openNote(hit.source)`.

## Verification beyond the suite

A throwaway parity test (deleted before commit) fed identical fixtures — wikilinks,
alias wikilinks, `.md` links, `note:` links, reference links, code fences/inline code,
escaped `\[[wikilink]]`, plain-text mentions, self-mentions, duplicate-ish basenames —
through both `buildBacklinkIndex` from `server/links.ts` and the demo `getBacklinks`,
asserting deep-equal results per path (with explicit non-empty linked + unlinked
counts so it couldn't pass trivially) and empty arrays for an unknown valid path.
Byte-identical on every case.

## Concerns

1. **Duplicated index logic**: the demo port copies `server/links.ts`'s pure index
   (~300 lines) because `server/**` cannot be imported client-side and the five-path
   constraint rules out a new `shared/links.ts`. Task 16/17's planned extraction
   should dedupe this; the port is commented as such and parity-tested above.
2. **Pane CSS lives in a component `<style>` block** (no CSS file was in scope). It is
   unscoped-cascade CSS like any stylesheet; if the plan later allows `x-workspace.css`
   edits, the block can move there unchanged.
3. `unified`/`remark-parse` are transitive dependencies (already imported directly by
   `server/links.ts` and `src/components/notes/decorations.ts`), now also from
   `src/demo.ts` — same precedent, but they are not declared in `package.json`.

---

# Fix round 1/5 — drift guard for the demo index port

**Status:** DONE
**Commit:** `768898a` `fix(notes): backlink port drift guard — committed demo/server parity probe` (pushed; single file `tests/demo-backlinks-parity.test.ts`, +130)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48152685247 — conclusion **success**
  (watched to completion; `npm test` + `npm run build` green on the first run)
**Scope:** Important only (parity probe re-created as a committed test); the 1× Minor
  ledgered, not addressed. No source changes — `src/demo.ts` needed no import-shape
  fixes and is untouched by this round (`git diff` clean).

## What shipped

`tests/demo-backlinks-parity.test.ts` — the deleted scratch probe, promoted to a
committed drift guard:

- **Expected values come from the server copy itself**: the test imports
  `buildBacklinkIndex` from `../server/links` (node-safe — same import pattern as
  `note-preview.test.tsx`'s `linkFor` and the other server-importing tests) and
  deep-compares `demo.getBacklinks(path)` per path against it. If either copy drifts,
  the comparison fails; nothing is duplicated as literals. (The demo adapter builds
  over every demo note including the seeded sample notes, so the expected index is
  built over the same full listing gathered via `entries()` + `note()`.)
- **Fixture classes** (per the reviewer's runtime-verified set): bare and alias
  wikilinks (incl. suffix-qualified `[[Archive/Beta]]`), `.md` links, root-relative
  `/Archive/Beta.md` links, `note:` links, reference links with duplicate definitions
  (first wins), fenced code, inline code, raw HTML, escaped `\[[wikilink]]`, plain
  and case-insensitive (`beta`, `BETA`) mentions, self-mentions (excluded; fan-out
  across the duplicate-basename pair still lands on the sibling), ambiguous bare
  `[[Beta]]` (inert), unresolved `[[Nope]]` (inert).
- **Non-triviality guards:** linked and unlinked counts asserted non-empty on both
  duplicate-basename notes; code/inline-code/HTML lines asserted absent from every
  hit context (proves the exclusion classes are active, not merely agreed upon);
  unknown valid path → `{ linked: [], unlinked: [] }`.
- **Drift-sensitivity verified both ways**: with a temporary one-line perturbation of
  the demo copy (`oneLineContext` → constant), the probe fails (1 failed); reverted
  (`git diff src/demo.ts` empty), it passes. Total runtime ~0.2s for the test file
  (2-file run 1.17s) — well under the 2s budget.

## Checks

- `npx vitest run tests/demo-backlinks-parity.test.ts tests/backlinks-pane.test.tsx`
  → **6/6 pass**.
- `npx tsc --noEmit` → clean.
- Committed exactly `tests/demo-backlinks-parity.test.ts`; other agents' dirty files
  in the worktree (`server/links.ts`, `tests/rename-rewrite.test.ts` — T10-fix in
  flight) left untouched and uncommitted.

## Concerns (updated)

1. Concern 1 above is now mitigated: the duplication remains, but it is under a
   committed parity guard that fails on drift in either copy (verified by deliberate
   perturbation). Task 16/17's `shared/links.ts` extraction is still the real fix.
   Note the guard compares copies to each other, not to absolute truth: a
   coordinated (and reviewed) semantic change to both copies keeps the test green.
2–3. Unchanged from the original report (ledgered Minors not addressed in this round).
