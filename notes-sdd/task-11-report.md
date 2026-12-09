# Task 11 report — `[[` autocomplete + create-on-link

**Status:** DONE_WITH_CONCERNS
**Commit:** `fbe9af9` `feat(notes): wikilink autocomplete and create-on-link` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48163932160 — **success** (run for `fbe9af9`, job `verify` green; base `d5f1d62` (Task 7 palette) was already green)
**Tests:** 15 new tests in `tests/note-wikilink.test.tsx` all green; `npx tsc --noEmit` clean; full suite green at the pushed tree (see concerns for the shared-worktree caveat).
**Files:** `src/components/notes/wikilinkComplete.ts` (new), `src/components/notes/NoteEditor.tsx`, `src/components/NotePreview.tsx`, `src/components/XWorkspace.tsx`, `tests/note-wikilink.test.tsx` (new)

## What shipped

- `src/components/notes/wikilinkComplete.ts` (new):
  - `wikilinkSource(context)` — CM6 `CompletionSource` activated after an unescaped `[[`
    trigger (query is the text between `[[` and the caret; `]]`, `[`, `]`, `|` end the
    trigger). Options come from the workspace note list carried in the
    `noteDecorationContext` facet (`notes`, `linkSettings`, `currentPath` — the same
    listing the tree uses). Fuzzy matching (exact > prefix > word-prefix > subsequence,
    the local matcher pattern shared with `slash.ts`, deliberately separate from T7's
    `src/lib/fuzzy.ts`) runs over each note's basename **and** its workspace-relative
    path; the label is the basename, or the relative path when the basename is
    duplicated (e.g. `Alpha/Plan` vs `Other/Plan`), with the full path as `detail`.
    Returned with `filter: false` so the source's own scoring/order survives. Options'
    `apply` replaces the whole `[[query` span with the finished link (consumes one
    auto-closed `]]` after the caret) and annotates `pickedCompletion`.
  - `insertLink(name, settings, notes?, from?)` — the `linkFor` producer rules, mirrored
    against `server/links.ts`: `[[Name]]` or `[Name](path)` per
    `useMarkdownLinks`/`newLinkFormat` (shortest-unique text / source-relative /
    vault-root; Markdown destinations `%20`-encode spaces and use `<…>` when needed).
    A bare name resolves against `notes` when one is given, so the emitted link is
    always backed by a real path and stays **path-qualified when the basename is
    duplicated** (`[Plan](Alpha/Plan.md)`); `shortestUnique` is a behavior-identical
    mirror of the server's. Settings `null`/unknown falls back to the documented
    default (shortest wikilinks — the same fallback `readLinkSettingsDetail` reports).
  - `wikilinkTriggerAt` / `shortestUnique` exported for reuse and tests.
- `NoteEditor.tsx` (additive): `noteExtensions()` now mounts
  `EditorState.languageData.of(() => [{ autocomplete: wikilinkSource }])` beside the
  existing `autocompletion()`. Coexistence with T4's slash menu: its `Prec.highest`
  keymap handlers return false while their menu is closed, so Enter/Escape/arrows fall
  through to `completionKeymap`; the two triggers (`[[` vs `/` after whitespace) never
  overlap. No props changed — `noteNames`/`linkSettings` already existed on
  `NoteEditorProps`.
- `NotePreview.tsx` (scoped): optional `onCreateNote?: (target: string) => void`.
  When provided, unresolved wikilinks render `role="button"`, `tabIndex=0`,
  `title="Unresolved note: {label} — Create note?"` (the ask, appended so the legacy
  title text still matches), `aria-label="Create note? {label}"` and
  `data-wikilink-target` (the target **exactly as typed** — the alias of
  `[[target|alias]]` is never used). Activation (click, Enter, Space) is one delegated
  handler on the preview container — the rendered markdown is otherwise untouched, and
  callers without `onCreateNote` get the exact pre-change markup (every existing
  `note-preview`/`history-wiring` assertion passes unmodified).
- `XWorkspace.tsx` (additive): the `NoteEditor` call now passes
  `noteNames={notePaths}` and `linkSettings` (same resolver data the preview uses);
  `NotePreview` gets `onCreateNote={createFromLink}`, which reuses the **existing
  create-note form** (`form: "note"`) pre-filled with the typed target (`Foo` →
  `Foo.md`), behind the same dirty guard and foreign-workspace block as `begin("note")`.
  Submitting runs the existing `submit()` flow and navigates to the created note.
- `tests/note-wikilink.test.tsx` (new, 15 tests): the brief's pinned expectations
  verbatim — source returns `Alpha`, `Alpha/Plan`, `Beta` for query `al` (fixture
  `Alpha.md`, `Alpha/Plan.md`, `Other/Plan.md`, `Notes/Alpha/Beta.md` — `Plan` is the
  duplicated basename, `Beta`'s path carries the `al` match);
  `insertLink("Plan", { useMarkdownLinks: false, newLinkFormat: "shortest" })` is
  `[[Plan]]`; with `useMarkdownLinks: true` (against the duplicated-basename list) it is
  `[Plan](Alpha/Plan.md)`; unresolved click in preview triggers the create flow with the
  typed name. Plus: basename fuzzy matching, apply-on-pick (wikilink and Markdown form,
  auto-close `]]` consumption), keyboard activation, resolved links never create,
  `noteExtensions` mounts the source, and the slash-menu coexistence regression.

## TDD

1. Wrote `tests/note-wikilink.test.tsx` first; ran it — fail (module missing / APIs absent).
2. Implemented `wikilinkComplete.ts`, mounted the source, added the preview prompt and
   the XWorkspace create-on-link wiring.
3. Scoped gate green (15/15); `npx tsc --noEmit` clean.
4. Full suite: one regression (`history-wiring` asserted the unresolved-link `title`),
   fixed by composing the title (`Unresolved note: X — Create note?`) instead of
   replacing it; final full-suite state green for every committed test.

## Semantic decisions (brief left these open — pinned in tests)

- **`insertLink` signature:** `insertLink(name, settings, notes = [], from?)` — the
  brief's `insertLink(name, settings)` calls work exactly as written; the optional
  `notes` list is what makes "(path-qualified when basename duplicated)" true for a
  bare name (`insertLink("Plan", mdSettings, NOTES)` → `[Plan](Alpha/Plan.md)`), and
  `from` serves the `relative` format. A bare name matching several notes takes the
  first listed one and always emits a path-qualified link, so the output itself is
  never ambiguous.
- **"with the backlink already pointing back"** is read as the outcome of creating at
  the typed name: the clicked `[[Foo]]` in the source note is the new note's backlink
  and resolves to it with **no rewrite of the source text** (pinned in the XWorkspace
  test). The create flow itself is unchanged (`api.create(path)`), per the brief's
  Step 3 ("reuses XWorkspace's existing create-note form pre-filled, then navigates").
  If the intent was instead to seed the created note's content with a link back to the
  source note (`api.create(path, content)` supports it), that is a one-line addition to
  `submit()` — flagged as a concern below rather than invented.
- **Completion while link settings are unknown** (`null`): options still complete and
  write the documented default (shortest wikilinks — same assumption the server
  reports for a missing `.obsidian/app.json`) instead of going dark during the brief
  loading window.

## Concerns

- **Ambiguity in the brief (flagged, not invented):** "with the backlink already
  pointing back" — implemented as the automatic outcome (source link resolves/backs
  the created note without a rewrite) rather than seeding the created note's content
  with a link back to the source. If the parent intended seeding, say so and it is a
  scoped one-liner.
- **Shared-worktree contention (not mine):** the full-suite run in this worktree shows
  6 failures in `tests/command-palette.test.tsx` — all six exist only in Task 7's
  *uncommitted* in-flight test additions (verified against `git show HEAD:`), their
  committed tree at `d5f1d62` is CI-green, and my commit contains only my five paths.
  CI for `fbe9af9` runs the committed tests and is **success**.
- The bare-name-with-duplicated-basename rule (first listed note) is deterministic but
  is only reachable when a caller passes a bare name plus a note list; the completion
  itself always passes concrete note paths, so the editor never guesses.

---

# Round 1 fix report — review findings (4 Important + 1 Minor)

**Status:** DONE
**Commit:** `1ace786` `fix(notes): wikilink completion — selection fidelity, relative creation, settings authority` (pushed to `origin/Notes` on top of T4's `759b59c`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48175263002 — **success** (run for `1ace786`, job `verify` green)
**Files:** `src/components/notes/wikilinkComplete.ts`, `src/components/notes/NoteEditor.tsx`, `src/components/XWorkspace.tsx`, `tests/note-wikilink.test.tsx` (NotePreview.tsx needed no change — none of the findings lived there)

## Findings → fixes → regressions

1. **IMPORTANT — root-level duplicate selection inserted the wrong note
   (wikilinkComplete.ts:134-150).** Fixed in `insertLink`: a concrete note path
   matching a listed note is now always used as given (`stripped.includes(target)`
   first) — a selection is never re-derived from the duplicated basename, so
   `candidates[0]` can no longer override it. Root-level duplicates (the one case
   `shortestUnique` degenerates to the bare basename) are now explicitly qualified
   via `qualifyRootDuplicate`: `[[/Plan]]` / `[Plan](/Plan.md)` — the resolution
   contract's explicit-root form, which resolves to the picked note in every link
   format. Regressions: "picking the completion labelled `Plan` inserts the root note
   in both orderings" (source→`apply` end-to-end for `["Folder/Plan.md","Plan.md"]`
   and reversed), "picking the folder note inserts that note in both orderings",
   "markdown links qualify the root duplicate the same way", and direct `insertLink`
   both-orderings pins. Original brief pins (`[[Plan]]`, `[Plan](Alpha/Plan.md)`)
   unchanged and still green.

2. **IMPORTANT — create-on-link ignored source-relative link semantics
   (XWorkspace.tsx:1728-1745).** New pure `deriveCreatePath(target, currentPath,
   settings)` in wikilinkComplete.ts (mirrors the reader's containment rules via
   `containedJoin`): `relative` settings join against the source note's folder
   (`[[Foo]]` from `Folder/Bar.md` → `Folder/Foo.md`), explicit `./`/`../` join the
   source folder with root containment (`[[../Foo]]` → `Foo.md`; `../../Foo` is
   refused, never clamped), explicit `/` is vault-root, `shortest`/`absolute`
   anchor at the vault root (both read back to the created note). Never substitutes
   a different existing note. `XWorkspace.createFromLink` now pre-fills the derived
   path and refuses (visible error, no form) when no contained destination exists.
   Regressions: "relative-format creation lands where the source link points, and
   ../ stays contained" (XWorkspace-level: form pre-filled `Folder/Foo.md`, created,
   navigated, original `[[Foo]]` resolves post-creation with source text untouched),
   "an explicit ../ target creates at the contained path", and a `deriveCreatePath`
   unit suite (relative join, `../` containment + escape refusal, root anchoring,
   explicit `/`, unknown-settings refusal for unqualified targets).

3. **IMPORTANT — slash/completion precedence did not hold.** T4's `759b59c`
   (`autocompletion({defaultKeymap: false})` + explicit `keymap.of` ordering + slash
   keymap claiming only while its menu is open) already resolves the
   both-menus-active case — **fix not duplicated**; slash.ts/SlashMenu.tsx untouched.
   Added only the simultaneous-activation regression: "with both menus open, Enter
   picks the slash command (T4 key ownership)" — `[[ /h` with note `A /Heading.md`
   opens the slash menu and keeps the wikilink completion active
   (`currentCompletions` asserted), Enter applies the slash command (`[[ # `) and
   the completion inserts nothing. Also corrected my coexistence comment in
   `noteExtensions()` (the old "triggers never overlap" claim was false).

4. **IMPORTANT — unknown settings silently selected a write format
   (wikilinkComplete.ts:133,262).** `DEFAULT_WRITE` fallback removed:
   `wikilinkSource` returns `null` while `linkSettings` is null (loading /
   failed / unsupported — insertion disabled, no options offered) and `insertLink`
   returns `""` for null settings instead of guessing shortest-wikilinks. Explicit
   link forms remain derivable settings-independently for create-on-link only.
   Regression: "unknown link settings disable insertion entirely" (source → null,
   `insertLink(…, null)` → `""`, explicit settings still produce `[[Alpha/Plan]]`).

5. **MINOR — escaped wikilinks triggered completion (wikilinkComplete.ts:188-203).**
   `wikilinkTriggerAt` now counts the backslash run immediately before the `[[` and
   refuses on an odd count (`\[[al` inert; `\\[[al` still triggers). Regression:
   "an escaped \[[ never triggers; an escaped escape still does".

## Verification (commands + output)

- `npx vitest run tests/note-wikilink.test.tsx tests/note-slash.test.ts tests/note-editor.test.tsx`
  → **3 files, 75 tests, all pass** (28 wikilink incl. every round-1 regression +
  T4's 33 slash tests incl. its new key-ownership regressions + editor tests — no
  T4 regressions).
- `npx tsc --noEmit` → clean (exit 0).
- `npx vitest run` (full suite) → **683/684 pass**; the single failure was the
  ledgered `review-ui:274` flake ("renders the pending proposal…", the `# Today`
  assertion region) — rerun once per the ledger rule:
  `npx vitest run tests/review-ui.test.tsx` → **14/14 pass**. No failures attributable
  to this diff.
- CI gate: pushed `1ace786` (after `git pull --rebase origin Notes`, up to date);
  https://github.com/FTr3d/agent-os/actions/runs/48175263002 — **success**.

## Concerns

- Root-level duplicates now render as `[[/Plan]]` (explicit root form) rather than
  the bare `[[Plan]]` the server's own `shortestUnique` would emit. This is
  deliberate per the finding (bare is ambiguous and reads back inert); the server
  producer still emits the bare form on rename-rewrite — a divergence between the
  editor's producer and `linkFor` for this corner that a later task may want to
  reconcile (reader-side, both resolve correctly or stay inert; nothing corrupts).
- With `newLinkFormat: "shortest"`, an unqualified create-on-link target is
  anchored at the vault root (`Foo.md`) — the link resolves after creation either
  way, but a vault convention of "create beside the source" would change this one
  rule in `deriveCreatePath` (documented in its docstring).
- The both-menus regression relies on T4's `Prec.highest` slash keymap staying
  first-claim-while-open; slash.ts is read-only for this task, so the guarantee is
  pinned by test rather than restated in code.

---

# Round 2 fix report — review residues 2 + 4, producer/rename reconciliation

**Status:** DONE
**Commit:** `4e20387` `fix(notes): wikilink create refusal, decode-once, root-qualified rename` (pushed to `origin/Notes`; file set this round: the five originals + `server/links.ts` + `tests/rename-rewrite.test.ts`; `src/demo.ts` not touched — parity guards stayed green without a demo sync)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48182459225 — first run failed on the ledgered `review-ui:274` flake alone (1 failed / 693 passed, `Unable to find an element with the text: # Today`), rerun per the ledger rule: **success** (whole run green on rerun)

## Findings → fixes → regressions

1. **RESIDUAL 2 — create-on-link didn't distinguish ambiguity from absence; double-encoded
   targets derived a path the reader can't resolve.**
   - `deriveCreatePath(target, currentPath, settings, notes)` now runs the typed target
     through the reader's own `resolveObsidianNote` contract first and derives only on
     `reason === "missing"`: an ambiguous name (`[[Plan]]` over `A/Plan.md` + `B/Plan.md`)
     is refused instead of creating a root `Plan.md` the link would still not resolve to;
     already-resolved names are refused the same way. `XWorkspace.createFromLink` passes
     `notePaths` and surfaces a precise visible error (ambiguous / resolved / escape /
     unknown-settings) with no form and nothing created.
   - Percent-decoding is now **once, consistently, on both sides**: the reader's
     `relativeJoin` (NotePreview.tsx) no longer re-decodes the already-decoded target —
     the double decode was the inconsistency (root/unqualified branches decoded once,
     the relative branch twice). `[[../A%2520B]]` now resolves and derives the same
     `A%20B.md`. `resolveRelativeNotePath` keeps its single decode for raw hrefs.
     The server port (`server/links.ts` `relativeJoin`) changed identically (parity
     pinned); `src/demo.ts` uses the real reader via import, so no demo edit needed.
   - Regressions: "an ambiguous typed target is refused; absence and explicit forms
     still derive", "XWorkspace refuses an ambiguous create-on-link visibly and creates
     nothing" (UI: no form, `createCalls` empty, alert says ambiguous),
     "a double-encoded target derives the exact path the reader resolves".

2. **RESIDUAL 4 — the completion's apply captured query-time settings.**
   - `apply` now re-reads the **current** `noteDecorationContext` facet at acceptance:
     vanishing settings insert nothing; changed settings re-derive the link (e.g. a
     known→markdown flip inserts `[Plan](Alpha/Plan.md)`, not `[[Alpha/Plan]]`).
   - Stale options are invalidated two ways: the `CompletionResult.update` hook returns
     `null` once settings vanish, and `NoteEditor` calls `closeCompletion` whenever the
     note context compartment reconfigures (the update hook alone only fires on
     typing/deletion).
   - Regressions: "settings vanishing before acceptance insert nothing", "settings
     changing before acceptance re-derive the link from current settings", "an open
     result invalidates when the settings become null".

3. **NEW IMPORTANT — editor-created explicit links broke during server rename.**
   - `rewriteLinks` now **retains** an explicit root qualification: an originally
     root-qualified target (`[[/Plan]]`, `[x](/Plan.md)`, incl. reference definitions)
     rewrites to the new note's explicit root form (`[[/Next]]` / `[x](/Next.md)`) —
     never a bare spelling that reads back ambiguous.
   - `linkTextFor`'s shortest branch now qualifies bare root duplicates exactly like
     the editor's `insertLink` (`qualifyRootDuplicate` rule: `[[/Next]]` for
     `Next.md` vs `Folder/Next.md`) — the two producers are reconciled, so new links
     (proposals, rename rewrites of unqualified links) and editor picks agree.
   - Regressions in `tests/rename-rewrite.test.ts`: "an explicit root wikilink keeps its
     root qualification across rename" (editor→rename→reader chain: `[[/Plan]]` →
     rename `Plan.md`→`Next.md` with `Folder/Next.md` existing → `[[/Next]]`, reader
     resolves `Next.md`, bare `Next` proven null), "an unqualified root link also
     survives a rename into a duplicated basename", "explicit root Markdown destinations
     keep their root form across rename", "the server producer qualifies root duplicates
     exactly like the editor's insertLink" (`linkFor` pins for both syntaxes).

## Verification (commands + output)

- TDD: 10 new tests red first (6 wikilink + 4 rename-rewrite), 38 existing green.
- `npx vitest run tests/note-wikilink.test.tsx tests/rename-rewrite.test.ts tests/note-preview.test.tsx tests/backlinks-api.test.ts tests/demo-backlinks-parity.test.ts`
  → **5 files, 96 tests, all pass** (includes the client/server resolution parity pin
  and the demo/server backlink parity guard — both police the decode and producer
  changes; no `src/demo.ts` sync required).
- `npx vitest run tests/note-slash.test.ts tests/note-editor.test.tsx` → **47 pass**
  (T4's suites incl. its key-ownership regressions untouched).
- `npx tsc --noEmit` and `npx tsc -p tsconfig.server.json --noEmit` → both clean.
- Full suite `npx vitest run` → all failures across runs were load flakes in
  `app.test.tsx` / `review-ui.test.tsx` / `permissions-wiring.test.tsx` with a different
  failing test each run; every one passes in isolation (43/43, 14/14, 60/60) and none
  reference any changed surface (0 grep hits for linkFor/resolveObsidian/wikilink/
  NotePreview/deriveCreatePath/rewriteLinks in review-ui/permissions-wiring).
- CI gate: pushed `4e20387`; run 48182459225 first attempt = the ledgered `review-ui:274`
  flake only (1 failed / 693 passed); rerun once per the ledger rule.

## Concerns

- The `linkTextFor` qualification is a (deliberate) producer divergence from
  `linkFor`'s historical output for root-level duplicates — every pinned producer test
  (ingestion, note-preview round-trips, rename-rewrite battery) stayed green, and the
  editor/server producers now agree, but the server's `shortestUnique` helper itself is
  unchanged (its unit pins are contract).
- `deriveCreatePath` now refuses any target that is not strictly `missing` under the
  current settings — including a stale "resolved" race — which is the safe side but
  means create-on-link is unavailable while an ambiguous name is being disambiguated
  (the visible error says exactly that).
- The `review-ui:274` family of flakes is widening locally under parallel load
  (different review-ui/app tests per run); all pass in isolation and CI reruns confirm
  the ledgered classification.

---

# Round 3 fix report — update hook must not freeze the open result

**Status:** DONE
**Commit:** `f6ad23c` `fix(notes): wikilink update hook never freezes the open result` (pushed to `origin/Notes`; only `src/components/notes/wikilinkComplete.ts` + `tests/note-wikilink.test.tsx` touched — no other file needed a change)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48186406707 — first run failed on the ledgered `permissions-wiring` ENOTEMPTY flake alone (`rmdir '/tmp/agent-os-permissions-wiring-…'`), rerun per the ledger rule: **success** (whole run green on rerun)

## Finding → fix → regressions

**NEW IMPORTANT — the round-2 `update` hook froze the result** (wikilinkComplete.ts:443-446):
returning the previous result whenever settings existed made CodeMirror re-adopt its
stale `from`/`to` and options — accept after `[[al`→`p` produced `[[Alpha]]p`, and
`[[alx` kept offering `Alpha`. Mechanism (from `ActiveResult.updateFor`): the returned
result's own `from`/`to` become the active range, while a `null` return drops the
source to `Pending` and the driver re-queries the source fresh.

Fix: the hook now keeps the cached result **only while the trigger is identical**
(same `from`, same caret, same query text captured at build time) and returns `null`
otherwise, so any query/range change re-queries the source fresh. The null-settings
invalidation is retained as the first check (unchanged round-2 behavior). Nothing else
in the module changed — `filter: false`, the apply-time settings revalidation and the
`closeCompletion` reconfigure guard from earlier rounds are untouched.

Regressions (in "the update hook never freezes the open result"):
- "typing into the open completion and accepting replaces the whole trigger" — real
  `input.type` transactions (the only kind CodeMirror routes through `update`):
  `[[al` → open → type `p` → `acceptCompletion` → doc exactly `[[Alpha]]`. **Red first
  with the exact reviewer symptom** (`expected '[[Alpha]]p' to be '[[Alpha]]'`).
- "typing into the open completion with zero fresh matches offers nothing" — `[[alx`
  offers nothing, `acceptCompletion` returns false, doc untouched.
- "the update hook drops the result on any query or range change" — unit pin: query
  grown (`[[alp`) and caret moved both return `null`.

Preserved per instruction: the known→null invalidation regression ("an open result
invalidates when the settings become null" — still `null` for the stale context,
`toBe(result)` for an identical live context) and the both-menus precedence regression
("with both menus open, Enter picks the slash command").

## Verification (commands + output)

- TDD: the two behavioral regressions written first; red run reproduced the exact bug
  (`1 failed | 35 passed`, `AssertionError: expected '[[Alpha]]p' to be '[[Alpha]]'`).
- `npx vitest run tests/note-wikilink.test.tsx` → **37/37 pass** after the fix.
- `npx vitest run tests/note-wikilink.test.tsx tests/note-slash.test.ts tests/note-editor.test.tsx tests/rename-rewrite.test.ts tests/demo-backlinks-parity.test.ts`
  → **5 files, 99 tests, all pass** (T4's slash suite and every prior round's
  regression untouched).
- `npx tsc --noEmit` + `npx tsc -p tsconfig.server.json --noEmit` → both clean.
- Full suite `npx vitest run` → **47 files, 697 tests, all pass** — no flakes this run.
- CI gate: pushed `f6ad23c`; run 48186406707.

## Concerns

- One nuance discovered while reading the driver: `sortOptions` does not re-filter
  `filter: false` results, so the (b) behavior (zero fresh matches) is enforced purely
  by this hook's re-query path — the unit pin covers the mechanism directly in case a
  future driver change alters the integration path's timing.
- The hook compares the trigger captured at query time; a document change that leaves
  the trigger text byte-identical (e.g. an edit elsewhere on the same line far from the
  caret) still re-queries — deliberately conservative, sources are cheap and correct
  beats cached.
