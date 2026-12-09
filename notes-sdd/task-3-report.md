# Task 3 report: Live-preview decorations (wikilinks, dimmed syntax, headings)

**Status: DONE**
**Commit:** `5ab4ba9` — `feat(notes): live-preview decorations — violet links, dimmed syntax` (pushed `ef391e9..5ab4ba9` to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48125988154 — conclusion **success** (`npm test` + `npm run build` both green; only an unrelated Node-20-actions deprecation annotation)

## Changes

- **Created `src/components/notes/decorations.ts`** (362 lines)
  - `buildDecorations(doc: Text, linkSettings: WorkspaceLinkSettings | null, context?): DecorationSet` — pure builder:
    - **Wikilinks** `[[target#heading|alias]]` (raw-text scan with escape handling, excluding code/HTML/URL spans, mirroring `parseWikiInner` semantics): whole span gets `note-cm__wikilink--resolved` with `data-wikilink-path` set to exactly what `resolveObsidianNotePath(target, notes, currentPath, linkSettings)` returns, or `note-cm__wikilink--unresolved` with no path attribute. `[[#heading]]` is a local anchor → resolves to `currentPath`.
    - **Markdown note links** `[label](Beta.md)` (lezer `Link` + `.md`/`.markdown` URL): resolved/unresolved through the same resolver contract; non-note links get no wikilink class.
    - **Syntax marks** — `**`, `[[`, `]]`, `|`, backticks, `#`, link punctuation, URLs, and hidden alias target text — get `note-cm__syntax`, except on the cursor's line (raw source stays visible there).
    - **Headings** (`ATXHeading1-6` / `SetextHeading1-2`) get `note-cm__heading` + `data-heading-level`.
    - **Frontmatter** (leading `---` … `---`/`...` block) gets **no** decorations (it parses as thematic breaks/setext headings; a containment-based prune keeps straddling root nodes from hiding the rest of the doc).
  - `noteDecorationContext` Facet + `noteDecorations` ViewPlugin: lezer tree walk per doc/selection/viewport change (`decorations` compared against `state.selection` — the cursor-line rule makes selection changes rebuild).
  - Parser config matches the editor's language (`Autolink, Strikethrough, Table, TaskList`).
- **Modified `src/components/notes/NoteEditor.tsx`** — mounted `noteDecorations` in `noteExtensions()`; added optional additive props `currentPath`, `noteNames`, `linkSettings` feeding the facet via a `Compartment` (reconciled like `readOnly`; Task 2's `NoteEditor({value, onChange, readOnly})` is unchanged and fully compatible).
- **Modified `src/styles.css`** (in `@layer components` next to `.markdown-editor`): `.note-cm__wikilink--resolved` (`var(--link)` violet), `.note-cm__wikilink--unresolved` (`var(--muted)`, dotted underline, inert), `.note-cm__heading` (+ level size via `data-heading-level`), `.note-cm__syntax` (`var(--muted)`, `opacity: 0.4`, ≈40%; declared last so dimming wins on overlapping marks). All colors from `src/tokens.css` vars, no hard-coded values.
- **Created `tests/note-decorations.test.ts`** (9 tests) — the brief's doc fixture (`# H1`, `` `code` ``, `[[Alpha]]`, `[[Alpha|alias]]`, `[label](Beta.md)`, `[[Nope]]`, frontmatter) with a **fixed injected `WorkspaceLinkSettings`** and note list (never fetched); every expected `data-wikilink-path` is computed through `resolveObsidianNotePath` itself. Plus a DOM test proving the mounted ViewPlugin paints `.note-cm__heading`, `.note-cm__wikilink--resolved[data-wikilink-path="Alpha.md"]` and `.note-cm__syntax` into the editor.

## TDD evidence

1. Wrote `tests/note-decorations.test.ts` first → `npx vitest run tests/note-decorations.test.ts` **FAIL** (`Cannot find module '../src/components/notes/decorations'`).
2. Implemented `decorations.ts` → 4/8 failed (tree walk pruned the Document node because it *overlaps* frontmatter; pruning now requires full containment, straddling nodes just skip their own emission) → **8/8 PASS**.
3. Mounted the plugin + CSS → `npx vitest run tests/note-decorations.test.ts tests/note-editor.test.tsx` → **16/16 PASS** (8+1 decorations, 7 editor); `npx tsc --noEmit` → exit 0.
4. Full `npx vitest run` at commit `5ab4ba9`: **547 tests passed, 547** across 41 files. (Earlier runs under concurrent-task load flaked on `tests/app.test.tsx` hook timeout and `tests/permissions-wiring.test.tsx` scratch-dir `ENOTEMPTY`, plus one transient suite-load error in the concurrent agent's mid-write `tests/note-page-identity.test.tsx` — all unrelated to my files and green in isolation/re-run.)
5. CI run 48125988154 on `5ab4ba9`: **success**.

## Concerns (none blocking)

- **Signature extension:** the brief pins `buildDecorations(doc: Text, linkSettings: WorkspaceLinkSettings): DecorationSet`; that call form still typechecks, but resolution needs the caller's actual file list and note path, and the cursor-line rule needs the selection, so a third optional `context` param (`notes`, `currentPath`, `cursorPos`) was added. `linkSettings` is widened to `WorkspaceLinkSettings | null` — `null` is the documented "format unknown" mode (`resolveObsidianNote` docblock), matching XWorkspace's existing `linkSettingsStatus === "ready" ? linkSettings : null` pattern; every `WorkspaceLinkSettings` value remains valid.
- **NoteEditor props are additive and dormant at the call site:** `XWorkspace.tsx` wiring is outside this task's permitted file set (parallel-work constraint), so until a later task passes `noteNames`/`linkSettings`/`currentPath`, the editor dims marks and shows heading chrome but every link renders unresolved/inert — honest per "unresolved links render inert, never guessed", and violet links light up as soon as the data is wired. The prop name `noteNames` deliberately matches Task 11's planned interface.
- `useMarkdownLinks` is not consulted for decoration — both `[[...]]` and `[..](..)` are recognized as note links regardless (Obsidian renders both; the flag only governs link *creation*).
- `![[...]]` embeds currently decorate as ordinary wikilinks (the `[[...]]` part); the embed widget is Task 13's scope and will reshape `decorations.ts`.
- Full-suite totals drift while Task 8/other agents land commits in the same worktree (539 → 546 → 547); scoped gate (`tests/note-decorations.test.ts tests/note-editor.test.tsx` + `tsc --noEmit`) is stable and green.


---

# Fix round 1 — task review findings (Important ×2)

**Status: DONE**
**Commit:** `339dc1c` — `fix(notes): repaint decorations on context change; keep link labels literal` (pushed `42c1805..339dc1c` to `origin/Notes`; only `src/components/notes/decorations.ts` + `tests/note-decorations.test.ts` staged — concurrent agents' dirty files untouched)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48130099379 — conclusion **success** (`npm test` + `npm run build` green)

## Finding 1 — stale decorations on context change (`decorations.ts` update listener)

**Fix:** the ViewPlugin's `update` now compares `update.startState.facet(noteDecorationContext)` against `update.state.facet(noteDecorationContext)` and rebuilds when the values differ (a compartment reconfiguration produces a fresh config object; unchanged configurations share the facet value reference, so the compare is exact and cheap). Also moved the facet's default config to a shared module constant (`DEFAULT_NOTE_DECORATION_CONFIG`) so no-op transactions can't compare unequal.

**Regression test** (`tests/note-decorations.test.ts` › "a context-only reconfiguration repaints stale decorations"): renders `NoteEditor` with unknown settings + empty note list (asserts `[[Alpha]]` paints `note-cm__wikilink--unresolved`, no `data-wikilink-path`), then `rerender`s with `currentPath`/`noteNames=["Alpha.md"]`/`linkSettings` **without changing the document text** and asserts via `waitFor` that `.note-cm__wikilink--resolved[data-wikilink-path="Alpha.md"]` appears.

**Red/green evidence:** temporarily removing `contextChanged` from the rebuild condition → `npx vitest run tests/note-decorations.test.ts -t "context-only"` → **1 failed** (waitFor timeout, 1054 ms) — the reviewer's exact stale-DOM symptom. Restoring the condition → passes.

## Finding 2 — wikilinks decorated inside Markdown link labels (`decorations.ts` wikilink scan)

**Root cause found beyond the reported symptom:** lezer's tree cannot express the exclusion — for `[see [[Alpha]]](https://example.com)` it emits **no outer `Link` node at all** (only the inner shortcut artifact `[Alpha]` + a bare `URL`), while the preview's micromark parser treats the whole construct as one link whose label is literal (`NotePreview.tsx` `walkTree` passes `insideLink`). So a tree-based exclusion can never see the outer span.

**Fix (two parts):**
1. New `findMarkdownLinks(text)` — bracket/paren-balanced textual scan of `[label](destination)` and `[label][ref]` constructs (mirroring micromark's balanced-label link recognition, escape-aware) — its spans join the wikilink-scan exclusion set alongside code/HTML/URL spans. Existing `[[...]]` forms survive because a wikilink match is never contained in one of these spans (`[[Alpha]]` reads as a balanced label with no destination).
2. Tree walk: `LinkMark` children of bare shortcut `Link` nodes (no `URL`/`Ref` child — including the artifact lezer fabricates inside `[[wikilinks]]` and inside literal link labels) are no longer syntax-dimmed — literal text stays literal, matching the preview. Real links keep dimmed marks.

**Parity test** (fixture `[see [[Alpha]]](https://example.com)`, `tests/note-decorations.test.ts` › "wikilinks inside existing Markdown links stay literal (preview parity)"):
- renders `NotePreview` with the fixture and asserts exactly **one** external `<a>` whose text contains literal `[[Alpha]]` and **no** `[data-wikilink-path]` element — pinned preview behavior;
- asserts `buildDecorations` produces **zero** wikilink-class decorations for the fixture and **no decoration at all** overlapping the `[[Alpha]]` label range.

## Test evidence (fix round)

- `npx vitest run tests/note-decorations.test.ts tests/note-editor.test.tsx` → **19 passed (19)** (12 decorations incl. 3 new regression/parity tests, 7 editor).
- `npx tsc --noEmit` → exit 0.
- Full `npx vitest run` at `339dc1c` worktree state → **41 files / 566 tests passed** (includes concurrent agents' landed tests).
- CI run 48130099379 on `339dc1c` → **success**.

## Concerns (fix round)

- Reference-style links **with shortcut form + a separate definition** (`[foo]` + `[foo]: …`) are not recognized as links by the textual scanner (nor by lezer) — a `[[x]]` inside such a label would still decorate. This is a cosmetic divergence; inline `[a](b)` and explicit `[a][ref]` forms — the reviewed case — are covered. Note in the parity test pins the reviewed fixture exactly.
- A note link whose label contains a wikilink (`[see [[Alpha]]](Beta.md)`) gets **no** highlight at all (lezer won't emit the outer `Link` node and the scanner only excludes; it does not decorate). The preview renders it as a link with a literal label — semantics agree, the violet highlight is simply absent until a later pass can decorate from the scanner's spans.
- `NoteEditor.tsx` needed no change for these fixes (its compartment dispatch was already correct; only the plugin ignored the facet change), so the parallel T6 edits were left untouched.

---

# Fix round 2 — new regression from round-1 fix (Important)

**Status: DONE**
**Commit:** `a3fee69` — `fix(notes): link-shape exclusion validates definitions and destinations` (pushed `13d8659..a3fee69` to `origin/Notes`; staged only `src/components/notes/decorations.ts` + `tests/note-decorations.test.ts`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48134937146 — conclusion **success** (attempt 1 failed only on the named known flake `tests/permissions-wiring.test.tsx` temp-dir race with 579/580 tests passing; `gh run rerun --failed` → green)

## Finding — text-shape link matching over-excluded wikilinks

**Fix (decorations.ts):** `findMarkdownLinks` now requires *parser-valid* links, not just balanced shapes:
- **Inline `[label](…)`:** the tail between the balanced parens must be a valid CommonMark destination + optional whitespace-separated title (`isValidLinkTail`) — angle-bracket or bare destinations, no ASCII control/space, balanced parens, nothing after the title. `(not a valid destination)` is rejected.
- **Reference `[label][ref]` / collapsed `[label][]`:** the reference must be **defined** — definition labels are collected from the parser's own `LinkReference` → `LinkLabel` nodes (parser-valid, not text-regex) and compared with CommonMark label normalization (trim, collapse whitespace, case-fold). Undefined references are not links.
- Tree-based exclusions (code/HTML/URL spans, lezer `Link`/`Image` with `URL`) unchanged; verified by parser probes that lezer emits **no** outer `Link` node for any of the flagged shapes, so the round-1 textual scanner was the sole cause.

**Regression tests** (all three required fixtures pinned on BOTH sides — `buildDecorations` output and the `NotePreview` DOM):
- `[[Alpha]][[Beta]]` → decorations: both wikilinks resolved (`Alpha.md`, `Beta.md`); preview: both paths present.
- `[see [[Alpha]]][missing]` (undefined reference) → `[[Alpha]]` decorates `Alpha.md`; preview agrees.
- `[see [[Alpha]]](not a valid destination)` (invalid destination) → `[[Alpha]]` decorates `Alpha.md`; preview agrees.
- plus a defined-reference test asserting the decorations keep the label literal (see concerns).

**Red/green evidence:** the three tests run against `339dc1c`'s scanner (`git show 339dc1c:…` swap) → **3 failed** (all three over-excluded — the reviewer's exact repro); with the fix → **4 passed**.

## Test evidence (round 2)

- `npx vitest run tests/note-decorations.test.ts tests/note-editor.test.tsx` (pre-T2-fix-rewrite state) → **23 passed (23)** — all prior tests green incl. the round-1 parity fixture, the context-repaint regression and the 8 original decoration tests.
- `npx vitest run tests/note-decorations.test.ts` after T2-fix's test rewrite landed → **16 passed (16)** for my file (their new `note-editor` tests are their work-in-progress).
- `npx tsc --noEmit` → exit 0.
- CI run 48134937146 on `a3fee69` → first attempt 579/580 with only `tests/permissions-wiring.test.tsx` (documented temp-dir race) red; rerun → **success**.

## Concerns (round 2)

- **Preview divergence, defined references (evidence-backed):** micromark parses `[ref]: …` + `[see [[Alpha]]][ref]` as a `linkReference` whose label should stay literal, but `NotePreview.tsx` `walkTree` gates `insideLink` on `type === "link"` only — `linkReference` labels are still wikilink-transformed, producing nested-anchor output. The decorations follow the reviewer's required fix (validate definition → label literal); the preview quirk lives in a read-only file and is backlog for a NotePreview task. The three reviewed fixtures pin the agreed parity exactly.
- `tests/note-editor.test.tsx` shows 8 failures in the local full-suite run — **not mine**: they come from the T2-fix agent's uncommitted rewrite of that file (verified identical failures with my `decorations.ts` delta removed; `NoteEditor.tsx` untouched since `5ab4ba9`). My commit contains only my two files.
- Reviewer-adjudicated deferrals unchanged: no violet highlight for note-link labels containing wikilink-shaped text; shortcut reference links (`[foo]` + definition) not recognized as links.

---

# Fix round 3 — link exclusion derived from the remark parse tree

**Status: DONE**
**Commit:** `b620946` — `fix(notes): derive link exclusion spans from the remark parse tree` (pushed `a3fee69..b620946` to `origin/Notes`; staged only `src/components/notes/decorations.ts` + `tests/note-decorations.test.ts`; net **−145 lines**: 77 added / 222 deleted)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48140369958 — conclusion **success** (attempt 1: 582/583 with only the ledgered `tests/permissions-wiring.test.tsx` ENOTEMPTY temp-dir race red; `gh run rerun --failed` → green)

## What changed (running rule applied)

The hand-rolled link scanner is **deleted** — `matchBracket`, `matchParen`, `findMarkdownLinks`, `normalizeLinkLabel`, `isLinkWhitespace`, `isValidLinkTail` and the lezer-based exclusion pass (LITERAL_NODES walk, `LinkReference` definition collection, `Link`/`Image` shape checks) are all gone.

Link-exclusion spans now come from the **same parser stack the preview renders with**: `unified` + `remark-parse` + `remark-gfm` (`mdProcessor.parse`). `findProtectedSpans` walks the mdast and returns the exact `position.start.offset`/`end.offset` spans of nodes the preview never wikilink-transforms: `link`, `linkReference`, `image`, `imageReference` (labels/alts/URLs render literal), `code`, `inlineCode`, `html`, and `definition` (consumed, never rendered). remark is the sole link authority wherever lezer disagrees. Offsets map straight onto document positions — no line re-mapping needed (the cursor-line rule still uses `doc.lineAt`).

Note: `unified`/`remark-parse` are not direct `package.json` entries (they are `react-markdown`'s own stack, hoisted and resolvable at root `node_modules` — the identical parser `NotePreview` renders through); `remark-gfm` is a direct dependency. `package.json` was out of scope, and nothing was added.

## Required behaviors — all pinned in `tests/note-decorations.test.ts`

1. **Adjacent wikilinks** `[[Alpha]][[Beta]]` — both decorate (`Alpha.md` + `Beta.md`), pinned on both the decorations and the `NotePreview` DOM.
2. **Undefined reference** `[see [[Alpha]]][missing]` — `[[Alpha]]` decorates; preview agrees (remark: plain text).
3. **Invalid inline destination** `[see [[Alpha]]](not a valid destination)` AND escaped-space `[see [[Alpha]]](not\ valid)` — `[[Alpha]]` decorates in both; preview agrees (remark: plain text; `\ ` is not a CommonMark escape).
4. **Valid empty destinations** `[see [[Alpha]]]()` and `[see [[Alpha]]]( )` — `[[Alpha]]` does NOT decorate (remark: real links with empty destinations); preview keeps labels literal.
5. **Valid links / defined references** `[see [[Alpha]]](https://example.com)` (round-1 parity fixture, unchanged) and `[ref]: …` + `[see [[Alpha]]][ref]` — labels stay literal. Image labels `![see [[Alpha]]](img.png)` pinned literal too.
6. **Context-repaint regression** (round 1) — "a context-only reconfiguration repaints stale decorations" unchanged and green.

## Test evidence (round 3)

- `npx vitest run tests/note-decorations.test.ts` → **19 passed (19)** (all prior tests green: 8 original, round-1 parity + context-repaint + mount, round-2 shape cases, plus the 3 new round-3 cases).
- `npx tsc --noEmit` → exit 0.
- **Red/green:** the escaped-space and empty-destination tests run against `a3fee69`'s hand-rolled scanner → **2 failed** (the exact divergences the running rule flagged: backslash-skip accepted `not\ valid`; empty tail rejected `()`); restored remark-based code → **3 passed** (destination-filtered run).
- Empirical parser probes (the same `unified`+`remark-parse`+`remark-gfm` stack) confirmed every fixture's span behavior before implementation — no shape guessing.
- CI run 48140369958 on `b620946` → attempt 1 only the ledgered permissions-wiring flake red (582/583); rerun → **success**.

## Concerns (round 3)

- `unified` and `remark-parse` resolve as hoisted transitive dependencies of `react-markdown` rather than direct `package.json` entries; if a future dependency cleanup de-dupes them, the import needs promoting to a direct dependency (`package.json` was out of scope here). They are exactly the parser versions the preview uses today.
- Preview divergence for defined-reference labels (documented round 2) persists unchanged and is pinned by requirement 5: the decorations keep labels literal per the reviewed rule, while `NotePreview.tsx` `walkTree` gates `insideLink` on `type === "link"` only (so its own render still wikilink-transforms `linkReference` labels into nested anchors). That fix belongs to a NotePreview task (file is read-only for me).
- The `note-editor.test.tsx` suite is mid-rewrite by the T2-fix agent (uncommitted); not run locally this round — CI on `b620946` is the integration gate and is green.