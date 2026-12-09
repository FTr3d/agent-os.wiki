### Task 11: `[[` autocomplete + create-on-link

**Files:**
- Create: `src/components/notes/wikilinkComplete.ts`
- Modify: `src/components/notes/NoteEditor.tsx`, `src/components/NotePreview.tsx` (unresolved link click → create prompt), `src/components/XWorkspace.tsx`
- Test: `tests/note-wikilink.test.tsx`

**Interfaces:**
- Consumes: note path list (same listing the tree uses, passed to `NoteEditor` as `noteNames: string[]`); link settings.
- Produces: CM6 `autocompletion` source `wikilinkSource(context)` matching after `[[` (fuzzy on basename, shows relative path when duplicated); `insertLink(name, settings): string` — emits `[[Name]]` or `[Name](path)` per `useMarkdownLinks`/`newLinkFormat`; preview: clicking an unresolved wikilink asks "Create note?" and creates it via the existing create-note flow with the backlink already pointing back.

- [ ] **Step 1: Write the failing test** — source returns `Alpha`, `Alpha/Plan`, `Beta` for query `al`; `insertLink("Plan", { useMarkdownLinks: false, newLinkFormat: "shortest" })` is `[[Plan]]`; with `useMarkdownLinks: true` it is `[Plan](Alpha/Plan.md)` (path-qualified when basename duplicated); unresolved click in preview triggers the create flow with the typed name.

- [ ] **Step 2: Run** `npx vitest run tests/note-wikilink.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — complete-from + apply on pick; the unresolved-click create path reuses `XWorkspace`'s existing create-note form pre-filled, then navigates.

- [ ] **Step 4: Run** full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): wikilink autocomplete and create-on-link`

