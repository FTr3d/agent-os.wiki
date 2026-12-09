### Task 14: Properties inspector (frontmatter ↔ properties)

**Files:**
- Create: `src/components/notes/properties.ts`, `src/components/notes/PropertiesInspector.tsx`
- Modify: `src/components/XWorkspace.tsx` (collapsible panel under the title, Edit + Preview modes), `src/components/notes/NoteEditor.tsx` (frontmatter line styled as a collapsed chip row — decoration only)
- Test: `tests/note-properties.test.tsx`

**Interfaces:**
- Produces (pure, in `properties.ts`): `parseProps(content): { props: FrontmatterProp[]; range: { start: number; end: number } | null }` where `FrontmatterProp = { key: string; value: string; kind: "text" | "list" | "number" | "checkbox" | "date" }` (kind inferred from the value shape; `refs:` stays `text`); `serializeProps(original: string, edits: Map<string, string>): string` — **edits only the lines a property owns**; unknown keys render as plain text and are preserved byte-exact when untouched.
- Consumes: `yaml` for safe parsing; writes go through the editor value/save path (Review Focus 2).

- [ ] **Step 1: Write the failing test** — round-trip: doc with `tags:` list, `status: in-progress`, `done: true`, `due: 2026-12-24`, an unknown `custom-key`, a comment line, and CRLF endings; edit `status` → `done` and `done` → `false`; assert every other byte identical, list stays a YAML list, comment preserved. Editing a doc without frontmatter appends a fresh block.

- [ ] **Step 2: Run** `npx vitest run tests/note-properties.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement `properties.ts` then `PropertiesInspector.tsx`** — typed chips (checkbox toggle, date input, list editor one-per-line, number/text inputs); "+ Add property" with key search over keys already used in the vault (client-side scan of the listing's frontmatter, cheap).

- [ ] **Step 4: Run** full suite + `npm run build` — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): properties inspector over raw frontmatter`

