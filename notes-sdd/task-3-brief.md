### Task 3: Live-preview decorations (wikilinks, dimmed syntax, headings)

**Files:**
- Create: `src/components/notes/decorations.ts`
- Modify: `src/components/notes/NoteEditor.tsx` (mount the ViewPlugin)
- Test: `tests/note-decorations.test.ts`

**Interfaces:**
- Consumes: `WorkspaceLinkSettings` (`shared/types.ts`) and the resolution contract of `resolveObsidianNotePath` (`NotePreview.tsx`).
- Produces: `buildDecorations(doc: Text, linkSettings: WorkspaceLinkSettings): DecorationSet` (pure); CSS classes `note-cm__wikilink--resolved|--unresolved`, `note-cm__syntax` (≈40% opacity), `note-cm__heading` — defined in `src/styles.css`.

- [ ] **Step 1: Write the failing test** — for a doc containing `# H1`, `` `code` ``, `[[Alpha]]`, `[[Alpha|alias]]`, `[label](Beta.md)`, an unresolved `[[Nope]]`, and a frontmatter block: assert decoration ranges — resolved wikilinks get the resolved class with `data-wikilink-path` matching `resolveObsidianNotePath`, unresolved gets the unresolved class, markdown marks (`**`, `[[`, `]]`, `` ` ``) get the syntax-dim class only off the cursor line, headings get the heading class, frontmatter gets none.

- [ ] **Step 2: Run** `npx vitest run tests/note-decorations.test.ts` — expect FAIL.

- [ ] **Step 3: Implement** — lezer markdown tree walk in a `ViewPlugin` producing the set; syntax-dim hidden on the cursor line via a `decorations` compare against `state.selection` (recompute on selection change).

- [ ] **Step 4: Run** `npx vitest run tests/note-decorations.test.ts tests/note-editor.test.tsx` — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): live-preview decorations — violet links, dimmed syntax`

