### Task 6: Page icon / cover from frontmatter

**Files:**
- Create: `src/components/notes/pageIdentity.ts`, `src/components/notes/PageIdentity.tsx`
- Modify: `src/components/XWorkspace.tsx` (render above the note title in Preview and Edit modes)
- Test: `tests/note-page-identity.test.tsx`

**Interfaces:**
- Produces: `parseIdentity(content: string): { icon?: string; cover?: string; bodyStart: number }` (pure; reads `icon:`/`cover:` from the frontmatter block only; no yaml dep needed — two flat keys via regex on the frontmatter range) and `updateIdentity(content, patch): string` (pure; writes the keys into frontmatter, creating the block if absent, preserving CRLF and everything else byte-exact).
- Consumes: rendered in `XWorkspace` above the title; editing the icon opens an emoji picker, cover takes a vault-relative path or URL.

- [ ] **Step 1: Write the failing test** — `parseIdentity` finds both keys in a CRLF doc and none in a doc without frontmatter; `updateIdentity({icon:"📚"})` on a doc without frontmatter prepends `---\nicon: 📚\n---\n` and leaves the body untouched; on a doc with frontmatter it edits only the `icon` line, byte-identical elsewhere.

- [ ] **Step 2: Run** `npx vitest run tests/note-page-identity.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement `pageIdentity.ts` then `PageIdentity.tsx`** (icon button + cover strip; writes go through the same onChange/save path as the editor).

- [ ] **Step 4: Run** full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): page icon and cover from frontmatter`

## Phase 2 — Connect

