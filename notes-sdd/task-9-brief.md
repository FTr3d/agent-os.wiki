### Task 9: Backlinks rail

**Files:**
- Create: `src/components/notes/BacklinksPane.tsx`
- Modify: `src/components/XWorkspace.tsx` (right rail, follows the active note), `src/api.ts` (`getBacklinks(path): Promise<BacklinksResult>`), `src/demo.ts` (demo adapter)
- Test: `tests/backlinks-pane.test.tsx`

**Interfaces:**
- Consumes: `getBacklinks` + `BacklinksResult` from Task 8; existing `openNote(path)` for hit navigation.
- Produces: pane with "Linked mentions" and "Unlinked mentions" sections; each hit shows `context` with the match highlighted; click opens the source note; rail icon shows a count badge.

- [ ] **Step 1: Write the failing test** — mock `getBacklinks` returning two linked + one unlinked hit; assert section headers, highlight span, and that clicking a hit calls `openNote` with `hit.source`.

- [ ] **Step 2: Run** `npx vitest run tests/backlinks-pane.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — refetch when the active path changes; empty state text "No mentions yet".

- [ ] **Step 4: Run** full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): backlinks pane with unlinked mentions`

