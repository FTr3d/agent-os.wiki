### Task 2: CodeMirror editor shell replaces the textarea

**Files:**
- Create: `src/components/notes/NoteEditor.tsx`
- Modify: `package.json` (add CM deps + `yaml`), `src/components/XWorkspace.tsx` (swap textarea at ~`:2918` for `<NoteEditor>`)
- Test: `tests/note-editor.test.tsx`

**Interfaces:**
- Produces: `NoteEditor({ value: string, onChange: (next: string) => void, readOnly?: boolean }): JSX.Element` — fully controlled; emits `onChange` with the exact document text (never normalized); extension composition exported as `noteExtensions(): Extension[]` for later tasks.
- Consumes: the same value/onChange contract the textarea had, so draft reconciliation (`src/drafts.ts`) and the dirty guard keep working untouched.

- [ ] **Step 1: Install deps** `npm i @codemirror/state @codemirror/view @codemirror/commands @codemirror/language @codemirror/lang-markdown @codemirror/autocomplete @codemirror/search @lezer/markdown yaml`

- [ ] **Step 2: Write the failing test** — render `<NoteEditor value={"﻿a\r\nb"} />` (BOM + CRLF); fire CM ` changes` via `userEvent.type`; assert the emitted `onChange` text preserves `\r\n` and the leading BOM exactly; assert placeholder/aria-label `Markdown editor` is preserved on the CM content element.

- [ ] **Step 3: Run** `npx vitest run tests/note-editor.test.tsx` — expect FAIL (component missing).

- [ ] **Step 4: Implement `NoteEditor`** — CM6 `EditorView` with `markdown({ extensions })` + `lineWrapping`; controlled value via `updateListener` diff → `onChange` with full doc string; theme reads only the token vars (no hard-coded colors).

- [ ] **Step 5: Swap into `XWorkspace.tsx`** — replace the `<textarea aria-label="Markdown editor">`; keep the surrounding toolbar (Edit/Preview segmented control) and draft wiring identical.

- [ ] **Step 6: Run** full `npx vitest run` + `npm run build` — expect PASS.

- [ ] **Step 7: Commit** `feat(notes): CodeMirror live-preview editor shell`

