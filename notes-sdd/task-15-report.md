# Task 15 report — app-wide fluidity restyle + note nav history

**Status:** DONE
**Commit:** `63d1e25` `feat(app): unified type scale, hairline elevation, note nav history` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48217740812 — **success** on `63d1e25` (npm ci / npm test / npm run build all green, first attempt; no ledgered flakes hit)
**Tests:** 791/791 green locally (773 baseline + 18 new in `tests/note-nav-history.test.ts`, `tests/note-nav-history-wiring.test.tsx`, `tests/workspace-state.test.ts`); `tsc --noEmit` clean; `npm run build` clean.

## What landed

- **Type scale (produces `editor body 16px/1.7, UI 13px/1.4`)** — `src/styles.css`: body 13px/1.4; `.markdown-editor` 16px/1.7. The live-preview editor's type is pinned by CodeMirror's injected theme (`NoteEditor.tsx` `noteTheme`, unlayered, 12px/1.9) which layered rules cannot beat, so `styles.css` reasserts it with an unlayered higher-specificity rule (`.markdown-editor.cm-editor .cm-scroller`, 16px/1.7) — verified in a real browser (`getComputedStyle` 16px / 27.2px = 1.7). The reading body (`note-preview.css` `.note-preview--rich`) is 16px/1.7 too.
- **Document column ~700px + full-width toggle** — `XWorkspace.tsx` Notes toolbar gets a `Full width` toggle (`aria-pressed`) switching `data-doc-width="column|full"` on the workspace root; the column caps `.markdown-editor` and the rich preview at `max-width: 700px`, centered. Persisted **per workspace** (verified live: `{"x-canonical":{"noteFullWidth":true}}` survives reload).
- **Hairline elevation** — `styles.css` carries borders-only elevation (no drop shadows in the app shell; the only shadow is the inset selection stripe on `.review-row.selected`). Shadows remain only where they belong (modals/menus in the shadcn components). See "left for owning cleanups" for the review.css exceptions.
- **Radii — 6px control / 10px card** — `styles.css` normalized: cards (`kanban-column`, `task-card`, `task-form`, `x-layout`, `work-layout`, `project-card`, `projects-layout`, `review-layout`, `surface-loading`, `slash-menu`) → 10px; controls (`badge`, `tag`, `file-row`, `nav-item small`, gutter handles, `status-chips button`) → 6px. Pill shapes (999px chips, 50% circles) untouched.
- **Note nav history (`Ctrl/Cmd+[` / `Ctrl/Cmd+]`)** — new pure module `src/components/notes/navHistory.ts` (bounded stack, browser back/forward semantics: reopen dedupe, forward-tail truncation, 100-entry bound; key matcher + window installer with an enabled gate). Wired in `XWorkspace.tsx`: every note view change records (tree/search/backlink opens, resolved link clicks, external `openNote` deep links via `requestedPath`, daily note, create-on-link landing); history moves re-open with `fromNavHistory` and never record; the binding is gated on the Notes surface being active (Notes stays mounted behind other surfaces) and the move runs through the existing unsaved-draft guard.
- **Link-hover consistency (`NotePreview.tsx` + `note-preview.css`)** — one hover contract for every link shape: all links (plain, wikilinks, resolved `.md` links) carry the connection accent (`--link` violet, matching the editor's resolved links) and strengthen their underline on hover; resolved `.md` anchors now also carry `note-preview__wikilink--resolved` so the hover-relevant classes are identical across resolved shapes. Unresolved/static shapes stay visually distinct (dashed, inert).
- **Sidebar.tsx** — nav/utility/secondary labels aligned to the UI scale (13px/1.4 nav, 11px/1.4 secondary) via explicit leading on the existing sizes.

## Hard-coded-hex sweep (Step 2)

`grep '#[0-9a-fA-F]{6}' src/` excluding `tokens.css`: **zero matches** — nothing to convert. Notes:
- The three `<style>` blocks (`BacklinksPane`, `PageIdentity`, `PropertiesInspector`) are already token-clean (var() only, no hex); internals left untouched for their owning cleanups (T9's ledgered `<style>` → `x-workspace.css` move).
- Pre-existing 3-digit `#fff` (T1 review parked as T15 scope): `styles.css:118` (`.primary` label), `task-workflows.css:65` (checkbox glyph), `shadcn-theme.css:18` (`--color-primary-foreground`). **Not safe to convert**: no Task-1 token expresses "white on accent fill" in both themes (`--surface` is #fff only in light), and the task consumes Task-1 tokens only — converting would change dark-theme appearance or require a new token. Left as-is; needs a token decision.
- `review.css:12/:740` use hard-coded `rgba(6, 8, 16, …)` shadows (not hex, outside sweep scope): `.review-surface`'s drop shadow violates hairline elevation (panel, not modal/menu) and belongs to the Review stylesheet's owning cleanup. Same for shadcn `shadow-xs` on inputs (Tailwind default rgba).

## Workspace state JSON — assumption (please confirm)

The plan says the full-width toggle is "persisted per workspace in existing workspace state JSON", but no per-workspace UI-state store exists in the client (the only durable client state is `agent-os-theme` and the demo storage; the server's `data/state/*.json` store has no UI-state route, and `server/**` was do-not-touch). I implemented `src/workspaceState.ts`: one JSON document in browser storage (`agent-os-workspace-state-v1`) mapping workspace id → UI state, with an in-memory fallback when storage is blocked. If the intended store is the server-side workspace registry JSON, that needs a small server route (out of this task's bounds) and the toggle should be re-pointed at it.

## Left for owning cleanups (unchanged by design)

- `<style>`-block internals (BacklinksPane/PageIdentity/PropertiesInspector) — T9 deferral covers the stylesheet move.
- `review.css` surface shadow + rgba shadows; shadcn input `shadow-xs`; `task-workflows.css`/`shadcn-theme.css` `#fff` (needs the on-accent token decision).
- `x-workspace.css`/other component stylesheets keep their own radii/type values (task scope was `styles.css` + the named components).
- Visual observation (pre-existing, not from this change): the CodeMirror gutter renders with the default light gutter background in dark theme (`noteTheme` does not style `.cm-gutters`); cosmetic, owner = the editor task line.

## Verification performed

- Full suite 791/791 (vitest), `tsc --noEmit` clean, `npm run build` clean, CI green on the exact pushed SHA.
- Real-browser pass (vite + `VITE_DATA_MODE=demo`, 1440×900): dark and light themes render; note view shows the `Full width` toggle; computed editor type 16px/1.7; `data-doc-width` flips column↔full and `max-width` follows (700px ↔ none); the preference round-trips through the workspace state JSON across a reload.
- Nav history: covered by unit tests (stack semantics, key mapping, installer gate/uninstall) and jsdom wiring tests (back/forward through opened notes; unresolved-path click records nothing while the created note's landing records, so Back returns to the source note; duplicate opens don't grow the stack; bottom-of-stack is a no-op).

## Concerns

- The "existing workspace state JSON" interpretation above is the one open semantics call; everything else follows the brief verbatim.
- "unresolved-path clicks are not recorded": implemented as — the click records nothing (it only opens the create form); the created note's landing IS a normal note view change so Back returns to the source note (skipping the source on Back felt wrong). The wiring test pins this exact contract.
- The 700px column only binds when the editor pane is wider than 700px (with the backlinks rail open at 1440px the pane is ~618px); verified via computed `max-width`, not a binding pixel measurement.

---

# Fix round 1 (review: SPEC fail, QUALITY fail — 4 Important + 1 token ruling)

**Status:** DONE
**Commits:** `e128d40` `fix(app): nav history safety, hairline contract, --on-accent token` + `b297730` `test(app): poll settled editor content after keyed note remount` (pushed to `origin/Notes`; base includes the interleaved T12 landing `2b61d82`, untouched)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48224665665 — **success** on `b297730` (npm ci / npm test / npm run build green). The prior SHA `e128d40`'s run (https://github.com/FTr3d/agent-os/actions/runs/48223043590) failed twice, DIFFERENTLY each attempt — see "CI observations".
**Tests:** 802/802 full suite green locally before the push (53 files); my three files 23/23, run 3× stable; `tsc --noEmit` clean; `npm run build` clean.

## Finding fixes

1. **Nav chords editing the focused note (navHistory.ts:96-103) — FIXED.** `installNoteNavKeys` now registers in the CAPTURE phase and `preventDefault()` + `stopPropagation()`s the owned chord before CodeMirror's default keymap (Mod-[ outdent / Mod-] indent at the target) can see it; the Notes gate is evaluated first, so unowned chords still fall through untouched. Regressions: unit test pins capture ownership (event dispatched from `document.body` reaches no target listener and is consumed); wiring test dispatches real key events FROM `.cm-content` — Ctrl+] at the stack top is consumed with zero document change, Ctrl+[ navigates without editing, and the round-trip back to the note shows byte-identical content.
2. **Failed history opens advancing the cursor (XWorkspace.tsx) — FIXED.** The cursor now commits ONLY at an accepted landing: `openPath` gained `onLanded`, and every note-view landing routes through `noteLanded(path, options)` — ordinary opens record a new entry, history moves run their `onLanded` (cursor commit) there and nowhere else. A failed read (deleted note), a selection-token invalidation, or a surface departure returns before any landing, so the stack stays exactly where it was. Regressions: failed read (Beta deleted between opens) → display stays on Gamma and the next Back targets Beta again (never skipping to Alpha); pending navigation invalidated by hiding the Notes surface mid-read → busy settles without landing and the next Back still targets the same note.
3. **Path-only history surviving workspace changes (XWorkspace.tsx) — FIXED** (reviewer's simplest option: reset). A `useEffect` on `workspaceId` resets the nav stack to empty on every workspace adoption/switch, so Back after adopting a foreign workspace does nothing and can never open an unrelated path from the previous workspace's tree. Regression: adopt `ws-2` after opening Alpha/Beta under `ws-1` → Back performs zero note reads and renders no previous-workspace heading. (Noted: entries remain plain paths within one workspace — safe now because every workspace transition clears the stack.)
4. **Hairline/radius contract — COMPLETED in the owning stylesheets.** `review.css`: `.review-surface` 12px→10px card radius and its panel drop shadow removed (hairline border only — non-modal panel); the compare-tab `box-shadow` removed (control). `x-workspace.css`: all six 4px control overrides → 6px. `ui/input.tsx`: `shadow-xs` removed. Disclosed same-class completion: `ui/textarea.tsx` and `ui/select.tsx` carried the identical `shadow-xs` on non-modal controls — removed too so the "shadows only on modals/menus" contract is not left half-enforced (these two files were not named in the fix list; flag if you want them reverted). Modals/menus untouched.
5. **Token ruling — DONE.** `--on-accent: #fff` added to `src/tokens.css` in BOTH themes (white in both; appearance preserved exactly — verified identical computed value), referenced from `styles.css` `.primary`, `task-workflows.css` checkbox glyph, and `shadcn-theme.css` `--color-primary-foreground`. Zero remaining `#fff` literals in `src/` outside the token definition itself.

## Regressions added (my three test files only)

- `tests/note-nav-history.test.ts`: +1 (capture-phase consumption — target listener never fires, event consumed).
- `tests/note-nav-history-wiring.test.tsx`: +4 (editor chords navigate without editing; failed read leaves the cursor; surface-exit invalidation leaves the cursor; workspace adoption starts a fresh history). Mock extended with a read gate, per-path read failures and Gamma.md.

## CI observations (honest record)

- `e128d40` attempt 1 failed `tests/app.test.tsx#220` (`findByRole` 1s timeout on the post-create heading "Notes/brief.md"; app fully rendered on the Notes surface). That test passed locally 3× (single-test and 43/43 whole-file) and in every prior run; the runner was concurrently executing `2b61d82`'s CI. Class: runner-load async-timing (the skill's documented "missing element under runner load" family). Not reproduced locally; not touched by my diff (my changes there are ref writes and a capture keydown guard).
- `e128d40` attempt 2 (rerun) failed `tests/note-nav-history-wiring.test.tsx#222` — a REAL race in my own new assertion: the keyed `NoteEditor` remount syncs `.cm-content` in an effect after the heading DOM lands, so asserting settled text immediately after `findByRole(heading)` is racy. Fixed in `b297730` by polling the settled text (`waitFor`); the guard still fails on any actual chord-induced edit. This was the only failure of attempt 2.
- `b297730`'s run is green end-to-end. Two same-SHA failures of `e128d40` with different causes establish nothing about intermittency of `app.test.tsx#220` specifically; if it recurs on a future SHA it should be ledgered as a runner-side flake candidate (`findByRole` timeout on the create→heading hop in `tests/app.test.tsx`, "projects workspace adds and advances tasks…" test) rather than rerolled blindly.

## Concerns (carried + round 1)

- Workspace state JSON interpretation (round-0 concern) is still the one open semantics call; unchanged this round.
- textarea/select `shadow-xs` removal is a disclosed scope extension of finding 4 (same defect class, two one-token edits).
- `app.test.tsx#220` runner-only timing observation above — no fix made (not my file, and the assertion already uses the async-tolerant query).
