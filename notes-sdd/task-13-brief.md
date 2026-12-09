### Task 13: Embedded notes (`![[...]]`)

**Files:**
- Modify: `src/components/NotePreview.tsx` (embed rendering), `src/components/notes/decorations.ts` (CM embed widget), `src/styles.css` (embed card + source chip)
- Test: `tests/note-embeds.test.tsx`

**Interfaces:**
- Consumes: `resolveObsidianNotePath` + the preview render pipeline (`NotePreview`); note content fetch (existing read API, works in demo too).
- Produces: `EmbedOptions = { depth: number; maxDepth: 2; onOpenNote }` threaded through `NotePreview` — an embed renders the target note's content via `NotePreview` recursively at `depth + 1`, read-only, wrapped in a card with a source chip (`source · open` → `onOpenNote`); `![[note]]` and `![[note#heading]]` only — block-ID (`^id`) embeds stay deferred; a self-embed, a cycle, a depth overflow, or an unresolved target renders an inert chip labeled `embed: <target>`, never a guess.
- CM side: `![[...]]` line renders as the embed block widget in live preview; the raw text is untouched underneath (substrate rule).

- [ ] **Step 1: Write the failing test** — fixture: `A.md` embeds `![[B]]`, `B.md` embeds `![[A]]`, `C.md` embeds `![[C]]` and `![[Nope]]`; assert `A` renders `B`'s content at depth 1, the `A`-cycle chip at depth 2, `C`'s self-embed and `![[Nope]]` as inert chips, every embed card carries a source chip calling `onOpenNote` with the target path.

- [ ] **Step 2: Run** `npx vitest run tests/note-embeds.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — embed resolution in the existing rehype walk; CM widget reuses the same `NotePreview` at `maxDepth`; embed content fetched on render (no cache until proven slow).

- [ ] **Step 4: Run** `npx vitest run tests/note-embeds.test.tsx` then full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(notes): read-only note embeds with cycle protection`

## Phase 3 — Structure + polish

