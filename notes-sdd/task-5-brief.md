### Task 5: Gutter handles (`+` insert, `⋮⋮` drag)

**Files:**
- Create: `src/components/notes/gutter.ts`
- Modify: `src/components/notes/NoteEditor.tsx`
- Test: `tests/note-gutter.test.ts`

**Interfaces:**
- Produces: `moveLines(doc: Text, from: number, to: number, targetLine: number): { changes: ChangeSpec, selection }` (pure; moves whole line block, keeps selection on the moved text); gutter DOM built as CM6 gutter extension — hover shows `+` (insert blank line below) and `⋮⋮` (draggable).

- [ ] **Step 1: Write the failing test** — `moveLines` on a 5-line doc moves line 2 to after line 4 and returns a selection landing on the moved line; moving onto itself is a no-op; a multi-line selection moves as a block.

- [ ] **Step 2: Run** `npx vitest run tests/note-gutter.test.ts` — expect FAIL.

- [ ] **Step 3: Implement** — gutter extension with hover widgets; drag uses native HTML5 dnd, drop indicator rendered as a line decoration at the target gap; dispatch via `moveLines`.

- [ ] **Step 4: Run** `npx vitest run tests/note-gutter.test.ts` then full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): hover gutter — insert and drag lines`

