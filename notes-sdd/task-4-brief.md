### Task 4: Slash menu

**Files:**
- Create: `src/components/notes/SlashMenu.tsx`, `src/components/notes/slash.ts`
- Modify: `src/components/notes/NoteEditor.tsx`
- Test: `tests/note-slash.test.ts`

**Interfaces:**
- Produces: `SLASH_ITEMS: { name: string; keywords: string[]; snippet: string }[]` (min: heading 1–3, todo, bullet, callout, divider, code block, table, quote, link); `pickSlash(query: string): SLASH_ITEM | null` (fuzzy, grouped, recents handled by caller state); `applySlash(item, state): { changes, selection }`.
- Consumes: `NoteEditor` keymap — `/` at an empty line or after whitespace opens the menu at caret; Esc closes; Enter/arrow keys navigate.

- [ ] **Step 1: Write the failing test** — `pickSlash("h2")` returns the heading-2 item; `pickSlash("call")` returns callout; `pickSlash("zzz")` returns null; `applySlash(heading2, ...)` on an empty doc produces `## ` with the cursor after it; callout snippet uses `> [!note] ` Obsidian syntax (no HTML).

- [ ] **Step 2: Run** `npx vitest run tests/note-slash.test.ts` — expect FAIL.

- [ ] **Step 3: Implement `slash.ts` then the React overlay in `SlashMenu.tsx`** — absolutely positioned at `view.coordsAtPos`; keyboard-only (no mouse required); item groups Basic/Advanced.

- [ ] **Step 4: Run** `npx vitest run tests/note-slash.test.ts` — expect PASS; then full `npx vitest run`.

- [ ] **Step 5: Commit** `feat(notes): slash menu at caret`

