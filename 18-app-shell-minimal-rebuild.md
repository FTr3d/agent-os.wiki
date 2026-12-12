# Minimal shell rebuild — branch `app-shell`, PR #5 (2026-12-10)

Status: implemented, merged with `main`, CI-green on `14e0992`; PR #5 open and `MERGEABLE` (`CLEAN`). 49 commits, 56 files, +6,178/−4,803. Verification is GitHub Actions only (`npm test` + `npm run build`), per the user's instruction that CI-verifiable work is verified on GitHub, not locally.

Spec `starter/docs/superpowers/specs/2026-12-09-minimal-shell-design.md`, plan `docs/superpowers/plans/2026-12-09-minimal-shell.md` (17 tasks), design `DESIGN.md`, live status `docs/status.md`. Task-level briefs, reports and review packages are in `.superpowers/sdd/2026-12-09-minimal-shell/`.

## User requirement

Verbatim, first round: "i want a minimalism approach to everything thats on display whilst still having great ux to navigate in and around the entire app". Answered as: a 58px icon strip plus a collapsible Files/Sessions panel, no top bar, no cards, no decorative chrome. Later rounds set: delete everything demo-related; sessions view ships with an honest empty state (wiring later); palette destructive commands call the same handlers as the surfaces; `g 1–6` chords instead of `⌘1–6` (browser-owned); on phone "it will all be at bottom border as icons and be scrollable"; "remove the save everywhere either way" — autosave is the `notes` branch's job, this branch is "a pure ui/ux session".

## What ships

- **Shell**: 58px icon strip (eight destinations after the merge: Today, Notes, Review, Projects, Kanban, Work, Chat, Agents), 260px panel with a `Files | Sessions` switch, per-surface collapse persistence, hover peek below 1100px, `⌘B`, collapsed expand control. Utilities live behind one strip icon in `WorkspaceMenu` — a 260px compact menu with flat 32px rows, no per-row borders, hairline section rules; Radix owns focus, Escape and scroll lock.
- **Phone (≤760px)**: the strip is a fixed bottom bar with a safe-area inset; the panel is a bottom sheet above it. Measured at 390px: strip 787–844px, `scrollWidth === innerWidth === 390` — no horizontal scroll.
- **Tokens**: ink surfaces (`#08090d` / `#0e1017` / `#151822`), one violet→blue accent (`#a79bff` / `#6c5ce7`), semantic hues only for status (amber / purple / green), 11px label and 12px body floors, 6px status dots always paired with a word. Adds `--link` / `--link-soft`, which main's note components referenced but this branch never defined (14 silent fallbacks). `tests/tokens.test.ts` pins the palette while keeping its real assertions.
- **Surfaces**: Kanban hairline columns with row tasks and one-line briefs; Projects with creation-time status plus a dot-and-word status menu (R13 restored post-creation changes and the outcome gate); Review with one pending count and a single pane edge; Work with one simulation statement and one phone border. Today follows main's layout after the merge.
- **Keyboard**: `⌘K` palette (main's mode-aware component) with any-modal suppression and auth-loss teardown pinned in `tests/command-palette.test.tsx`; `g`-`1..6` chords, `j/k`, `?` sheet.

## Merge with `main` (2026-12-09)

`main` carried ~100 commits (Notes #3, Agents/Chat #2). Merge `83cf8f6` plus reconciliation `14cac68`.

- **This branch keeps**: the shell (strip + panel replace main's `Sidebar`/`Explorer`), the tokens, the palette's safety behaviours, the minimal Kanban/Projects/Review/Work.
- **`main` supplies**: the notes engine (CodeMirror live preview, backlink index, embeds, properties inspector), Chat and Agents, the mode-aware palette, `SURFACES` at eight entries.
- **Panel Files body is `registerNotesRailHost`** — the Notes surface portals its own tree in. No second file tree exists, so the parked "panel file tree" task (Task 2) is superseded rather than pending.
- **`Sidebar`/`Explorer` deleted** — no renderer remained; only a `Surface` type import kept the file alive.
- Cause of the post-merge red CI, both fixed: a stale `--raised` expectation in the tokens test, and Vitest's 5s default expiring server-booting suites on cold runners (now 20s budgets in `vitest.config.ts`).

## Rulings

- **R14 — `DraftStore` stays.** It backs TaskBoard, Work and Projects form drafts; only the notes-content usage goes.
- **R15 — notes cannot be saved on this branch** (`edcae6b`, marked `BREAKING (temporary)`). The Save button, save indicator, dirty plumbing, leave/sign-out confirms and `beforeunload` guard are removed; revision-conflict handling and the API layer are untouched. Autosave arrives with the `notes` branch.
- **R18 — palette**: main's mode-aware `CommandPalette` wins; this branch's `tests/palette.test.tsx` retired in favour of `tests/command-palette.test.tsx` carrying the two safety behaviours.
- **R19 — the wikilink test failure was a product bug, not a flaky test**: `NotePreview` rebuilt its markdown `components` map every render, so React remounted every anchor and a click could land on a detached node (jsdom has no hit testing) — reproduced 1-in-8, then green 20× after the fix. `components` is now module-level behind a `PreviewRuntimeContext`; `PageIdentity`/`PropertiesInspector` keys no longer collide.
- **R20 — demo's public path retired.** `isDemo` is constant `false`; no build reads `VITE_DATA_MODE`; `vercel.json` builds without it; the strip badge is gone. `src/demo.ts` (3,614 lines) survives only as the in-memory API double the tests import directly. Deleting that module and its ~99 test references is the multi-day refactor that was deliberately not taken.

## Known deviations from the spec

- `isDemo` survives as dead branches in 13 files (R20): a shipped build can no longer select sample data, but the branches were not swept.
- `DraftStore` remains (R14).
- Task 14 is partial and Task 2 superseded; every other plan item is done.
- Two design-hook findings are suppressed with reasons in `.impeccable/config.json`: the note-embed quote bar and the dense Review selected-row cursor are upstream conventions, not side-tab decoration.

## Verification

GitHub Actions `verify` green on `14e0992` (68 test files, production build); Vercel preview status green. One `review-ui` flake needed a single rerun of the same SHA, no repeat failure. Local runs were used only for focused probes (single files, screenshot measurement), never as the acceptance gate.

Next: merge PR #5, then take the `isDemo` sweep and the notes autosave on their own branches.

## Notes on phone (2026-12-10)

Spec `docs/superpowers/specs/2026-12-10-notes-mobile-design.md`, plan
`docs/superpowers/plans/2026-12-10-notes-mobile.md`. Eight decisions were taken
against a rendered six-frame mock (A–C list styles, D–F note screens) plus four
prose questions; the user chose Obsidian rows and a full-screen note with one
floating pill, then extended the tab set.

- **Rail tabs**: `Files | Archive (n) | Sessions`; Sessions moved out of the
  panel header into `SessionsList` (mount is the switch: one request, empty
  state, error + Retry), so the panel is only a host and a collapse control.
- **Full-screen note (≤760px)**: strip hidden via `:has` on the pane state; a
  dock carries back, search, quick new note, live word count and the panel
  toggle. Typography 28px title / 16px body at 1.7. The six-tool grid became a
  bottom sheet behind `⋯`.
- **Archive** is the removed-notes bucket renamed, with `Delete permanently`
  inside it; `Move to trash` remains the destructive verb.
- **Today is deleted** (BREAKING): surface, page, stylesheet, palette entry and
  tests are gone; the default surface is Notes and `g 1..7` renumber by
  construction. `loadDaily()` and `Daily/YYYY-MM-DD.md` stay as the building
  block, reachable as `Today's note` in Notes.
- **Owed**: a per-row `⋯` action — rows are `<button>`s today, so it needs a row
  restructure before a nested control is valid.

## Universal tab bar (2026-12-12)

Spec `docs/superpowers/specs/2026-12-11-tab-navigation-design.md`, plan
`docs/superpowers/plans/2026-12-11-tab-navigation.md`. Decisions taken with the user
across a grilling round; no mock was needed because each answer was a rule, not a look.

- **A tab is a page** — `PageRef` = `note` | `surface` | `session`. One strip per
  surface, always present; the rail's lists (`Notes · Archive · Sessions`) only
  change what the panel shows.
- **Open-or-focus**: a page already open is focused, never duplicated; strip icons
  launch a surface's default page; the URL follows the active tab, so deep links,
  reload and Back/Forward all land on the same page.
- **Pure model** in `src/components/tabs/tabState.ts` (`openOrFocus`, `closeTab`,
  `activate`, `reorder`, `retitle`, `dropUnresolvable`, `followRename`) with unit
  tests; `PageTabs` renders it; the per-pane `TabBar` is deleted.
- **Empty state** is a chooser — `New page`, `Open page`, `Terminal` (disabled with
  a reason, deferred).
- **Persistence** per workspace: `agent-os-tabs:v1:<workspaceId>`,
  `{version, tabs, activeId}`, `activeId` a page key because tab ids are regenerated
  each boot. Unreadable payload → boot empty; a missing note is retried once, then
  dropped with a warning.
- **Split panes deferred again**: `paneState.ts` keeps its reducer and tests, nothing
  renders the split tree.
- **Notes chrome, fixed with the same pass**: folder `+` inside its 40px row (22×22,
  centre delta 0.0), `⋯` pinned to the heading's right edge on the title baseline,
  tabs as text with an accent underline, `Add icon`/`Add cover` revealed only while
  the pointer is in the identity row. Verified by measurement at 1440 and 390, not by
  eye.
- **Known, left standing**: the phone sticky heading loses to a more specific
  `.note-chrome > .editor-heading` rule, and the title takes a focus ring on deep-link
  load because it is focused programmatically. Both predate this pass.
