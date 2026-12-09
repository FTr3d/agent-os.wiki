### Task 16: Tabs + split panes

**Files:**
- Create: `src/components/notes/paneState.ts`, `src/components/notes/TabBar.tsx`
- Modify: `src/components/XWorkspace.tsx` (center area becomes a pane tree), `src/components/notes/BacklinksPane.tsx` (binds to the focused pane)
- Test: `tests/notes-panes.test.tsx`

**Interfaces:**
- Produces (pure, `paneState.ts`): `type PaneState = { panes: { id: string; path: string | null }[]; activeId: string }` and `openInActive(state, path)`, `splitPane(state, paneId, dir: "right" | "down"): PaneState`, `closePane(state, paneId): PaneState` (closing the last pane is refused; panes split in place, splitting right copies the active path), `setActive(state, paneId)`.
- Consumes: the existing `openNote` flow routes into the focused pane; each pane runs its own editor/preview/draft (`useDraft` is already keyed per path); backlinks rail (Task 9) follows the focused pane.
- UI: tab bar per pane (close buttons, click to focus); tab context menu: Split right / Split down; `shortcut: pane layout is not persisted across reloads — add saved layouts when asked`.

- [ ] **Step 1: Write the failing test** — reducer: `openInActive` sets the focused pane's path; `splitPane(right)` inserts a pane after the active one with the same path and focuses it; `splitPane(down)` below; `closePane` removes it and focuses a neighbor; closing the only pane is a no-op; opening a note with two panes targets the active pane.

- [ ] **Step 2: Run** `npx vitest run tests/notes-panes.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement `paneState.ts` then the `TabBar` + pane tree in `XWorkspace.tsx`** — single pane renders exactly as today (no visible chrome change until split).

- [ ] **Step 4: Run** full suite + `npm run build` — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): tabs and split panes`

