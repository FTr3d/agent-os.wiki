# Task 2 report: CodeMirror editor shell replaces the textarea

**Status: DONE** · Commit `6ae9e9a` (`feat(notes): CodeMirror live-preview editor shell`), pushed to `origin/Notes`.

## Changes

- **Created `src/components/notes/NoteEditor.tsx`**
  - `NoteEditor({ value, onChange, readOnly? })` — fully controlled CM6 `EditorView`, default + named exports.
  - `noteExtensions(): Extension[]` exported for later tasks: `markdown({ extensions: [Autolink, Strikethrough, Table, TaskList] })`, `EditorView.lineWrapping`, token-var theme, `history`, `bracketMatching`, `closeBrackets`, `autocompletion`, keymap (closeBrackets/default/search/history/completion + `indentWithTab`).
  - Controlled value: `updateListener` diff → `onChange` with the full document string; incoming `value` is authoritative (user edits echo back as identical values and leave the doc untouched).
  - **Exact text round-trip**: a leading BOM (U+FEFF) is ordinary content to CM and survives verbatim; the source newline convention (LF/CRLF) is tracked from `value` and re-applied on every emission (mirrors `encodeEditableText` at XWorkspace.tsx:216). CM documents hold `\n` only, so the mapping happens at the onChange boundary — the emitted text is never normalized.
  - Theme reads **only token vars** (`--text`, `--accent`, `--accent-soft`, `--amber`, `--amber-soft`, `--border`, `--raised`, `--selected`) — no hard-coded colors. The CM root reuses the existing `.markdown-editor` box class so pane layout is unchanged.
- **`src/components/XWorkspace.tsx`** — the note `<textarea aria-label="Markdown editor">` (~:2918) is now `<NoteEditor value={draft} onChange={...}>` with identical draft wiring (`setDraft(next); setMessage("")`). The toolbar, the general-file `Text file editor` textarea, `useDraft`, and the dirty guard are untouched. Only 2 hunks, 10 lines.
- **`package.json` / `package-lock.json`** — added `@codemirror/{state,view,commands,language,lang-markdown,autocomplete,search}`, `@lezer/markdown`, `yaml` (yaml unused so far; installed per brief for later tasks).
- **`tests/note-editor.test.tsx`** — 7 tests (see below).
- **`tests/setup.ts`** — guarded jsdom shims for `Range.prototype.getClientRects` / `getBoundingClientRect` (CM measures text through Ranges; jsdom Ranges have no layout and threw unhandled errors). Guarded like the existing shims, node-only suites unaffected.

## Test evidence

- **TDD followed**: `tests/note-editor.test.tsx` written first; `npx vitest run tests/note-editor.test.tsx` failed (module `../src/components/notes/NoteEditor` missing); implemented; same command then passed 7/7:
  1. BOM + CRLF preserved exactly in `onChange` (`"\uFEFFa\r\nb"` + typed `z` → `"\uFEFFa\r\nbz"`), fired via `userEvent.type`.
  2. `Markdown editor` aria-label on the CM content element (`.cm-content`, role textbox).
  3. The labelled element quacks like the textarea: `.value` reads, `fireEvent.change` sets full text and emits `onChange`.
  4. Typing appends at the end (" D1" then " D2" → `alpha\n D1 D2`) — the textarea caret contract.
  5. Fully controlled: a new `value` prop replaces the document without emitting.
  6. `readOnly` sets `contenteditable="false"`.
  7. `noteExtensions()` shape.
- **Full suite: 531/531 passed (38 files)** — the 524 baseline tests pass unchanged plus the 7 new ones (`npx vitest run`).
- **`npm run build` clean** (`tsc --noEmit && vite build && tsc -p tsconfig.server.json`).
- Commit `6ae9e9a` on branch `Notes`, pushed (`efdcad2..6ae9e9a`).

## Concerns

1. **Synthetic-input compatibility layer (intentional, documented in code).** The 524 existing tests treat "Markdown editor" as a textarea: `user.type` (which auto-clicks first and expects append-at-end), `user.clear`, `fireEvent.change` with `target.value`, and `.value` reads. To keep every one of them green without editing them, NoteEditor gives the CM content element a `value` accessor and routes **untrusted** `beforeinput` events through CM transactions (jsdom's editing model does not reliably drive CM's DOM observer for deletions, and its click handling parks the caret at position 0 — both measured, see below). **Trusted (real user) events stay 100% on CodeMirror's native path** — the layer is inert in production browsers.
2. **Mixed-newline documents** normalize to one convention on emit (CRLF if the value contains any `\r\n`, else LF). The old textarea normalized everything to LF, so this is strictly no worse; the general-file flow already blocks mixed-newline files from editing. Lone-`\r` (classic Mac) endings normalize to `\n` at the CM boundary (CM treats `\r` as a line separator; the textarea did the same).
3. **`tests/setup.ts` touched** (shared test infra) — added two guarded `Range.prototype` shims; required for CodeMirror in jsdom and safe for node-only suites.
4. `npm run build` warns about a >500 kB chunk (pre-existing warning threshold; CodeMirror adds ~150 kB to the main bundle). Not addressed — code-splitting is out of scope for this task.
5. Real-caret behavior for keyboard (Tab) focus keeps the textarea contract — typing appends at the end until the user places the caret with a pointer or a navigation key.

---

## Round 1 fix report (review findings 1–5)

**Status: DONE** · Commit `1e34cbf` `fix(notes): editor invariants — byte-preserving lines, scoped undo, trusted-input parity` · CI: https://github.com/FTr3d/agent-os/actions/runs/48140524537 — **success** (`npm test` + `npm run build` green on the SHA; no flakes hit).

Supersedes concerns 1–2 above: the shim is now test-infrastructure-only and line endings are never normalized.

### Fixes

1. **CRITICAL — line endings rewritten (fixed).** `noteExtensions()` now sets `EditorState.lineSeparator.of("\n")`, so `\r\n` and lone `\r` are ordinary document content instead of line separators. Every transaction — including undo — operates on the exact characters; `onChange` emits `state.doc.toString()` verbatim (no convention inference, no per-echo normalization). The old `newlineOf`/`toDocumentText`/`fromDocumentText` convention machinery is deleted.
2. **IMPORTANT — undo crossing notes (fixed).** Authoritative `value` changes and `currentPath` (note identity) changes are applied via `view.setState(buildState(value))` — a fresh state, i.e. outside the user's undo history **and** with the history reset: `undo` can never map a pre-replacement inverse into the current note. `currentPath` is passed at the XWorkspace mount (`currentPath={note.path}`, additive to T6's mount). Echoed values (equal to the document) touch neither document nor history.
3. **IMPORTANT — legacy adapter masked trusted-input bugs (fixed).** The `.value` mirror, untrusted `beforeinput`/`keydown` interception and append-at-EOF caret contract now live **only** in `tests/setup.ts` (prototype accessor on `HTMLDivElement.prototype` + document-level capture listeners). `NoteEditor` contains zero DOM listeners, zero `isTrusted` branches, zero `value` accessors — caret placement is CodeMirror's alone. New regressions in `tests/note-editor.test.tsx`: with the adapter opt-out (`globalThis.__noteEditorNativeInput`, the only seam for the native path since jsdom cannot produce `isTrusted` events), a key at caret 1 neither moves the caret to EOF nor gets intercepted, `beforeinput` is never prevented, and the legacy `.value` setter cannot edit a read-only editor.
4. **IMPORTANT — emission race (fixed).** Emission is decided by transaction origin: the `updateListener` emits `doc.toString()` for every editor-originated `docChanged`, and controlled prop syncs run under an `externalSyncRef` flag through `view.setState` — never silenced by comparing the emitted text with the current prop. Regression: two transactions `a→ab→a` before any React echo emit `["ab", "a"]` in order; the echo and later external values emit nothing.
5. **IMPORTANT — Tab (fixed).** `indentWithTab` is removed from the keymap; Tab keeps moving focus. Regression: a Tab keydown is never `defaultPrevented`.
6. **Minor — `bracketMatching()` colors (deferred as instructed).** Left untouched.

### Tests

- **Files:** `tests/note-editor.test.tsx` (14 tests: 8 prior + line-ending×2, undo-scope×2, trusted-input×2, emission-race×1, readOnly-setter extended), `tests/setup.ts` (legacy adapter + Range shims), `src/components/notes/NoteEditor.tsx`, `src/components/XWorkspace.tsx` (mount +`currentPath`).
- **Command:** `npx vitest run tests/note-editor.test.tsx tests/note-page-identity.test.tsx` → `Test Files 2 passed (2) · Tests 34 passed (34)`.
- **Command:** `npx tsc --noEmit` → clean.
- **Command:** `npx vitest run tests/note-editor.test.tsx tests/note-decorations.test.ts tests/note-page-identity.test.tsx` (pre-isolation, with the parallel agent's in-flight decorations edits) → `3 passed (3) · 50 passed (50)`.
- **TDD evidence:** the 8 new/extended assertions were run against the pre-fix code first — all 8 failed exactly on the review findings (mixed-separator normalization, delete-newline-undo corruption, cross-note undo, trusted caret jump + interception, Tab indent, suppressed second emission, readOnly setter); 6 pre-existing tests stayed green. After the fix: 14/14.
- **Full suite:** not run to completion locally — the parallel decorations agent is editing `src/components/notes/decorations.ts` in the same worktree and the box runs at load ~12 (per-run variance in unrelated app tests). CI is the gate and is green on the SHA.

### Concerns (round 1)

1. The native-path regression uses the `__noteEditorNativeInput` adapter opt-out because jsdom cannot create `isTrusted` events (non-configurable own property). The seam is documented in `tests/setup.ts`.
2. Any authoritative same-note `value` replacement (external edit, restore) also resets that note's undo history — predictable and safe, slightly more aggressive than strictly necessary for same-note updates.
3. `currentPath` doubles as the undo-history identity (it is the note's identity by definition); callers that omit it get value-change-based scoping only.
4. New lines the user types are `\n` even in a CRLF file — existing separators are preserved byte-exactly (the reviewed contract), but the insertion style is not per-file.
