### Task 7: Command palette + quick switcher

**Files:**
- Create: `src/components/CommandPalette.tsx`, `src/lib/fuzzy.ts`
- Modify: `src/App.tsx` (mount app-wide), `src/components/notes/NoteEditor.tsx`-independent
- Test: `tests/command-palette.test.tsx`

**Interfaces:**
- Produces: `fuzzyScore(query: string, text: string): number | null` (pure, subsequence match, contiguous bonus); `CommandPalette({ open, mode: "commands" | "notes", onClose, onPick })`.
- Consumes: notes list from the existing workspace file listing (`src/api.ts` `WorkspaceFile` types); commands registered by callers (Notes: open daily note, toggle preview, new note; later surfaces can register more).
- Keys: `Ctrl/Cmd+K` opens commands, `Ctrl/Cmd+O` opens notes (switcher), Esc closes; arrows + Enter navigate.

- [ ] **Step 1: Write the failing test** — `fuzzyScore("scf", "Save current file")` is non-null and beats `fuzzyScore("scf", "Scale")`; palette renders notes in score order; Enter calls `onPick` with the top hit.

- [ ] **Step 2: Run** `npx vitest run tests/command-palette.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — one overlay, two modes, `>` prefix in the commands mode switches to actions-from-notes; recents first (session state, not persisted).

- [ ] **Step 4: Run** full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(app): command palette and note quick switcher`

