### Task 15: App-wide fluidity restyle

**Files:**
- Modify: `src/styles.css`, `src/components/Sidebar.tsx`, `src/components/XWorkspace.tsx` (document column ~700px + full-width toggle), link-hover consistency in `NotePreview.tsx`
- Test: manual pass + `npx vitest run` (no behavior change)

**Interfaces:**
- Consumes: token vars from Task 1 only — no new hard-coded colors.
- Produces: editor body 16px/1.7, UI 13px/1.4, hairline elevation (borders, shadows only on modals/menus), 6px control / 10px card radii, `Ctrl/Cmd+[` / `]` back-forward through the note open history.

- [ ] **Step 1: Apply the type scale and column width** — add the full-width toggle to the Notes toolbar, persisted per workspace in existing workspace state JSON.

- [ ] **Step 2: Sweep sections** — Today/Review/Projects/Kanban/Work pick up the token retune automatically; fix only spots with hard-coded hexes (grep `#[0-9a-fA-F]{6}` in `src/`, exclude `tokens.css`).

- [ ] **Step 3: Back/forward history** — wrap existing `openNote` calls to record a nav stack; add the two keybindings; unresolved-path clicks are not recorded.

- [ ] **Step 4: Run** full suite + `npm run build` — expect PASS; visually verify dark and light themes.

- [ ] **Step 5: Commit** `feat(app): unified type scale, hairline elevation, note nav history`

