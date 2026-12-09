# Task 5 report — gutter hover handles and whole-line drag

> **Note (2026-12-09):** the original Task 5 report and the SDD ledger were
> untracked files inside the `Notes` worktree and were lost when the worktree
> directory was removed mid-repair (tracks B/C of the final-review repair wave
> had already landed and pushed; the worktree metadata was pruned). This file
> was recreated to carry the final-review repair report appended below. The
> historical Task 5 completion report (commits 876bea4..32d8700, per the
> ledger snapshot) is not recoverable; the repair report stands as the
> current task record.

---

# Final-review repair 1 — gutter BOM/CRLF preservation (2026-12-09)

**Status:** DONE
**Commit:** `aee4abb` — `fix(notes): gutter moves are byte-exact on CRLF and pin the document BOM`
**Files (only these two staged):** `src/components/notes/gutter.ts`, `tests/note-gutter.test.ts`
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48275297483 (SHA `aee4abb`)

## Finding (final review, runtime-confirmed, Important)

Gutter whole-line moves broke CRLF and could move the BOM into the body.
Moving the first line of `"a\r\nb\r\nc"` after line 3 produced `"b\r\nc\na\r"`
(a bare `\n` inserted, the trailing `\r` stranded at the document end); with a
BOM, the BOM moved with line 1 instead of staying at byte zero. Root cause:
`moveLines` rotated CM **line texts** (`line.to` includes the `\r` of a CRLF
break under `EditorState.lineSeparator.of("\n")`) and synthesized a bare
`"\n"` at the seam, and the block slice started at `line.from`, which includes
a leading BOM.

## Fix (minimal, per the reviewer's direction)

`moveLines` now rotates three whole **byte-pieces** — the block, the jumped
lines ("middle"), and the single line break between them — so a move is a pure
permutation of existing bytes:

- A line's trailing `\r` is peeled onto its separator piece (`"\r\n"` travels
  whole; a lone `\r` with no following `\n`, including a document-final `\r`,
  stays content). No separator byte is ever synthesized, torn, or dropped.
- The document BOM is pinned at byte zero and excluded from the movable
  content: a move of line 1 leaves it in place, and a move landing above line 1
  lands after it.
- Selection mapping keeps the documented contract: endpoints track the block
  (caret keeps its column), a swallowed trailing break maps onto the break
  after the block at its new spot, and a newline-less landing clamps to the
  document end. A position before the block (only the pinned BOM at offset 0)
  stays put.
- The on-itself no-op, clamping, and all LF behaviors are unchanged — the old
  LF-only tests pass untouched.

`NoteEditor.tsx` was **not** touched: the interplay needed no change there —
the fix compensates inside `moveLines` for the `lineSeparator.of("\n")` raw-byte
rule that NoteEditor owns (`"\r"` stays content; `moveLines` peels it back onto
its separator only for the rotation pieces).

## Regressions added (tests/note-gutter.test.ts, 10 new, red before the fix)

- (a) forward + backward moves in a CRLF doc → byte-exact separator
  preservation (the reviewer's exact repro: expected `"b\r\nc\r\na"`), plus a
  multi-line CRLF block moved both directions (internal `"\r\n"` intact) and a
  byte-multiset invariant on each;
- (b) BOM doc → BOM stays at byte 0 after any move (first line away, another
  line above line 1, plain LF variant);
- (c) BOM+CRLF with and without final newline (`"\uFEFFb\r\nc\r\na\r\n"` and
  `"\uFEFFb\r\nc\r\na"` + backward variants);
- plus: selection lands on the moved line in a CRLF doc (the verifying
  `EditorState` pins `lineSeparator: "\n"`, otherwise CM re-splits on `\r\n`
  and rewrites the bytes under test), and a mixed CRLF/LF case pinning that no
  `\r` is ever torn from its `\n` (the block/middle seam break stays between
  the two pieces).

## Verification

- `npx vitest run tests/note-gutter.test.ts` — 26/26 (16 pre-existing green,
  10 new).
- Covering editor suites (`note-editor`, `note-decorations`, `note-slash`,
  `note-hover-preview`, `note-wikilink`, `history-wiring`) — 209/209 green.
- `npx tsc --noEmit` — clean.
- CI gate on the pushed SHA — run
  https://github.com/FTr3d/agent-os/actions/runs/48275297483 (`aee4abb`):
  **success** on the first run, no flake reruns needed (only the pre-existing
  Node 20 actions deprecation annotation).

## Constraints honored

- Touched only `src/components/notes/gutter.ts` + `tests/note-gutter.test.ts`
  (NoteEditor.tsx not needed); staged only those two; `package.json`,
  `XWorkspace.tsx`, `paneState.ts`, `TabBar.tsx`, `BacklinksPane.tsx`,
  `shared/links.ts`, `src/demo.ts`, `NotePreview.tsx` untouched. Concurrent
  tracks B/C landed as `06686f5` and `88f2d04` before this repair; their file
  set and mine are disjoint.
- No subagents dispatched.

## Concerns

- **Worktree loss:** the `Notes` worktree was removed by another actor mid
  repair (after tracks B/C pushed). It was recreated at the canonical path from
  `origin/Notes` (`git worktree add`), and the repair rebased cleanly onto the
  track B/C commits. The untracked `.superpowers/sdd/2026-12-08-notes-notion-ux/`
  directory (ledger + per-task reports) was lost with it; the ledger snapshot
  was restored from the session context and this report recreated — earlier
  task reports are not recoverable.
- Mixed CRLF/LF seam placement is pinned by one test (seam break stays between
  block and jumped lines) — a deliberate model choice: it is the unique
  rotation that moves the block byte-exact without tearing any separator.
