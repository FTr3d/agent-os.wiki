### Task 12: Hover preview

**Files:**
- Create: `src/components/notes/HoverPreview.tsx`
- Modify: `src/components/NotePreview.tsx` (emit link hover hooks), `src/components/notes/decorations.ts` (CM side hover hook)
- Test: `tests/note-hover-preview.test.tsx`

**Interfaces:**
- Produces: `HoverPreview({ path, anchorRect, onOpen })` — popover card ≤420px wide, renders note content via the existing `NotePreview`; appears after 350ms hover, Esc or mouse-leave dismisses; never for the link's own note; "Open" affordance calls `onOpen`.
- Consumes: note content fetch (existing read API), `NotePreview`.

- [ ] **Step 1: Write the failing test** — fake timers: hover starts timer, `advanceTimersByTime(349)` nothing rendered, `350` renders card with the mocked note's first lines; leave/Esc unmounts; hover on the current note renders nothing.

- [ ] **Step 2: Run** `npx vitest run tests/note-hover-preview.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — single shared popover instance to avoid stacking; position clamped to viewport.

- [ ] **Step 4: Run** full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): hover preview popover on links`

