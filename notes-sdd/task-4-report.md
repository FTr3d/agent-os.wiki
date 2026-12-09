# Task 4 report — Slash menu at caret

**Status:** DONE
**Commit:** `ff0d1d8` — `feat(notes): slash menu at caret` (branch `Notes`, pushed `8834e7a..ff0d1d8`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48156085346 — conclusion **success** (run for headSha `ff0d1d84…`, first try)

## What changed (exactly the five scoped paths)

- `src/components/notes/slash.ts` (new) — slash model + editor extension:
  - `SLASH_ITEMS` (11 items: Heading 1–3, To-do list, Bulleted list, Quote,
    Divider, Link, Callout, Code block, Table) with `name`/`keywords`/`snippet`
    plus `group` ("Basic" | "Advanced") and optional `cursorOffset`.
  - `pickSlash(query)` — local fuzzy matcher (exact > prefix > word-prefix >
    subsequence, canonical-order tiebreak; **not** T7's `src/lib/fuzzy.ts`,
    which is untouched per the parallel constraint). `pickSlash("")` is null;
    an empty query lists rather than picks.
  - `matchSlash(query)` / `flatSlash(query)` — grouped Basic/Advanced listing;
    recents stay caller state per the brief.
  - `slashTriggerAt(state)` — `/` opens only at line start or after whitespace
    (`a/b`, `http://x` stay text); query is the non-space run before the caret.
  - `applySlash(item, state) → { changes, selection }` — replaces the typed
    `/query` trigger (or inserts at the caret) with the snippet; heading 2 on
    an empty doc produces `## ` with the cursor after it; Code block parks the
    caret between the fences (`cursorOffset`).
  - `slashMenu` extension: `slashMenuState` field (query/index/from) +
    `Prec.highest` keymap — ArrowUp/ArrowDown walk the highlight (wrapping),
    Enter applies, Esc closes; every handler defers when the menu is closed;
    read-only never opens.
- `src/components/notes/SlashMenu.tsx` (new) — React overlay: `listbox` with
  Basic/Advanced `group`s and `option`s, absolutely positioned at the caller's
  caret coordinates, active item scrolled into view, options `tabindex="-1"`
  (keyboard-only via the editor keymap; clicks are a bonus), mouse-down keeps
  editor focus.
- `src/components/notes/NoteEditor.tsx` (additive mount only) — `slashMenu`
  into `noteExtensions()`; a second update listener mirrors `slashMenuState`
  into React state; the overlay renders through a portal on `document.body`
  anchored at `view.coordsAtPos(trigger)` + scroll offsets; `pickSlashItem`
  dispatches `applySlash` + close; focusin/mousedown outside the editor or the
  menu dismisses it; `aria-activedescendant` tracks the highlight on the
  editor content. No landed behavior touched.
- `tests/note-slash.test.ts` (new, 27 tests) — brief's step-1 assertions
  verbatim (`pickSlash("h2")` → Heading 2, `pickSlash("call")` → Callout,
  `pickSlash("zzz")` → null, `applySlash(heading2, …)` → `## ` + cursor after,
  callout snippet `> [!note] ` Obsidian syntax, no HTML), plus trigger
  detection, trigger replacement, cursorOffset, field/effect behavior,
  read-only, SlashMenu rendering, and NoteEditor integration (open at caret,
  arrows navigate, Enter applies `## `, Esc closes leaving text, no open inside
  `a/b`, outside focus closes).
- `src/styles.css` — `.slash-menu*` rules right after the `note-cm` block;
  token vars only (`--raised/--border/--text/--muted/--selected`), no
  hard-coded colors.

## TDD evidence

1. Test file written first; `npx vitest run tests/note-slash.test.ts` → FAIL
   (modules missing — the true red).
2. Implemented `slash.ts`, `SlashMenu.tsx`, NoteEditor mount, styles →
   same command → **27/27 PASS**.
3. Full `npx vitest run` → **45 files / 633 tests passed** (~129 s).
4. `npx tsc --noEmit` → exit 0.
5. CI run 48156085346 (`npm test` + `npm run build`) → **success**.

## Concerns

- `SLASH_ITEM` is a superset of the brief's minimal `{name, keywords, snippet}`:
  grouping needs a home (`group`) and interior caret placement is expressed as
  `cursorOffset?`. Structural assignability to the brief's shape holds.
- Group membership was unspecified; chosen as Basic = headings 1–3, to-do,
  bullet, quote, divider, link; Advanced = callout, code block, table.
- "Link" inserts a standard markdown link `[text](url)`; wikilink `[[…]]`
  completion belongs to the `[[` autocomplete task (T12), not this menu.
- The overlay anchors at the caret rect and re-anchors on every menu state
  change, but does not track scroll/resize while simply open (a cosmetic edge;
  any edit or navigation re-anchors). Falls back to the origin if
  `coordsAtPos` returns no rect.
- A `/` trigger typed with text after the caret reads only the pre-caret run
  (by design); the menu closes when the query matches nothing and reopens if
  the query matches again.
- Parallel-agent hygiene: `server/links.ts` and `tests/rename-rewrite.test.ts`
  were dirty in the shared worktree during this task (T10/T17 work) — untouched;
  the commit contains exactly the five scoped paths.
