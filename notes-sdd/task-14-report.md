# Task 14 report — properties inspector (frontmatter ↔ properties)

**Status:** DONE_WITH_CONCERNS
**Commit:** `cfe5e20` `feat(notes): properties inspector over raw frontmatter` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48199810125 — **success** (head SHA `cfe5e2078391694356c3b488a2bf285a65f7c914`, run for `cfe5e20`; first pass failed only on the ledgered-flaky `tests/review-ui.test.tsx` (line 380 stale-copy race, unrelated surface — see Concerns), green on the single ledgered-flake rerun; base was `8ccb0f9` T12 hover-preview fix, itself green)
**Tests:** 18 new tests in `tests/note-properties.test.tsx` all green (round-trip heart: CRLF doc with list/status/checkbox/date/custom-key/comment, two property edits, every other byte identical; list stays a YAML list; comment preserved; fresh block for frontmatter-less docs; BOM; nested-key immunity; quoted-scalar symmetry; bare typed scalars; no-op edits; typed chips + add-property key search through the value/onChange path); `npx tsc --noEmit` clean; full suite 753/753 green locally and in CI; `npm run build` clean.
**Files:** `src/components/notes/properties.ts` (new), `src/components/notes/PropertiesInspector.tsx` (new), `src/components/XWorkspace.tsx` (mount, +23 lines scoped additive), `tests/note-properties.test.tsx` (new)

## What shipped

- `src/components/notes/properties.ts` (pure):
  - `parseProps(content): { props: FrontmatterProp[]; range: { start; end } | null }` with
    `FrontmatterProp = { key, value, kind: "text" | "list" | "number" | "checkbox" | "date" }`.
    Top-level keys only (an indented `icon:` under `metadata:` is nested data, never a
    property — T6 bar). Kind comes from the YAML-typed value shape (`yaml` 2.9.1 safe
    parse): boolean → `checkbox`, number → `number`, scalar string shaped `YYYY-MM-DD`
    → `date`, scalar sequence → `list`; **`refs:` stays `text` regardless of shape**.
    `value` is the decoded scalar as written (symmetric `decodeScalar` from T6's pattern,
    so `1.10` stays `1.10`), or list items joined with `"\n"`. `range` spans the whole
    block (opening `---` after any BOM → just past the closing `---` line's newline);
    `null` without a well-formed leading block.
  - `serializeProps(original: string, edits: Map<string, string>): string` — line-based
    writer that **edits only the lines a property owns** (key line + contiguous indented
    continuation lines; comments, blank lines and unindented strays always end a span and
    survive). Unknown keys render as plain text and are byte-exact when untouched. A
    property's existing kind controls the write: lists stay YAML lists (block sequence,
    one `- item` per line, `[]` when emptied), checkboxes/numbers write bare typed
    scalars, everything else goes through T6's symmetric `formatValue` (so a text edit of
    `true`/`42` stays a quoted string and the kind does not flip). New keys are inserted
    as the last block line before the closing `---` and adopt the kind of their value's
    shape. CRLF/LF convention and BOM preserved; a no-op edit (same decoded value)
    returns the original bytes untouched. Editing a document without frontmatter adds a
    fresh block at the document head (after any BOM) — see Concerns.
  - `collectFrontmatterKeys(contents)` — the cheap client-side scan primitive: union of
    top-level keys across note contents, deduped and sorted.
- `src/components/notes/PropertiesInspector.tsx` (new): collapsible panel (default open,
  reset per note via keyed mount) with one typed chip row per property — checkbox toggle,
  date input, number input, one-per-line list editor (textarea), text input for text and
  unknown/custom keys — plus "+ Add property" with a key input that filters suggestions
  over `vaultKeys` (keys already used in the vault) minus keys already in this note.
  Writes go through the same `value`/`onChange` contract as `PageIdentity`/the editor, so
  `useDraft`, the dirty guard and the save path are untouched (Review Focus 2). Styling
  is a scoped `<style>` block on token vars only (no `styles.css` touch — T15 owns it).
- `src/components/XWorkspace.tsx` (scoped additive, +23 lines): the panel mounts directly
  under the note title (`editor-heading`), shown in Edit + Preview modes and hidden in
  History (`!historyOpen`), fed `value={draft}` / `onChange={setDraft}` — the same
  value/onChange path as the editor. `vaultKeys` comes from `collectFrontmatterKeys` over
  the note contents already in hand (the trash listing carries full contents).
- `tests/note-properties.test.tsx` (new, TDD failing-first — step 2 confirmed FAIL on
  missing modules): the round-trip heart (`tags:` list, `status: in-progress`,
  `done: true`, `due: 2026-12-24`, unknown `custom-key`, comment line, blank lines, CRLF;
  edit `status` → `done` and `done` → `false`; **every other byte identical**, list stays
  a YAML list, comment preserved), plus parse kinds/range/`refs`-text/nested-key immunity,
  list edits, quoted-scalar symmetry, bare typed scalars, fresh-block creation (incl. BOM
  and re-read through `parseProps`), insertion point, no-op edits, key scan, and six
  component tests driving the chips and the add-property key search through a stateful
  harness (exactly the editor's feed-back path).

## Concerns

1. **"appends a fresh block" placement (wording deviation, deliberate).** The brief says
   editing a doc without frontmatter "appends a fresh block". A block appended *after*
   the body would not be frontmatter at all — no YAML reader (including our own
   `parseProps`, or Obsidian) would see it, and the inspector would lose the property the
   moment it was added. Implemented as a fresh block at the **document head** (after any
   BOM) — the same placement T6's `updateIdentity` uses — and the test pins that the
   result re-reads through `parseProps`. If end-of-document placement is genuinely
   wanted, it is a one-line change in `applyEdit`, but I believe the wording meant
   "adds a fresh block".
2. **Frontmatter chip-row decoration in `NoteEditor.tsx` deferred.** The brief lists it
   ("frontmatter line styled as a collapsed chip row — decoration only"), but the parallel
   constraints mark `NoteEditor.tsx`/`decorations.ts` landed/read-only and Task 15 (restyle)
   is queued behind this task; a decoration change there risks conflicts for zero
   functional value. Deferring to T15's restyle pass (or a follow-up) as directed.
3. **Vault key scan scope.** "Key search over keys already used in the vault (client-side
   scan of the listing's frontmatter)" has no data source in the current API: the file
   listing (`Entry`) carries paths only and no bulk note-content endpoint exists
   (`server/**` untouchable here). The scan (`collectFrontmatterKeys`) runs over the
   contents already client-side — the trash listing (full contents) — and the inspector
   merges in the open note's own keys; the `vaultKeys` prop is the seam where a future
   bulk listing plugs in without touching the panel.
4. **CI flake (not mine, ledgered).** First CI pass failed only `tests/review-ui.test.tsx:380`
   ("Proposal needs a fresh review" vs the stale-at-fetch copy — a fetch/write timing race
   in the proposals surface my diff cannot reach; 753/753 locally). Green on the single
   rerun per the ledgered-flake rule. Note the ledger records review-ui:274; this was line
   380 — same file, same race family; worth adding to the ledger.

## Interface summary (for later tasks)

- `parseProps` / `serializeProps` / `collectFrontmatterKeys` from
  `src/components/notes/properties.ts` (pure, no React/DOM).
- `PropertiesInspector({ value, onChange, noteKey?, vaultKeys?, disabled? })` — same
  value/onChange contract as `PageIdentity`.

---

# Fix round 1 report — structural ownership via yaml CST node ranges

**Status:** DONE
**Commit:** `a6ea58f` `fix(notes): properties ownership from yaml CST node ranges with safe-side refusals` (pushed to `origin/Notes`; base `ef21632` T12-fix r2, green)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48205498497 — **success** (run for `a6ea58ffdba1ba5b50ca32379ccfa49913ffad3f`, first pass green, no rerun needed)
**Tests:** 31 tests in `tests/note-properties.test.tsx` green incl. the untouched heart round-trip + 14 new cases (indentless lists, hidden values behind blank lines, quoted-string kinds, inline comments, quoted keys, duplicate keys, nested/block/anchor/alias/multi-line/complex-item refusals, explicit keys, invalid YAML, reason-namespace separation, read-only rows, add-form refusal); `npx vitest run tests/note-properties.test.tsx tests/note-page-identity.test.tsx` 50/50; full suite 767/767; `tsc --noEmit` clean; `npm run build` clean.
**Files:** `src/components/notes/properties.ts` (ownership rewrite), `src/components/notes/PropertiesInspector.tsx` (read-only rows, refusal surfacing, merged suggestion pool), `src/components/XWorkspace.tsx` (bounded property-key cache), `tests/note-properties.test.tsx` (extended)

## What changed per finding

1. **Ownership from `yaml` node ranges (was: indentation scanning).**
   `scanBlock` parses the block interior with `parseDocument(src, { uniqueKeys: false })`
   and binds each top-level pair to `[key.range[0], value.range[1]]` (value-end —
   verified empirically against yaml 2.9.1: node-end includes trailing comments,
   value-end does not; block-collection value ranges cover blank-line interiors and
   every item). Consequences, each pinned by a new test: indentless lists
   (`tags:\n- alpha`) parse as lists and are preserved byte-exact when another
   property is edited (a list edit rewrites them as a valid block sequence);
   blank lines inside a list can no longer hide values — the whole item set is
   inside the span, so a list edit leaves zero orphaned lines; an indented
   standalone comment after a value sits outside the value's node range and
   survives the preceding property's edit.
2. **Kinds from parsed YAML types, never decoded spelling.** `isScalar` +
   `typeof node.value` decide checkbox/number; only a PLAIN string shaped
   `YYYY-MM-DD` is a date. `status: "true"` and `count: "42"` are text with text
   inputs, and editing them writes quoted strings so the stored type never flips
   (validate-then-emit enforces the round-trip).
3. **Inline comments decoded out of scalar values.** The span ends at the
   value's value-end, so `done: true # checked` reads as checkbox `"true"`
   (checked state correct) and an edit renders `done: false # checked` —
   the comment is preserved byte-exact outside the owned span.
4. **Reader/writer key symmetry + validate-then-emit.** Quoted keys
   (`"a:b": one`) come straight from the parsed key node (decoded `"a:b"`),
   edit byte-exactly (`"a:b": two`), and every accepted write — new keys
   included — is re-parsed before the draft is emitted: the edited key must
   appear exactly once, writable, at the edited value. A write that would not
   round-trip throws a named refusal instead of emitting (the Add form shows
   the reason and keeps the draft). Adding a key already on the note is
   refused up front (`"x" is already a property on this note`) instead of
   silently creating a duplicate-key entry.
5. **Vault-key discovery no longer masquerades.** XWorkspace now keeps a
   **bounded cache** (≤ `PROPERTY_KEY_CACHE_MAX` = 100 paths) of frontmatter
   keys observed in note contents the surface has actually loaded (every
   `note` change — open, daily, restore reconciliation — plus the trash
   listing's contents) and feeds those to `vaultKeys`; the inspector merges
   the pool = vaultKeys ∪ this note's own keys and filters out keys already on
   the note (duplicates are refused per finding 4). This is real discovery
   over notes seen client-side, explicitly *not* a vault-wide scan (no bulk
   content listing exists in the API); the `vaultKeys` prop remains the named
   seam a future listing plugs into. The round-0 report claim "the inspector
   merges in the open note's own keys" is now true in code (pool merge) —
   though such keys are then filtered from suggestions because adding one
   would be a duplicate, which is why the claim had no visible effect before.

## Safety refusals (explicit refusal state; disjoint from T11)

`FrontmatterProp.readonly?: string` (property-level) and
`ParsedProps.refusal?: string` (block-level) carry named reasons; writes throw
`property "<key>" is read-only: <reason>` / `refusing to write: <reason>`.
Reasons: `nested structure`, `multi-line value`, `anchored value`,
`alias reference`, `complex list items`, `duplicate key`, `explicit key`,
`unsupported value`, `invalid YAML frontmatter`,
`frontmatter is not a property mapping`, `edit does not round-trip`,
`invalid property key`. A test pins that none of these collide with T11's
link-resolution reasons (`missing`/`ambiguous`/`resolved`). The editor body's
raw-text fallback is untouched (that path never goes through properties.ts).

## Concerns (round 1)

1. **Interior comments/blank lines inside a value's node range are owned by
   that property** (per the prescribed ownership rule: span = key+value node
   range). A comment between list items is deleted when that list is edited;
   comments/blank lines *between* properties survive byte-exact. If interior
   comment preservation on list edits is wanted, it needs item-level splicing
   (a follow-up, not a correctness bug).
2. **Kind flips are honest but possible across edits of unquoted scalars**: a
   text property edited to a bare date-shaped value becomes a date chip on the
   next parse (quoted `"2026-12-24"` stays text by design). Value round-trip is
   always enforced by validate-then-emit.
3. **Vault-key discovery is per-session and bounded** (100 paths, in-memory):
   suggestions reflect notes actually opened plus trash, not the whole vault —
   the named limitation from finding 5's second option, wired as the first
   option (bounded cache) so it is real discovery rather than trash-only.
4. **Ledger note (unchanged from round 0)**: `review-ui.test.tsx:380`
   stale-copy race belongs in the flake ledger alongside :274.

---

# Fix round 2 report — writes preserve parsed YAML types

**Status:** DONE
**Commit:** `08a696d` `fix(notes): property writes preserve parsed YAML types, never source spellings` (pushed to `origin/Notes`; base `a6ea58f`, green)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48209870788 — **success** (run for `08a696dd5555799ce84ac09f02e628aa8cb88602`; first pass failed only the ledgered `permissions-wiring` flake — 1 failing file, "App owns the Permissions utility registration…" — green on the single ledgered-flake rerun)
**Tests:** **36** tests in `tests/note-properties.test.tsx` green — heart round-trip and all prior regressions untouched, 6 new (text edits over `0x2a`/`0o52`/`012`/`.inf`/`.NaN` stay quoted strings, number/checkbox type preservation incl. refusals for `abc`/`yes`, list items stored as strings, `x: # keep` editable, text control stays text after a numeric-spelling edit); `npx vitest run tests/note-properties.test.tsx tests/note-page-identity.test.tsx` 56/56; full suite 773/773 (one local `repository-wiring` flake, green in isolation and on rerun); `tsc --noEmit` clean.
**Files:** `src/components/notes/properties.ts` (writer + validate rewrite), `tests/note-properties.test.tsx` (extended)

**Count correction:** the round-1 report above claims "31 tests"; CI logs are right — the round-1 file had **30** (18 from round 0 + 12 added). Corrected here; this round's file has 36.

## What changed per residual finding

1. **String writes quote by real parsing rules, not a regex.** `formatString`
   asks `yaml` itself (`parseDocument(value)`) whether the bare spelling reads
   back as exactly this string; anything YAML would type as non-string — every
   number spelling (decimal, hex `0x`, octal `0o`/leading-0, floats,
   `.inf`/`.nan` variants), booleans, null words, collections, comment/colon
   artifacts, whitespace losses — is emitted as a JSON-compatible quoted
   scalar. The legacy YAML 1.1 boolean/null words (`yes`/`no`/`on`/`off`/…)
   stay quoted too, for 1.1 consumers like Obsidian (yaml 1.2 core reads them
   as strings, so the parser check alone would leave them bare). Number-kind
   writes use the mirrored check (`bareReadsAsNumber`), so `count: 42` stays
   bare while garbage falls through to a string write that validation refuses.
   List items go through `formatString` and therefore always store strings.
2. **Validate-then-emit asserts the parsed TYPE.** `validateEdit` now checks
   the re-parsed property's parsed type family against the property's kind
   (string for text/date, number, boolean, list) in addition to the decoded
   value — decided on the parsed result, never on source spellings. A write
   that would type-flip (`count: abc`, `done: yes`) is refused with the named
   `edit does not round-trip` reason instead of emitted.
3. **Bonus fix (previous known limitation now removed):** `x: # keep` edits
   are no longer refused — the span floor is the key's `:`, and separator
   padding before the (zero-width) value is not owned, so the edit renders
   `x: v # keep` with the comment and spacing byte-exact. Pinned by a test;
   the round-2 dispatch allowed keeping this, it fell out of the span work.

## Concerns (round 2)

1. **Number input cleared to `""` is now refused** (`edit does not round-trip`):
   there is no empty YAML number — `count: ` is null — so the strict
   type-preservation rule refuses instead of silently storing null/string.
   The panel shows the named reason and keeps the previous value. Same for a
   checkbox edited programmatically to a non-boolean.
2. **Kind flips across edits remain value-honest** (round-1 concern 2): a text
   property edited to `2026-12-24` stores a plain date-shaped *string* and the
   chip becomes a date input on re-parse; quoted `"2026-12-24"` stays text.
   The parsed TYPE never changes silently — only the chip's affordance.
3. **Local flake observed this round (not mine):** `tests/repository-wiring.test.tsx`
   ("1 failed" in one full-suite run, green in isolation and on rerun) — worth
   ledgering alongside `permissions-wiring`/`review-ui`. CI this round hit the
   ledgered `permissions-wiring` flake once (rerun green).
