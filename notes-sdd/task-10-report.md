# Task 10 report — Rename/move link rewriting

**Status:** DONE_WITH_CONCERNS
**Commit:** `5e9a936` `feat(server): rewrite links on rename/move` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48149533562 — **success** (npm test + build green on first run, no flakes)
**Files:** `server/links.ts`, `server/store.ts`, `shared/types.ts`, `tests/rename-rewrite.test.ts` (created)

## What shipped

- `shared/types.ts` (appended at end, nothing reformatted): `RenameResult`.
- `server/links.ts`:
  - `rewriteLinks(files: { path: string; content: string | null }[], from, to, settings): { path: string; content: string }[]` — pure. Returns new contents for every file that referenced `from`; unreadable entries (`content: null`) keep their namespace (duplicate basenames stay ambiguous) but contribute no rewrites.
  - `linkTextFor` — the path-text half of `linkFor` (shortest-unique / source-relative / vault-root) factored out so `linkFor` and the rewrite share one rule; `linkFor` behavior is unchanged (refactor only, ingestion parity tests untouched).
- `server/store.ts` (`rename`): resolves links against the pre-move vault (same listing + exclusions as `GET /api/backlinks`), applies rewrites in the same mutation as the move, publishes each rewritten file through the existing `atomic` write path (so recovery journaling covers them), and returns `{ note, rewritten }`.
- `tests/rename-rewrite.test.ts`: 8 tests (brief's scenario + format matrix + syntax preservation + reference definitions + self-links + no-op move + unreadable namespace).

## TDD

1. Wrote `tests/rename-rewrite.test.ts` first; ran it — 8/8 fail (no `rewriteLinks`, no result shape).
2. Implemented DTO + `rewriteLinks` + `store.rename` integration.
3. Scoped gate: `npx vitest run tests/rename-rewrite.test.ts` → **8/8 pass**;
   `npx tsc --noEmit` and `npx tsc -p tsconfig.server.json --noEmit` → both clean.
4. Full suite `npx vitest run` → **43 files, 603 tests, all pass** (includes the concurrent
   Task 9 commit `478214b` already in the tree at run time).

## Semantic decisions (brief left these open — pinned in tests)

- **Only resolved links move (Review Focus 3).** A link is rewritten iff it resolved to
  `from` in the pre-rename namespace through the same `resolveObsidianNote` contract the
  reader and the backlink index use. Ambiguous and unresolved links are byte-identical
  after (pinned with `D.md`'s `[[Notes]]` / `[y](Notes.md)` / `[[Nope]]`). Under
  `newLinkFormat=relative`, `[x](B.md)` from `C/` means `C/B.md` and never resolved to
  `B.md` — it stays untouched (pinned).
- **Each link keeps its written syntax; only the target text is re-pointed** per
  `newLinkFormat` ("re-pointed per the vault's `newLinkFormat`", Step 1). `[[B|alias]]`,
  `[[B#Head]]`, `![[B]]`, labels and titles are preserved byte-exact around the replaced
  target; `note:` URLs become `note:` + `encodeURIComponent(newPath)` (the reader's exact
  form). Reference links rewrite the *referenced* definition's destination once.
- **Definitions are link machinery (Task 8 taxonomy):** a definition is rewritten only
  when a reference resolves through it to `from`. Unused/shadowed definitions stay
  byte-identical (pinned: `[unused]: B.md`).
- **Self-links follow the move.** `[[B]]` inside `B.md` resolved to `from`, so it is
  rewritten into the moved note's content; relative text is computed from the note's NEW
  location (pinned). The moved note is reported as `note`, never inside `rewritten`.
- **No-op rewrites don't churn revisions.** A move that keeps link text valid (e.g. `B.md`
  → `Archive/B.md` keeps `[[B]]`) writes nothing and `rewritten` stays `[]`, so the
  pre-rename revision remains valid (pinned). Files that do change bytes get new
  revisions and stale writes get a clean 409 (pinned, Review Focus 4).

## Concerns

1. **`RenameResult` shape (the one real judgment call).** The plan says `store.rename`
   "returns `{ note, rewritten: string[] }`", but the `/rename` response has always
   serialized as a bare `Note` and two out-of-scope consumers read it that way
   (`tests/api.test.ts:254` `renamed.data.revision`; `src/api.ts` `request<Note>` +
   `XWorkspace.tsx:2044` `setNote(renamed)` — the last two are Task 9's files and could
   not be touched while it runs). A strictly nested `{ note, rewritten }` would fail
   `tests/api.test.ts` (violating "full suite — expect PASS") and silently break the UI
   rename flow with no in-scope fix. `RenameResult` therefore mirrors the moved note's
   fields at the top level (`Note & { note: Note; rewritten: string[] }`): `note` and
   `rewritten` are present exactly per the contract, and every existing consumer keeps
   working. Cleanup (drop the mirror, unwrap in `src/api.ts`/`XWorkspace`) belongs to
   Task 17's adapter-parity pass or a later fix round with the wider file scope.
2. **Demo adapter drift (Review Focus 5, Task 17 scope):** `createDemoApi.rename` still
   returns a bare `Note` without rewriting links or reporting `rewritten`.
3. **Outgoing relative links of the moved note are not fixed.** Only links referencing
   `from` are rewritten (the brief's Produces contract). Under `newLinkFormat=relative`,
   the moved note's own links to *other* notes may now resolve differently at its new
   location — Obsidian fixes these too. Out of the stated contract; flagging for the
   final review.
4. Per-file writes are atomic and fsynced but not a single crash-proof transaction
   (the move publishes first, then rewrites); the recovery journal written by
   `recovery.mutate` around the whole `store.rename` call is the intended backstop,
   matching the pre-existing rename's durability model.


---

## Fix round 1 (QUALITY: 2 Important — Markdown-link destination rewrites)

**Commit:** `8834e7a` `fix(server): rewrite links on rename/move — angle and whitespace destinations`
**Files:** `server/links.ts`, `tests/rename-rewrite.test.ts` (both reviewer repros added as regressions)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48154486799 (`8834e7a`) — **success**
(first attempt failed only on the ledgered `permissions-wiring` ENOTEMPTY teardown
flake — the single permitted rerun of that job went green end-to-end)

### Finding 1 (Important) — angle-form destinations nested and corrupted

`[x](<B.md>)` renamed to `Archive/New Name.md` produced `[x](<<New%20Name.md>>)`:
`markdownHref` re-wrapped the replacement in its own `<…>` and the span spliced it
INSIDE the destination's existing brackets. `<<…>>` is not a CommonMark link, so the
rewritten link stopped resolving (the reported 0-backlinks-after-rewrite symptom).

**Fix** (`server/links.ts`): `destinationSpan` now reports `bracketed`; when the
destination sits inside existing `<…>`, the rewrite emits the `%20`-encoded text bare
(`New%20Name.md`) into those brackets instead of re-wrapping. `markdownHref(text,
bracketed)` keeps `linkFor`'s unbracketed output byte-identical. Applies to inline
links and `[id]: <…>` definitions alike; `note:` URLs are untouched (exact form,
encoded as before).

### Finding 2 (Important) — leading whitespace after `(` corrupted the destination

`[x]( B.md)` (CommonMark-legal) produced `[x](<New%20Name.md> B.md)`: `destinationSpan`
took its start at the whitespace, yielding an empty span before the destination, so the
replacement spliced in front of the old destination text (a title-less non-link).

**Fix** (`server/links.ts`): the whitespace skip after `(`/`:` is now applied to both
link and definition forms before the span start, so the splice covers the destination
itself; the user's whitespace stays byte-exact outside the span (`[x]( <New%20Name.md>)`).

### Tests (TDD: both repros red with the reviewer's exact corrupt outputs, then green)

- `angle-form destinations keep their brackets when the new name has spaces` — asserts
  `[x](<New%20Name.md>)` / `[y](<New%20Name.md>)` output (pre-fix: `<<New%20Name.md>>`)
  AND that `buildBacklinkIndex` reports both rewritten links resolving (the reviewer's
  0-backlinks symptom), one hit per source line.
- `leading whitespace after '(' is left in place and the destination is re-pointed` —
  asserts `[x]( <New%20Name.md>)` (pre-fix: `[x](<New%20Name.md> B.md)`) plus the
  backlink resolution.

One probe assertion was tightened during the fix: two rewritten links on two lines give
two linked hits (both `source: "A.md"`), pinned as `{source, line, context}` pairs.

Note on the review text's repro string: `[x](<B.md.md>)` does not resolve to `B.md`
under the pinned resolution contract (the suffix rules strip one extension per side,
so `B.md.md` matches only a file `B.md.md`), and the runtime confirmed it is left
byte-identical (correct per Focus 3). The nesting repro is the angle form with a
resolving target (`<B.md>`, `<B>`), which reproduces the exact `<<New%20Name.md>>`
corruption; the regression uses those.

### Gates

- `npx vitest run tests/rename-rewrite.test.ts` → 10/10 (8 pre-existing + 2 regressions).
- Targeted linkFor-consumer suites (`ingestion`, `note-preview`, `backlinks-api`,
  `rename-rewrite`) → 65/65 (the `markdownHref` refactor is shared with `linkFor`).
- `npx tsc --noEmit` + `npx tsc -p tsconfig.server.json --noEmit` → clean.
- Full suite in CI: first run green except the ledgered `permissions-wiring` ENOTEMPTY
  teardown flake (43/44 files, 605/606 tests passed — rename-rewrite and T9-fix's
  `demo-backlinks-parity` included); rerun per the ledger rule.

### Concerns

Same as round 0 (kept, unchanged): `RenameResult` top-level mirror is a compat shim for
out-of-scope `/rename` consumers (cleanup at Task 17); demo adapter link-rewriting is
Task 17 scope; the moved note's outgoing relative links are not rewritten (outside the
Produces contract); per-file writes are atomic but not one crash-proof transaction.