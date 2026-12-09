# Task 17 report — Demo-mode parity (schema v7)

**Status:** DONE
**Commit:** `ebf2202` — `feat(demo): schema v7 and full notes parity` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48252912535 — **success** (npm test + npm run build green on first run; no flake rerun needed)
**Tests:** 847/847 passing (56 files) locally before push; includes the new 5-test `tests/demo-parity.test.tsx` and the committed parity guard `tests/demo-backlinks-parity.test.ts`. `tsc --noEmit` and `tsc -p tsconfig.server.json` clean; `vite build` clean.

## What landed

1. **Shared pure link module — `shared/links.ts` (NEW).** Extracted the pure
   machinery from `server/links.ts` verbatim (`buildBacklinkIndex`,
   `rewriteLinks`, `resolveObsidianNote(Path)`, `linkFor`/`linkTextFor`,
   `shortestUnique`, `objectRef`, `LinkSettings`/`DEFAULT_LINKS`, the remark
   link-extraction internals). No node imports: `node:path.posix` usage
   (basename/dirname/relative) is replaced by a minimal documented posix port
   (the only non-verbatim addition). `server/links.ts` now holds just the
   vault-settings file reads and **re-exports** everything from
   `shared/links.js`, so every existing `server/links.js` import stays valid.
2. **Demo dedupe — `src/demo.ts`.** The ~330-line duplicated client-side
   backlink port (remark port + `posixBasename`) is deleted; the demo adapter
   now calls the shared `buildBacklinkIndex`/`rewriteLinks` — one code path for
   demo and server. One `DEMO_LINKS` constant (shortest wikilinks) is the
   single source of truth for `getBacklinks`, `linkSettings` and rename.
3. **Schema v7.** `State.version: 7`; chained migration gains a v6→v7 stub
   (`{ version: 7 }` only — `backlinksIndex` is a derived view computed on
   demand from demo notes, never stored, mirroring the server's on-request
   build); `validState` accepts v7; `read()` persists a validated migration
   once at v7. The v5→v6 intermediate cast is now typed as its real shape
   (`Pick<State, …> & { version: 6 }`) instead of `State`.
4. **Demo rename = server `store.rename` parity.** `rename` now resolves links
   against the pre-move note listing and re-points every link that resolved to
   the old path through the shared `rewriteLinks` semantics (Task 10 + fix
   rounds: first-definition precedence, angle/whitespace destinations, root
   qualification `[[/Plan]]`, per-link written syntax, byte-exact surroundings).
   Rewritten files get new revisions (stale write → 409); byte-identical
   rewrites churn nothing (no write, no revision); the moved note's own links
   follow it from its new location. Returns `RenameResult` (`Note`-mirrored top
   level + `note` + sorted `rewritten`), same shape as the server response.
5. **`tests/demo-parity.test.tsx` (NEW, 5 tests):** chained v1→v7 migration
   preserves the visitor's data and v6→v7 round-trips byte-identically except
   the version; demo `getBacklinks` equals the pure `buildBacklinkIndex` over
   the same notes (incl. code/HTML exclusion classes); demo rename equals the
   pure `rewriteLinks` output byte-for-byte with revision bumps + 409 staleness
   + rewritten links still resolving; byte-identical rewrites churn nothing;
   the demo adapter's content fetch drives the client-side `NotePreview` embed
   pipeline end-to-end (real demo adapter behind the lazy `api.note`).
6. **`tests/demo.test.ts`** — three `version` literals updated 6→7 (the schema
   these tests pin); required by the bump, nothing else touched.

## Verification

- TDD: failing test first (import failure on `shared/links`), then implement.
- Extraction drift check: `backlinks-api`, `rename-rewrite`, `demo-backlinks-parity`,
  `ingestion`, `note-preview` suites (70 tests) green right after the move,
  before any demo change.
- Full suite 847/847 green (one intermediate run hit a single unrelated flake;
  clean on rerun — consistent with the ledgered flakes).
- Demo-mode click-through (VITE_DATA_MODE=demo dev server): app boots with the
  DEMO banner, Notes surface, note pane with properties (Add icon/cover) and
  Backlinks pane render; localStorage shows `version: 7`. Editor/slash/gutter/
  tabs surfaces are exercised by the automated suites (demo-ui, note-editor,
  note-slash, note-gutter, notes-panes, note-embeds) rather than manually.

## Concerns

- Task 16's fix round committed into the same branch while I worked
  (`8474f66`, their files only — no overlap); my push published that commit
  along with mine. Their own `5250a24` run had already passed CI.
- The posix port in `shared/links.ts` is faithful on the vault path domain
  (workspace-relative, no trailing slashes/empty segments — enforced by
  `isSafeNotePath`/path validation) but is a reimplementation of three
  `node:path.posix` functions; the server suites pin its behavior.
- `tests/demo-backlinks-parity.test.ts`'s header comment still describes the
  deleted duplicated port; left untouched per the "it will police you" rule —
  it passes unchanged (it now compares shared-vs-shared through the adapter
  wiring, while `backlinks-api.test.ts` still pins the NotePreview port).


---

# Final-review repairs — links machinery cluster (repair 2 of 3)

**Status:** DONE
**Commit:** `88f2d04` — `fix(notes): moved-note outgoing links, producer round-trip validation, decoded extraction, reference-label links` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48263868495 — **success** on first run (npm test + npm run build; no flake rerun needed)
**Tests:** full suite 862/862 green (56 files) locally before push (includes track C's concurrent commit `06686f5`, disjoint files); `tsc --noEmit` and `tsc -p tsconfig.server.json` clean. The mandated scoped run (rename-rewrite, note-wikilink, demo-parity, demo-backlinks-parity, note-preview) is 107/107.

## What landed (findings 2, 3, 4, 6)

1. **(2) Moved note's outgoing references — `shared/links.ts` (`rewriteLinks`),
   covered server (`server/store.ts` rename docstring) + demo (`src/demo.ts`
   comment sync; both call sites already consume the moved note's rewritten
   content).** New moved-note pass: every wikilink/embed/Markdown link/
   reference-destination in the moved note resolves against its PRE-move
   location and the pre-move listing; links that resolved to the renamed note
   follow it (self-links), and other outgoing links are rewritten ONLY when
   the same text would mean a different note (or nothing) from the new
   location and post-move listing. Previously-resolved targets keep their
   target; unresolved/ambiguous links stay byte-identical. Replacements keep
   the link's written syntax and splice only the target span (aliases,
   headings, `#frag`/`?query` suffixes byte-exact). Tests cover server
   (wikilink, Markdown, embed, heading, alias, reference-definition,
   `note:` exact), CRLF sources, meaning-unchanged byte-identity (incl. a
   no-revision-churn pin), and re-target prevention (relative-format
   `[[B]]` that would land on a same-named note in the destination folder).
   Demo parity test asserts the demo rename equals the pure rewrite verbatim
   (CRLF + heading + alias) and the demo's own backlink derivation sees all
   four re-pointed shapes.
2. **(3) Producer round-trip validation — `shared/links.ts` (`linkTextFor`,
   used by rename rewriting) and `src/components/notes/wikilinkComplete.ts`
   (`insertLink`, the completion producer).** After deriving the link text,
   both resolve it back through the reader's `resolveObsidianNote` contract
   against the POST-operation namespace and the writing note's source path
   (Markdown destinations validated in the reader's own input shape —
   `.md` suffix + one percent-decode); a spelling that does not resolve to
   the selected target is replaced by the explicit root-qualified target.
   The review's scenario is pinned end-to-end: renaming `A.md` to
   `Folder/New.md` while `Folder/Folder/New.md` exists now emits
   `[[/Folder/New]]` / `[markdown](/Folder/New.md)` from `Folder/Source.md`
   (the old `[[Folder/New]]` read back as null) — and both producers'
   outputs re-index as backlinks (no 0-backlinks gap). insertLink coverage
   includes the completion `apply` path end-to-end.
3. **(4) Decoded extraction alignment — `shared/links.ts` (+ reader
   alignment in `src/components/NotePreview.tsx`).** Shared wikilink
   extraction and rewriting now run on the parser's DECODED text node value
   with the reader's decoded-text/source-offset tiling (`valueSourceChunks`
   ported verbatim from NotePreview) mapping every occurrence and target
   span back to raw source offsets. `![[A&amp;B]]` is now the mention of
   `A&B.md` for `buildBacklinkIndex` and `rewriteLinks` — the rename splices
   only the target's raw span and preserves the author's spelling around it
   (an entity-spelled alias survives byte-exact). Escaped occurrences stay
   untouched. Escape detection itself now uses the same mapping in BOTH the
   reader (`isEscapedOccurrence`) and the shared port — the previous 1:1
   backslash walk misaligned after any character reference in the node, so
   the renderer linked text the author escaped (the shared port, previously
   raw-based, got this right; the port would have regressed it). Renderer,
   index and rename are pinned together by a renderer→index→rename
   round-trip test (character-reference embed + alias link + escaped line).
4. **(6) Defined-reference labels — `src/components/NotePreview.tsx`
   (`walkTree`).** `linkReference` now passes `insideLink` exactly like
   `link`: `[[[B]]][ref]` with `[ref]: C.md` renders one anchor whose label
   is the literal `[[B]]` (previously the label's wikilink split out a
   second, contradictory link — "B nested in C"). Pinned by a rendering
   regression (single anchor, literal label, no nested anchor/wikilink).

## Verification

- TDD: each fix red first (reproduced the review's runtime findings as tests:
  the moved-note test's expected bytes failed before the pass, the ambiguity
  test emitted `[[Folder/New]]`, the index missed `A&amp;B`, the reference
  test saw the nested anchor).
- Full suite 862/862 (56 files) green; scoped mandated run green; both tsc
  projects clean.
- CI gate: run 48263868495 on `88f2d04` green first try.

## Concerns

- Track C's commit `06686f5` landed in the shared worktree mid-flight
  (disjoint files; it also declared `micromark-util-decode-string` a direct
  dep — which `shared/links.ts` now imports, so the transitive-import caveat
  is resolved). My commit rides on top of theirs; the full-suite run covers
  both changesets.
- Scope note for the reviewer: the escape-check fix in `NotePreview.tsx`
  (finding 4 alignment) changes renderer behavior in one edge the review did
  not name — a backslash escape preceded by character references in the SAME
  text node previously rendered as a live link (1:1 walk misalignment). All
  sides (renderer, index, rename) now agree on the mapping-based rule, which
  matches the pre-decode raw-scan semantics and the author's escape intent.
- `linkTextFor` validates the path-text as a Wikilink reader input; the
  Markdown reader input differs only for percent-spellings in names
  (`%`-containing paths are a pre-existing decode-once quirk in both
  producers, unchanged).
- Percent-encoded note names (`A%20B.md`) still don't round-trip through
  producers or reader (pre-existing decode contract gap, out of scope).