### Task 10: Rename/move link rewriting

**Files:**
- Modify: `server/store.ts` (`rename`), `server/links.ts` (add `rewriteLinks`), `shared/types.ts` (rename result)
- Test: `tests/rename-rewrite.test.ts`

**Interfaces:**
- Consumes: `buildBacklinkIndex` (Task 8) + the link-producer rules in `NotePreview.tsx:173` (`linkFor` — shortest-unique / source-relative / vault-root per settings).
- Produces: `rewriteLinks(files, from: string, to: string, settings): { path: string; content: string }[]` (pure; returns new contents for every file that referenced `from`, including links that resolve through the *old* path only); `store.rename` applies them in the same mutation as the move, bumps each rewritten file's revision, and returns `{ note, rewritten: string[] }`.
- Rule: a link is rewritten only if it resolved to `from` **before** the rename; unresolved and ambiguous links are left byte-identical (Review Focus 3).

- [ ] **Step 1: Write the failing test** — temp vault: `A.md` links `[[B]]`, `C/Notes.md` links `[x](B.md)`, `D.md` has ambiguous basename links and an unresolved `[[Nope]]`; rename `B.md` → `Archive/Journal.md`; assert `A.md` and `C/Notes.md` re-pointed per the vault's `newLinkFormat`, `D.md`'s ambiguous/unresolved links untouched, the rename response lists `rewritten: ["A.md", "C/Notes.md"]`, and a follow-up write to `A.md` with its pre-rename revision gets 409.

- [ ] **Step 2: Run** `npx vitest run tests/rename-rewrite.test.ts` — expect FAIL.

- [ ] **Step 3: Implement** — reuse `linkFor` semantics for new link text; apply writes through the existing atomic write path so recovery journaling sees them.

- [ ] **Step 4: Run** `npx vitest run tests/rename-rewrite.test.ts` then full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(server): rewrite links on rename/move`

