# Task 7 report — Command palette + quick switcher

**Status:** DONE
**Commit:** `d5f1d62` `feat(app): command palette and note quick switcher` (pushed to `Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48159076232 — conclusion **success**
  (run watched to completion for the exact SHA `d5f1d62`, `npm test` + `npm run build`
  green on the first run — no ledgered flakes triggered)
**Files (exactly the five from the brief):**
- created `src/lib/fuzzy.ts`, `src/components/CommandPalette.tsx`, `tests/command-palette.test.tsx`
- modified `src/App.tsx` (mount + keybindings + command registration), `src/navigation.ts`
  (additive command slot — required by the brief's "commands registered by callers")

> `src/components/notes/**`, `src/styles.css`, `server/**`, `shared/types.ts`,
> `package.json`, `src/demo.ts` untouched. This report is left uncommitted per
> "commit ONLY your paths".

## What shipped

- **`src/lib/fuzzy.ts`**: `fuzzyScore(query, text): number | null` — pure,
  case-insensitive subsequence match; `null` when the query is not a subsequence.
  Higher scores for contiguous runs (+8/pair), word-boundary hits (+12), early
  matches (capped lead penalty), plus a small shorter-text preference. Empty query
  scores 0 (matches everything equally, caller keeps its own order).
  Brief pin: `fuzzyScore("scf", "Save current file")` = 35.83 (word-aligned
  s·c·f), `fuzzyScore("scf", "Scale")` = `null` (no subsequence) — the former beats
  the latter.
- **`src/navigation.ts`**: additive `ShellCommand` slot mirroring the existing
  utility slot exactly — `registerShellCommand`, `resetShellCommands`,
  `useShellCommands` (Map + `useSyncExternalStore` snapshot). Any surface can
  register palette commands without editing the palette or the shell.
- **`src/components/CommandPalette.tsx`**: one overlay, two modes.
  - Props exactly per the brief: `CommandPalette({ open, mode: "commands" | "notes",
    onClose, onPick })`; `onPick` receives a discriminated hit —
    `{ kind: "note", path } | { kind: "command", command }`.
  - **notes mode** (quick switcher): lists the canonical workspace's Markdown notes
    from the existing `src/api.ts` workspace file listing (`api.workspace()` →
    `api.files(id): WorkspaceFile[]`; only `kind: "text"` Markdown rows — the listing
    also contains source files and binaries). Sorted by `fuzzyScore` descending,
    ties by recents then path.
  - **commands mode**: lists registered `ShellCommand`s, same ranking.
  - **`>` prefix** switches the input to the actions list (the registered commands)
    in either mode — VS Code quick-open semantics. See "Ambiguity note" below.
  - **Recents first**: session module state (10 picks, never persisted) — an empty
    query lists most-recently-picked notes/commands first; `resetPaletteSession()`
    exported for tests.
  - Keyboard: `Esc` closes (`onClose`), `↑`/`↓` move the active option (wrapping,
    `aria-selected` + `aria-activedescendant`), `Enter` picks the active hit — the
    top hit when no arrow was used. Options are also clickable.
  - Loading/error/empty (`"Loading notes…"`, `"No matches"`) via `role="status"`.
  - Styling uses token vars (`--raised`, `--border`, `--text`, `--muted`,
    `--selected`) via inline styles — no `styles.css` edit, no hard-coded hex.
  - Also exports `installPaletteShortcuts(open)` (the keybinding installer App
    mounts; unit-tested directly).
- **`src/App.tsx`** (scoped additive edits):
  - App-wide mount of `CommandPalette` next to `UtilityDialog`, `open` only when
    `canMount` (never over the login gate).
  - Keybindings: `Ctrl/Cmd+K` → commands, `Ctrl/Cmd+O` → notes; `preventDefault`
    (kills the browser's Ctrl+O dialog), ignored while the auth gate is up.
  - Registers the three Notes commands through the new slot:
    - **Open daily note** — `api.daily()` then `openNote(note.path)`.
    - **New note** — `api.create("Untitled.md" / "Untitled-2.md" …)` (create refuses
      to overwrite; only 409 name conflicts retry) then `openNote(path)`.
    - **Toggle preview** — see concern below.
  - Every note pick goes through the existing `openNote` → request-state →
    `XWorkspace requestedPath` flow (the same deep-link path Today/Projects use),
    so the unsaved-draft guards behave exactly as for link navigation. Command
    failures surface in the existing `shellError` alert.

## Tests (TDD — failing test first, then implement)

- Step 2 baseline: `tests/command-palette.test.tsx` failed (modules missing) as required.
- Scoped: `npx vitest run tests/command-palette.test.tsx` — **10/10 pass**:
  the three brief-pinned assertions (`fuzzyScore("scf", …)` beats `Scale`; notes
  render in score order from the workspace file listing; Enter calls `onPick` with
  the top hit) plus contiguous-beats-gapped, null-on-no-subsequence, case
  insensitivity, Esc/arrows, commands mode + pick, `>` → actions, recents-first
  session behavior, and the Ctrl/Cmd+K / Ctrl/Cmd+O installer.
- Full suite: `npx vitest run` — **643/643 pass (46 files)**.
- `npx tsc --noEmit` — clean.

## Ambiguity note (brief Step 3 wording)

"`>` prefix in the commands mode switches to actions-from-notes" admits two
readings (VS Code quick-open: `>` switches to commands; or Notion: `>` narrows to
actions). Implemented the union that satisfies both: a leading `>` in **either**
mode switches the listing to the actions (registered commands), and in commands
mode the `>` form is the explicit actions marker. In notes mode the sentence reads
literally: `>` switches to actions from the notes listing.

## Concerns / seams

1. **Toggle preview seam.** The preview state lives inside `XWorkspace.tsx`, which
   was outside this task's file set (and parallel work owns the Notes surface). The
   command is functional today by activating the Notes toolbar's Edit/Preview
   segmented control through its accessible-name contract (`role="group"
   aria-label="Note mode"` — the same contract `tests/app.test.tsx` drives), and is
   a no-op when no note is open. When a Notes-surface task owns `XWorkspace.tsx`, it
   can re-register `notes.toggle-preview` with a direct state toggle via
   `registerShellCommand` — the slot is ready.
2. **Recents scope.** Recents record palette picks only; notes opened via links
   don't enter the quick-switcher recents. `remember()` can be exported later if the
   nav-history work (plan Task 15) wants a shared open-history.
3. **Listing bound.** Notes mode ranks the full `api.files()` listing (bounded by
   the existing server route) but renders at most 50 rows; paging via `filesPage`
   can be added if vaults outgrow it.

---

# Fix round 1 — review findings (SPEC/QUALITY)

**Status:** DONE
**Commit:** `3a99b2d` `fix(app): palette focus gate, containment, and fresh results`
  (pushed to `Notes` on top of `fbe9af9`; only `src/App.tsx`,
  `src/components/CommandPalette.tsx`, `tests/command-palette.test.tsx` touched)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48166772497 — conclusion
  **success** (first run failed on the ledgered `permissions-wiring` ENOTEMPTY
  teardown flake alone — `rmdir '/tmp/agent-os-permissions-wiring-…'` — reran
  once per the flake rule; same run URL and SHA `3a99b2d`)
**Tests:** scoped `npx vitest run tests/command-palette.test.tsx
  tests/navigation.test.tsx` — 40/40 (17 palette + 23 navigation);
  `npx vitest run` — 665/665 (47 files); `tsc --noEmit` clean.

## Findings addressed

1. **Hard-coded colors (CommandPalette:250,264) — FIXED.** The palette now hosts
   itself in the existing `src/components/ui/dialog.tsx` radix primitive, the same
   overlay every modal uses — backdrop (`bg-black/50`) and elevation (`shadow-lg`)
   are the primitive's established classes, not palette-local values. Every
   palette surface uses the shadcn semantic utilities that
   `src/shadcn-theme.css` maps onto `tokens.css` (`text-foreground`,
   `bg-transparent`, `border-border`, `text-muted-foreground`, …) plus one
   `var(--selected)` reference for the active row. **Zero rgba/hex literals in any
   of my files** (grep-verified), so no new token was needed and `tokens.css` /
   `styles.css` stay untouched. If a later token task wants dedicated
   `--palette-*` names, the values are already indirect.
2. **Shortcuts swallowing browser keys behind the login gate — FIXED.**
   `installPaletteShortcuts(open, isEnabled)` now consults `isEnabled()` BEFORE
   `preventDefault()`; App passes `() => canMountRef.current`. Regressions:
   `a closed gate swallows nothing: no preventDefault and no open` (installer
   level, asserts `event.defaultPrevented === false`) and `gate-closed + Cmd+O is
   not swallowed and no palette opens` (App level, real login gate — asserts the
   event survives and neither dialog exists).
3. **Modal focus containment + restore — FIXED.** The overlay is the shared radix
   `Dialog` (aria-modal semantics now backed by real focus trapping and
   background inerting), input focus via `onOpenAutoFocus`, and focus return uses
   the house `ConfirmDialog` pattern (capture the invoking element at open,
   restore on a settled tick after close). Regression: `contains focus while open
   and restores it to the opener on close` — Tab stays inside the dialog while
   open, and after Esc focus is back on the opener. Key handling stays alive on
   the dialog content for Esc/↑↓/Enter while open.
4. **Stale notes selectable after failed refresh — FIXED.** Opening the palette
   synchronously drops the previous listing before paint (render-phase reset on
   the open transition) and re-fetch sets an explicit `notesStatus`
   (`loading|ready|error`); `pick()` refuses note rows until the current request
   succeeded (`notesStatus !== "ready"` → Enter/click emit nothing). Regression:
   `failed reopen clears stale options and Enter emits nothing` — a persistent
   palette instance is closed, reopened onto a rejected listing (error shown,
   zero options, Enter silent), then reopened onto a still-pending listing
   (loading shown, zero options, Enter silent).
5. **Minor: arrow navigation never scrolled — FIXED.** Active-option changes call
   `scrollIntoView({ block: "nearest" })`; regression `arrow navigation scrolls
   the active option into view` asserts the call and that it targeted the
   `role="option"` row.

## Toggle preview — decision (reviewer's adjudication)

The reviewer prefers Notes-owned registration of `notes.toggle-preview` through
the `registerShellCommand` slot. `XWorkspace.tsx` (which owns the preview state)
is **not** in Task 7's file set — T11 owns `src/components/notes/**` +
`XWorkspace` + `NotePreview` — so this round ships the documented fallback:
the command keeps activating the Notes toolbar's Edit/Preview segmented control
through its stable accessible-name contract (`role="group" aria-label="Note
mode"`), and the follow-up is recorded: when T11 (or any Notes-surface task)
touches `XWorkspace.tsx`, it should `registerShellCommand({ id:
"notes.toggle-preview", run: () => setPreview(...) })` on mount and App should
drop its fallback registration (one-line change, slot already proven). **App-level
regression tests for what ships today:** `registers the Notes commands and Toggle
preview runs through the palette` (mounts the real `<App/>`, opens the palette
with Ctrl+K, asserts all three commands are registered, picks "Toggle preview"
and asserts the note-mode control flipped) and `toggleNotesPreview flips the
note-mode control both ways` (both directions + safe no-op without a toolbar).

## Note on the pre-restart full-suite failure

The orphaned run's full-suite showed one non-reproducing failure; the post-fix
full suite is 665/665 locally and the only CI failure across both rounds is the
ledgered `permissions-wiring` ENOTEMPTY teardown flake (green on its single
allowed rerun).
