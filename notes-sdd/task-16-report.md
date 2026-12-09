# Task 16 report — tabs + split panes

**Status:** DONE
**Commit:** `74633bc` `feat(notes): tabs and split panes` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48229717839 — **success** on `74633bc` (attempt 1 hit only the ledgered `permissions-wiring` ENOTEMPTY flake — `Error: ENOTEMPTY: directory not empty, rmdir '/tmp/agent-os-permissions-wiring-…'`, the sole failure of 817; rerun of the failed job green per the ledger rule).
**Tests:** 817/817 green locally (802 baseline + 15 new in `tests/notes-panes.test.tsx`); `tsc --noEmit` clean; `npm run build` clean.

## What landed

- **Pure reducer (`src/components/notes/paneState.ts`, produces the brief's interface)** — `PaneState = { panes: { id, path }[]; activeId }` with `openInActive(state, path)` (sets the focused pane's path; no-op on re-open), `splitPane(state, paneId, "right" | "down")` (inserts in place — right after the split source — copying that pane's path, focuses the new pane), `closePane(state, paneId)` (removes and focuses the neighbor that shifted into its slot; closing the only pane is refused, returns the state unchanged), `setActive(state, paneId)`. Extras (additive, documented): `initialPaneState`, `clearActive`, `paneReducer` (the `useReducer` action wrapper), and `paneLayout` (flat list → nested rows/columns for rendering). `Pane.dir?: "right" | "down"` is an additive field on each pane recording the split direction that created it — required to render the two split directions; the pinned `{ id, path }` shape is unchanged for every consumer.
- **TabBar (`src/components/notes/TabBar.tsx`)** — one tab per pane (basename label, full path in `title`), click to focus, per-tab close button (closes the pane), and the tab context menu with **Split right / Split down** (`role="menu"` + items, Escape/backdrop dismissal, shared `SplitMenu` popup). Pane chrome is token-only (borders hairline, 6px control radii, shadows none — menus use border elevation) in an embedded `<style>` block (the BacklinksPane precedent; no css file outside the allowed set was touched).
- **Pane tree in `XWorkspace.tsx` (the big edit)** — the center area renders `paneLayout(panes)` as nested `.pane-split[data-dir]` rows/columns of `.pane-leaf` cells. **A single pane renders exactly today's DOM** (no tab bar, no leaf wrapper — the editor body renders directly in `.editor-pane`; split entry is the pane-chrome context menu, which never covers the document so the editor keeps its native copy/paste menu). The focused leaf runs the full editor machinery (rename/trash/history/properties/save/guard); every other pane runs `SecondaryPaneView` — its own NoteEditor/NotePreview toggle with `useDraft` keyed per path (the same `note:<path>` keys the focused editor uses, so drafts follow the note across focus moves and survive switches).
- **openNote routing + nav history** — every `openPath` landing (note, note-limit, download-only, too-large, 413, general file), `loadDaily`, create and rename dispatch `openInActive`, so the flow opens into the focused pane. A pane focus switch reuses `openPath` with a new `switchFocus` option: it records **no** note open (the T15 history records the focused pane's opens, not focus moves) and never settles/clears the leaving pane's draft (drafts are keyed per path and stay in DraftStore). `Ctrl/Cmd+[`/`]` moves run through the focused pane as before.
- **BacklinksPane rebinds to the focused pane** — `BacklinksPane.tsx` now accepts `path: string | null` (null hides the rail) and is documented/verified to follow the focused pane; `XWorkspace` passes the focused pane's path (`note.path === focusedPane.path` gate preserves today's show/hide behavior), so the rail re-fetches whenever focus moves to a pane showing another note.
- **`shortcut: pane layout is not persisted across reloads — add saved layouts when asked`** — recorded in `paneState.ts` and at the pane-state declaration in `XWorkspace.tsx`. Workspace adoption resets the layout to one empty pane; entering trash clears the focused pane's tab (matching today's note detach).

## Tests (`tests/notes-panes.test.tsx`, 15)

- Reducer (Step 1 contract): `openInActive` targets the focused pane (incl. two-pane case), `splitPane` right/down insert in place with the copied path and focus the new pane, `closePane` focuses a neighbor / leaves focus alone for background closes / is a no-op for the only pane, `setActive` ignores unknown ids. Written red-first (Step 2 run failed on the missing module), then green.
- TabBar: tab focus/close callbacks, context menu Split right/down + menu dismissal, `aria-selected`, Escape.
- XWorkspace wiring: no tab chrome in single-pane mode; split right/down layout + focused new pane; opens land in the focused pane while the other pane keeps its note; tab click focuses and the backlinks rail follows (`getBacklinks` re-called with the newly focused path); tab close returns to single-pane chrome.

## Decisions / concerns for review

1. **`splitPane` copies the split source's path** (the brief says "copies the active path"; identical in every covered case since the tested split is on the active pane). Splitting a background tab copies that tab's note, which matches the tab-context-menu UX.
2. **Mixed split directions** cannot be exactly represented by the pinned flat list (no parent pointers). `paneLayout` nests right-associatively (each pane sits relative to the pane before it): correct for single-axis splits and for splitting the newest pane; an alternating sequence lays out deterministically but may not match a strict tree interpretation. Geometry is a documented simplification; the reducer contract is exact.
3. **Non-note paths in non-focused panes** (e.g. a split image/binary tab) show a pointer card to the focused pane instead of duplicating the general-file viewer; the focused pane owns save/download/file routes.
4. Focus switches bypass the discard-confirm (nothing is discarded — drafts are keyed per path), and a mid-flight focus change invalidates a pending open (existing `beginSelection` token semantics).
5. `reportDirty` stays focused-note-scoped as before; App's global `DraftStore.hasUnsaved()` unload guard already covers drafts typed in secondary panes.


---

# Round 1 fix report (1 Critical + 4 Important + 1 Minor — all fixed)

**Status:** DONE
**Commit:** `a452df6` `fix(notes): scoped pane reads, focus-stable pane editors, in-place split tree` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48247776587 — **success** on `a452df6` (attempt 1 hit only the ledgered `review-ui` flake — `deleting the reviewed target at confirmation conflicts…` / `Unable to find … role "button" and name /^All/`, the sole failure of 837; rerun of the failed job green per the ledger rule).
**Tests:** 837/837 green (7 new regression tests in `tests/notes-panes.test.tsx`, now 22); `tsc --noEmit` clean; `npm run build` clean.

## Fixes

1. **CRITICAL — background Markdown bypassed workspace isolation.** `SecondaryPaneView` became `PaneBody`, and every read now goes through `readPaneSource`, which mirrors the focused editor's `openPath` gate **exactly**: `noteApiIsScoped = canonicalId !== null ? currentId === canonicalId : currentId === null`; a Markdown path uses the canonical bounded note API only when scoped, otherwise it fails closed to the workspace-scoped file route (`api.fileMetadata` → `api.fileBounded(wsId, …)`), with drafts under `fileDraftKey(workspaceId, path, canonicalId)` — never another workspace's bytes through the canonical note API. The file route also mirrors the metadata-first refusal (kind/size decided before any byte read). Regression: foreign-workspace `Alpha.md` in a background pane → `noteBounded` never called, content displayed from the `ws-2` scoped read.
2. **IMPORTANT — pane focus destroyed undo history.** The editor is now a per-pane persistent instance: every pane keeps one `PaneBody` (NoteEditor/NotePreview + its own draft) mounted for its whole life, and focus only swaps the surrounding machinery (heading/toolbar/save/history) around it. The editor's committed fallback is kept stable across focus moves (`committedNote` for the pane's path is adopted into the pane's own state, so no value ever flips on focus), which is the undo-critical invariant. Regression: edit → focus away → focus back → same `EditorView` instance and `undo()` still reverts (pinned with `EditorView.findFromDOM` identity + a real undo).
3. **IMPORTANT — empty-pane focus showed another pane's document.** `focusPane`/`closePaneById` now call `detachSelection()` when the target pane has no path: the machinery clears note/file/limit/form state and the URL, so the empty state shows — never another pane's document. Drafts stay keyed per path (nothing discarded). Regression: split an empty workspace, open Beta in one pane, focus the "Empty" pane → no document, no editable content.
4. **IMPORTANT — mixed-direction splitting moved unrelated panes.** `PaneState` keeps the pinned `panes`/`activeId` interface and gains internal layout metadata: `tree` (the in-place `PaneSplitTree`). `splitPane` splits the source pane's leaf in place; `closePane` collapses the parent split around the surviving sibling; `paneLayout(state)` derives rendering from the tree (falling back to the `dir` spine for states built without one). Regression: A-right-then-A-down → `right(down(A, C), B)` — B stays right of A, C lands below A — and closing C collapses back to `right(A, B)`.
5. **IMPORTANT — tab context menus opened twice.** The tab handler and the split-menu backdrop now `stopPropagation` the contextmenu event, so the editor-pane handler never opens a second menu. Regression: right-click tab → exactly one menu.
6. **MINOR — document context menu intercepted outside editable text.** The pane-chrome context menu now defers to the native menu over document content: `.note-preview`, `.hover-preview__card`, `img, picture, video, svg, canvas` join the editable-text exclusions. Regression: right-click a preview paragraph → native menu, no split menu; right-click the editor heading → split menu still opens.

## Adjudication (per the reviewer's rule)

`splitPane` copies the **split source pane's path (the context-menu target)** — the correct UX and now the documented contract (updated in the module docs and in concern 1 above); the brief's "copies the active path" wording is superseded. Pinned by `splitPane copies the SPLIT SOURCE pane's path (the context-menu target)`: splitting a background pane while the active pane shows a different note copies the background pane's note.

## Notes / concerns

- **Concurrent worktree writers (awareness):** T13's embed fixes landed mid-round (`1915ace`, `c57160b` — no overlap with my files), and another task's uncommitted WIP in `NotePreview.tsx`/`decorations.ts` was present in the shared worktree at commit time (it transiently breaks workspace `tsc`; it is not part of my commit). I verified **the committed tree** in a clean export: `tsc --noEmit` clean, 837/837 green — the CI run confirms exactly that tree.
- General files in background panes render an editable textarea under the workspace-scoped file draft key (or a "focused pane" card for binary/active/oversized files); file save/download stay focused-pane-only, mirroring notes (draft first, save when focused). The focused pane's general-file view is untouched (still in the machinery, outside the persistent region).
- The focused pane's History/Preview modes still swap the region content (existing behavior — opening History unmounts the editor just as before); the guarantee is across **focus** moves, per the fix scope.


---

# Round 2 fix report (2 residuals — both fixed)

**Status:** DONE
**Commit:** `5250a24` `fix(notes): retained pane editors survive empty-focus moves, complete tree-less split fallback` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48250977801 — **success** on `5250a24` (first attempt; no ledgered flakes hit).
**Tests:** 842/842 green (2 new regressions in `tests/notes-panes.test.tsx`, now 24); `tsc --noEmit` clean; `npm run build` clean. Both new regressions were mutation-verified: reverting either fix makes its test fail with exactly the reviewer's symptom (EditorView identity change / `expected 'down' to be 'right'`).

## Fixes

1. **RESIDUAL A — retained pane editor destroyed by empty-pane-interleaved focus moves.** Root cause: `showRegion` for a focused pane was `regionAllowed` alone, and `regionAllowed` is false whenever the global `note` is null — including the transition where a retained pane is refocused before its switch-focus load lands (the empty pane's `detachSelection()` left `note` null). The editor slot then rendered `null`, unmounting the EditorView. Now `showRegion = focused ? regionAllowed || !!source : !!source`: a retained document **always keeps its pane's editor mounted and visible**; the null global note only means the machinery contributes no chrome. The empty-state card is likewise suppressed while the focused pane has a path (`!form && !focusedPane.path`), so the no-chrome transition shows the retained editor alone instead of "Open a note…" above it. Invariant (now held for populated-pane AND empty-pane-interleaved transitions): `EditorView.findFromDOM` identity is stable across focus moves and real `undo()` works. Regression: the exact split-empty → edit Beta → focus empty → focus Beta sequence — same EditorView identity, `undo(view) === true`, text reverts.
2. **RESIDUAL B — tree-less public state lost panes on split.** The no-tree fallback built a fresh two-leaf tree from only the split source + new pane, dropping every other pane from the rendered layout. Now `splitPane` derives the base tree from the **complete existing pane list** (`treeFromPanes`, the same `dir`-spine interpretation `paneLayout` renders) and inserts the split into that; `paneLayout` uses the same derivation for tree-less states. Regression: public `{ panes: [A, B], activeId }` without `tree`, `splitPane(A, "down")` → list `[A, new, B]`, layout `right(down(A, new), B)` — all three panes visible, A+new in the down split, B preserved.

## Notes / concerns

- The shared worktree again carried T17's concurrent WIP at commit time (`server/links.ts` rework + untracked `shared/links.ts` / `tests/demo-parity.test.tsx`, which transiently break workspace `tsc`); those files are not in my commit. The **committed tree** was verified in a clean export: `tsc --noEmit` clean and 842/842 green, and the CI run confirms exactly that tree.
- The round-1 guarantee remains scoped to **focus** moves: switching Edit/Preview/History modes still swaps the region content (pre-existing semantics), and navigating a pane to a different document intentionally starts a fresh editor history.


---

# Round 3 fix report (1 new Important — fixed)

**Status:** DONE
**Commit:** `8474f66` `fix(notes): single owner for document content in the focused pane` (in `origin/Notes`; see CI note below)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48252912535 — **success** (first attempt, no flakes). **CI note:** T17's concurrent push (`ebf2202`, disjoint demo files) landed on top of my commit before my push reached the remote, so the push event covered the combined tree and `8474f66` itself never got its own workflow run. The gate run's tree contains `8474f66` in full and passed; `8474f66` **in isolation** was verified in a clean export before push: `tsc --noEmit` clean, 843/843 green.
**Tests:** 843/843 green (1 new regression in `tests/notes-panes.test.tsx`, now 25); `tsc --noEmit` clean; `npm run build` clean. Regression (b) (round-2 Markdown invariant) and regression (c) (round-1 workspace isolation) both stay green.

## Fix

**One owner for document content in a focused pane.** Rule (documented at the PaneBody region chain): the **persistent Markdown editor is owned by the pane** (it keeps its EditorView mounted across focus moves — the round-2 invariant); **every other document rendering — general-file textareas, limit/info cards, error cards — is owned by the focused machinery** (`editorAbove`, which holds the download/save/byte-limit toolchain) and is only rendered by `PaneBody` while the pane is **unfocused**. Concretely the `fileSource`/`info`/`error` branches of PaneBody's region chain gained `&& !focused`, so a refocused retained general file shows exactly one "Text file editor" — the machinery's — while the retained background copy exists only in background panes. Draft continuity is unaffected: both editors read/write the same workspace-scoped `fileDraftKey`, so the content a user typed in the retained copy is exactly what the machinery's editor shows.

Regression (a), the exact repro: open foreign-workspace Alpha.md via the general-file route → split right → wait for the background pane's editor → focus the original pane → **exactly one** "Text file editor" control in that pane (plus the scoped-content and never-canonical assertions). Mutation-verified: reverting the gate reproduces the double (`expected [textarea, …1] to have a length of 1 but got 2`).

## Notes / concerns

- The focused→background round trip for **general files** remounts the simple textarea (its native undo does not survive a focus round trip); content survives via the shared scoped draft. This is the scoped contract the review asked for — the EditorView-identity/undo invariant is pinned for **Markdown** editors, which stay mounted in every focus transition (regression (b) green).
- Mid-flight transitions (refocusing a file pane before its switch-focus load lands) show the machinery's chrome-less state briefly — blank rather than a mismatched or duplicated editor — then the machinery's file view lands.
- Shared worktree discipline as in rounds 1–2: T17's concurrent WIP was present at commit time and excluded from my commit (`git status` shows only their `server/links.ts`/`src/demo.ts`/`tests/demo.test.ts`/`shared/links.ts`/`tests/demo-parity.test.tsx` entries).


---

# Final-review repair report — finding (5) pane rename reconciliation + finding (7) direct deps (track C)

**Status:** DONE
**Commit:** `06686f5` `fix(notes): rename reconciles every pane showing the note; declare unified/remark-parse/micromark-util-decode-string direct deps` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48262933092 — **success** on `06686f5` (attempt 1 hit only the ledgered `permissions-wiring` ENOTEMPTY teardown flake — `Error: ENOTEMPTY: directory not empty, rmdir '/tmp/agent-os-permissions-wiring-…'`, the sole failure of 852; rerun of the failed job green per the ledger rule).
**Tests:** 29/29 in `tests/notes-panes.test.tsx` (4 new); 113/113 across the six rename-exercising suites (`history-wiring`, `app`, `note-nav-history-wiring`, `ui-integration-identity`, `repository-workspace-identity`, `demo-downloads`); `npx tsc --noEmit` clean. Full local suite 854/856 — the 2 failures are track B's concurrent uncommitted WIP (`tests/note-wikilink.test.tsx` against their in-flight `shared/links.ts`/`NotePreview.tsx`), disjoint from my files; CI gates the committed tree (852/852 with the flake rerun).

## Fix (5) — rename did not reconcile sibling panes displaying the same note

- **`paneState.ts`:** new reducer action `{ type: "rename"; from; to }` → `renameInPanes(state, from, to)` — replaces the old path in **every** matching pane (siblings included), independent of which pane is focused; `from === to` or no matching pane returns the state unchanged (identity), `activeId` and the layout `tree` untouched. Contract documented in the module header.
- **`XWorkspace.tsx` submit():** the pane reconciliation is now **independent of foreground navigation** — `dispatchPane({ type: "rename", … })` runs unconditionally once the server rename resolved (the old `dispatchPane({ type: "open" })` inside the `sameIdentity` gate only ever repaired the focused pane; removed). The machinery's `setNote(renamed)` / URL sync stay gated exactly as before.
- **Retained source identity reconciliation (`PaneBody`):** each pane's retained source (`known` — the loaded bytes + identity behind its persistent editor) is carried to the renamed identity **in the same commit** (render-time derived-state reconciliation, so `source` derives from the carried identity before any effect runs and the EditorView never unmounts), and the scoped read stays quiet (`known.path === path`) instead of refetching the note the rename just moved. Each rename is consume-once per pane (`seq`; fresh panes start past renames that predate them), so a stale rename can never carry an unrelated later from→to path change; any non-rename path change still drops the retained source and reads afresh.

Repro pinned in jsdom (the review's Chromium flow): split Review/A.md → rename in the focused pane → activate the sibling. Pre-fix the sibling kept identifying as A.md and activation read the dead path; the test API now 404s dead paths ("Note not found", the exact review symptom).

## Fix (7) — direct dependencies

`package.json` dependencies now declare `unified@^11.0.5`, `remark-parse@^11.0.0`, `micromark-util-decode-string@^2.0.1` (production imports them in `src/components/NotePreview.tsx`, `src/components/notes/decorations.ts`, `shared/links.ts`; `remark-gfm` was already direct). Lockfile synced with `npm install --package-lock-only` — no version movement (all three already resolved transitively at exactly these versions), the lockfile's root dependency list now records them.

## Tests (4 new in `tests/notes-panes.test.tsx`, now 29)

1. **Reducer:** `renameInPanes` rewrites the old path in EVERY matching pane (including the unfocused one), leaves other panes alone, preserves `activeId`/`tree`; same through `paneReducer`.
2. **Reducer:** a rename matching no pane, or renaming a path to itself, is a no-op (state identity).
3. **The finding's test (split → rename → focus sibling):** both tabs and the sibling identify as the renamed note; the sibling's retained editor survives the rename on the same EditorView instance with intact bytes; activating the sibling is clean — no "Note not found", no alert.
4. **Retained sources + independence:** the rename lands **after** the focused pane navigated away (gated `api.rename`; switch-focus to Beta mid-flight invalidates the rename's identity) — every matching pane follows the rename (2 of 3 panes), both retained editors keep their EditorView identity and bytes with **no refetch** of the moved note, and activating a sibling reads the renamed path successfully.

Mutation-verified: (a) replacing the rename dispatch with a no-op fails tests 3+4 with the review's symptom (sibling still identifying as `Alpha.md`); (b) disabling the retained-source carry fails test 4 exactly (sibling drops its editor/refetches — the "Nothing is open here" trap). Reducer tests unaffected by (b), as expected.

## Notes / concerns

- The machinery-level rename reconciliation (`setNote(renamed)`, URL/message) remains behind `sameIdentity`/`foreground` exactly as before — the pane-level reconciliation no longer depends on it.
- `NoteEditor` scopes undo history to `currentPath` ("switching notes starts from a fresh history"), so a rename — a path identity change — resets undo history in the reconciled panes even though the EditorView instance and document survive. Preserving undo across a rename would need a rename-aware identity inside `src/components/notes/NoteEditor.tsx` (outside this repair's file scope) — follow-up candidate, not required by the finding.
- Concurrent track B's uncommitted WIP (`shared/links.ts`, `src/components/NotePreview.tsx`, `wikilinkComplete.ts`, `server/store.ts`, `src/demo.ts`, `tests/note-wikilink.test.tsx`) was present in the shared worktree at commit time and excluded; the commit stages exactly the 5 assigned files (verified in `git status` before commit).

---

# Round-2 repair report — residual on repair (5): retained panes carried stale bytes after a moved-note rewrite (track C)

**Status:** DONE
**Commit:** `b483164` `fix(notes): retained panes carry the rename's authoritative bytes, never stale ones` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48279049138 — **success** on `b483164` (first attempt, no flake rerun needed).
**Tests:** 31/31 in `tests/notes-panes.test.tsx` (2 new); full suite **874/874 across all 56 files** (round-2 invariants "keeps each pane's editor instance and undo history across focus moves" and "a retained pane keeps its editor instance and undo across empty-pane focus moves" green; every landed suite green — the tree carried only A's and B's landed commits at this point); `npx tsc --noEmit` clean.

## The residual

The retained-source rename carry (`PaneBody`) copied the retained `known` source's content/revision unchanged while remapping its path. Repair 2's moved-note pass means the rename response's bytes are NOT the pre-rename bytes: moving `Alpha.md` (containing `[[./Beta]]`) to `Archive/Renamed.md` returns authoritative `[[Beta]]` (`[[./Beta]]` is meaningless from `Archive/`). The stale carry left a retained pane displaying the invalid link, and — the carry's quiet-scoped-read guarantee — no corrective read ever replaced it.

## Fix (XWorkspace.tsx only; paneState.ts needed no change)

- `PaneRename` now carries the SERVER's returned `content`/`revision` alongside `from`/`to`/`seq`; `submit()` fills them from `renamed` (the `RenameResult` top-level Note mirror — the fields `setNote(renamed)` already consumes).
- The `PaneBody` carry rebuilds `kind: "note"` sources as `{ kind: "note", path: rename.to, content: rename.content, revision: rename.revision }` — the authoritative moved bytes — instead of a byte-stale identity remap (non-note sources keep identity-only remap; a note rename cannot move them).
- **(a) Newer draft wins, no clobber:** the carry never touches the draft layer. Text typed while the rename was pending is already moved to the new draft key by `submit()`'s existing `newer` handling with `renamed.content` as baseline, so `useDraft` keeps returning the typed value over the carried base; the consume-once `seq`/anchor machinery is unchanged.
- **(b) EditorView stays mounted:** the carry remains a render-time derived-state reconciliation — `source` derives from the carried (now authoritative) identity in the same commit, so no unmount and no refetch (`known.path === path` keeps the scoped read quiet).

## Regressions (2 new; both mutation-verified)

1. **The re-review's exact repro:** the test mock's `api.rename` now applies production `rewriteLinks` (dynamic import of `shared/links` — `vi.mock` factories hoist above static imports) to compute the moved note's response content. Flow = the existing delayed-rename regression (3 panes, gated rename, focus another pane before completion) moving `Alpha.md` with `[[./Beta]]` to `Archive/Renamed.md`. Both retained panes end with authoritative `[[Beta]]` (asserted via `EditorView.state.doc.toString()`, rendering-independent) and never `[[./Beta]]`, with no corrective refetch. **Mutation C** (carry reverts to byte-stale `{...prev, path}`) fails exactly this test — reproducing the review's symptom.
2. **Newer-draft case:** user types into the retained pane mid-rename (gated `api.rename`, typing lands after Apply) → the typed text survives the rename (draft wins over the carried authoritative base), the pane's EditorView stays the same instance, and no refetch occurs. **Mutation D** (drop `submit()`'s draft move — the clobber/loss path) fails exactly this test.
3. Existing split→rename→focus-sibling and rename-lands-after-navigation regressions stay green (31/31 with both new tests).
4. Round-2 Markdown undo invariants stay green (both retained-editor tests in the full run).

## Notes / concerns

- The draft/base arbitration needed no new code: `submit()`'s existing `newer` move (with `renamed.content` as the baseline) plus `useDraft`'s value-over-base semantics is exactly the "draft wins" contract; the residual was only the carry's base being stale. Regression 2 pins that contract so a future base-clobbering change (e.g. a carry that writes `DraftStore`) is caught.
- The authoritative revision carried into `known` also keeps the committed-adoption effect quiescent in the sameIdentity case (carry and `setNote(renamed)` now agree byte-for-byte and revision-for-revision).
- The test mock's rename is now a faithful mini of the server contract (moved-note pass + path move + `rev-` revision); future rename-rewrite behavior changes in `shared/links.ts` will surface in these tests, which is intended coupling for this repro.
- Uncommitted-file discipline: `git status` before commit showed only `src/components/XWorkspace.tsx` and `tests/notes-panes.test.tsx` modified (paneState.ts needed no change this round); staged exactly those two.