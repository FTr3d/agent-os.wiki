# Task 12 wiring report — editor hover Open delivery through the decoration context

**Status:** DONE
**Commit:** `fdfcab6` `fix(notes): deliver editor hover Open through the decoration context` (pushed to `origin/Notes`, base `63d1e25` T15 restyle)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48219424374 — **success** (run for `fdfcab6`, job `verify` green: `npm test` + `npm run build`; first try, no ledgered flakes hit)
**Tests:** 2 new regression tests in `tests/note-hover-preview.test.tsx` (26/26 green in that file); full suite 793/793 green at the pushed tree (one ledgered `permissions-wiring` ENOTEMPTY flake on the local full run, green on rerun — CI itself was green without a rerun); `npx tsc --noEmit` clean; `npm run build` clean.
**Files:** `src/components/notes/NoteEditor.tsx`, `src/components/XWorkspace.tsx`, `tests/note-hover-preview.test.tsx` (exactly these three staged; `git diff --cached --stat` verified before commit)

## What shipped (the deferred T12 integration)

1. `NoteEditorProps` gained `onOpenNote?: (path: string) => void` — optional; when
   absent the editor-side hover card's Open stays disabled-with-tooltip (the honest
   behavior from Task 12 round 1, unchanged).
2. `NoteEditor` threads it into `noteDecorationContext.of({...})` alongside
   `linkSettings`/`notes`/`currentPath` (both the initial and the reconfigure
   object). Delivery is ref-routed (`onOpenNoteRef` + a stable `deliverOpenNote`
   wrapper, the same pattern as `onChangeRef`) so the context — which is only
   reconfigured when the serialized key changes — always invokes the latest
   callback instead of a render snapshot. The wrapper is passed only when the prop
   is present, so absence keeps the Open affordance disabled. `noteContextKey`
   includes the callback's **presence** (`onOpenNote ? 1 : 0`) so toggling the prop
   reconfigures the compartment instead of leaving a stale affordance.
3. `XWorkspace` passes `onOpenNote={requestOpen}` to `NoteEditor` — the same
   open-note flow (`guardThen(() => openPath(...))`) the preview-side links and the
   backlinks pane use.

Nothing else changed: `NotePreview.tsx`/`decorations.ts`/`HoverPreview.tsx` untouched
(their Open delivery already worked via the context), `server/**`, `package.json`,
`src/demo.ts` untouched.

## TDD (failing-first)

- Step 1: added `describe("NoteEditor hover Open delivery (deferred T12 wiring)")`
  with the two regressions: hover a `NoteEditor` decoration span → card after 350ms
  → Open **not** disabled → click delivers the link path (`Alpha.md`) to
  `onOpenNote`; and without the prop Open renders disabled with a tooltip.
- Step 2: red exactly as predicted — `expected true to be false` on
  `open.disabled` (the prop was ignored); the disabled-when-absent guard passed and
  the TS error (`Property 'onOpenNote' does not exist`) confirmed the missing prop.
- Step 3: implemented the three edits above. Step 4: 26/26 green, `tsc --noEmit`
  clean, full suite green (modulo the ledgered flake, green on rerun), build clean.

## Regression coverage kept green (cohabitant suites)

The full 793-test run covers hover (26), slash, completion (`[[` wikilink), gutter,
decorations, editor shell, preview, pane, properties, nav-history — all green at the
pushed tree. The only behavioral surface added is the hover card's Open button in
the editor; everything else is prop plumbing and a context key element.

## Concerns

- None blocking. The context-key addition (`onOpenNote ? 1 : 0`) reconfigures the
  compartment when the prop's presence changes; that rebuild runs the existing
  harmless-rebuild path (the hovered link keeps its span, so an open card is kept —
  covered by the landed "harmless rebuilds keep the card" test).
- The local full-suite `permissions-wiring` ENOTEMPTY flake is ledgered and
  unrelated (environment/scratch-dir teardown); CI `verify` was green on the first
  run for `fdfcab6`, no rerun needed.


---

# Fix round 1 — stale Open availability on up cards and pending requests

**Status:** DONE
**Commit:** `2b61d82` `fix(notes): dismiss editor hover previews on Open-callback presence changes` (pushed to `origin/Notes`, base `fdfcab6`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48222437212 — **success** (run for `2b61d82`, job `verify` green; the ledgered `permissions-wiring` ENOTEMPTY flake hit on the first attempt and again on the first rerun — both runs' only failure, error exactly the ledgered `rmdir` shape — green on the second rerun; 797 tests = the pushed tree, no foreign code included)
**Tests:** 4 new red-first regressions in `tests/note-hover-preview.test.tsx` (30/30 green in that file); `npx tsc --noEmit` clean; full suite on the pushed tree green in CI.
**Files:** `src/components/notes/NoteEditor.tsx`, `tests/note-hover-preview.test.tsx` — **two** paths, not three: `XWorkspace.tsx` was left untouched this round per the constraint (it needed nothing), see Concerns.

## The defect (reviewer-confirmed, runtime-confirmed)

The reconfigure on `onOpenNote` presence change refreshed the facet for FUTURE
hovers, but an already-shown card or a pending request had captured the old
availability: callback removed → Open still enabled, click dismisses and
delivers nothing; callback added → Open stays disabled. The wrapper's ref
routing keeps the callback identity fresh but cannot change what the card
already promised.

## Fix (dismissal, deterministic — the T12 invalidation pattern)

`NoteEditor`'s context-reconfigure effect (`noteContextKey` already contains the
callback's presence) now tracks the presence across renders
(`prevOnOpenNotePresentRef`) and, on a flip, dismisses the editor-owned hover
via `hideNoteHoverPreviewFrom(view.contentDOM)` — which clears the shown card
AND any pending request for exactly this editor's `contentDOM`, leaving other
surfaces' cards untouched. A fresh hover then reads the new context and shows
the correct affordance. Non-presence key changes (note names, link settings,
current path) are unaffected — the harmless-rebuild keep behavior is preserved.

## Tests (red-first; all four failed before the fix, all green after)

1. `a shown card is dismissed when the wired callback is removed` — the
   enabled-but-dead Open can no longer exist.
2. `callback added while the card is up: the stale card dismisses and a fresh
   hover's Open is clickable` — the stale disabled card is dismissed on the
   flip (chosen dismissal semantics, reviewer's "dismiss for determinism"),
   then a fresh hover's Open is enabled and click delivers `"Alpha.md"`.
3. `a pending hover is cancelled when the callback is removed before the card
   shows` — a pending request must never show a dead affordance.
4. `a pending hover is cancelled when the callback is added before the card
   shows` — likewise no stale disabled card.

Regression 2 asserts both the intermediate dismissal and the end outcome
("Open becomes clickable" on the fresh card) so the chosen semantics are
pinned in the suite.

## Concerns

- **Concurrent uncommitted changes in the shared worktree.** Mid-round,
  `git status` grew 12 modified files I never touched (nav-history work:
  `src/components/notes/navHistory.ts`, `tests/note-nav-history-wiring.test.tsx`,
  `tests/note-nav-history.test.ts`, `src/components/XWorkspace.tsx`, plus
  theme/type-scale CSS and `src/components/ui/*`). My staging was verified
  hunk-by-hunk before commit (`git diff --cached --stat`: exactly my two files,
  119+/3−); the foreign work remains uncommitted in the worktree and belongs
  to its author. `tests/note-nav-history-wiring.test.tsx` has one failing NEW
  foreign test locally (`Unable to find role="button" and name "Rename /
  move"`); it passes at the landed tree and is not in the pushed commit.
- The ledgered `permissions-wiring` ENOTEMPTY flake now reproduces in CI on
  this run twice in three attempts (previously ~once per several runs). Still
  teardown-only (`rmdir` of the suite's scratch dir), still unrelated to the
  diff, green on rerun — but worth a real fix in that suite's cleanup someday.