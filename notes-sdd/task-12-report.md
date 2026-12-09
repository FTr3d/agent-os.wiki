# Task 12 report — hover preview popover on links

**Status:** DONE_WITH_CONCERNS
**Commit:** `81da1bb` `feat(notes): hover preview popover on links` (pushed to `origin/Notes`)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48194856382 — **success** (run for `81da1bb`, job `verify` green: `npm test` + `npm run build`; base was `876bea4` Task 5 gutter, itself green)
**Tests:** 10 new tests in `tests/note-hover-preview.test.tsx` all green (350ms timer granularity, leave/Esc dismissal, own-note rule, unresolved inertness, Open affordance, single shared card, viewport clamping, editor hover via decoration spans); `npx tsc --noEmit` clean; full suite green at the pushed tree (one ledgered `permissions-wiring` ENOTEMPTY flake on one run, green on rerun and on the runs before/after).
**Files:** `src/components/notes/HoverPreview.tsx` (new), `src/components/NotePreview.tsx` (hover hooks, scoped), `src/components/notes/decorations.ts` (CM hover hook, scoped), `tests/note-hover-preview.test.tsx` (new), `src/styles.css` (card styles, token vars)

## What shipped

- `src/components/notes/HoverPreview.tsx` (new):
  - `HoverPreview({ path, anchorRect, onOpen })` — one ≤420px card (`HOVER_PREVIEW_MAX_WIDTH`, enforced inline + in CSS) anchored below the hovered link and **clamped to the viewport** on both axes (flips above the link when below is taken). Renders the target note via the existing
    `NotePreview`; bytes come from the existing read API `api.note(path)` (same
    call the note page uses, so it works in the browser demo). "Open" calls
    `onOpen(path)` and dismisses. Mouse-leave on the card dismisses.
  - `showNoteHoverPreview` / `hideNoteHoverPreview` — the shared hover
    controller: one lazily-created React root in `document.body` (**single
    shared popover instance — a new hover replaces the card, never stacks**),
    a single 350ms timer (`HOVER_PREVIEW_DELAY_MS = 350`), document-level Esc
    dismissal, and the "never the link's own note" rule (request carries
    `currentPath`, enforced in the controller). The card also auto-dismisses
    when its anchor element detaches from the document (surface unmounted,
    note re-rendered, editor destroyed — a `MutationObserver` on `document.body`),
    so it can never outlive its link; paints are `flushSync`-synchronous with
    the hover/leave events.
- `src/components/NotePreview.tsx` (scoped): delegated `onMouseOver`/`onMouseOut`
  on the preview root — every element carrying `data-wikilink-path` (resolved
  wikilinks and `.md` note links) starts the shared hover timer for its target;
  unresolved links carry no path and stay inert; the previewed note never
  previews itself; leaving the link (pointer not entering the card) dismisses.
  No rendering/props changes.
- `src/components/notes/decorations.ts` (scoped): a `noteHoverPreview`
  `EditorView.domEventHandlers` hook that reads the **same `data-wikilink-path`
  decoration spans `buildDecorations` derives (the remark-exclusion span model)
  instead of re-scanning the document** — whatever the decorations resolved is
  exactly what hover previews. It rides inside the existing `noteDecorations`
  export (now `[noteDecorationsPlugin, noteHoverPreview]`, typed `Extension`),
  so `NoteEditor.tsx` mounts it unchanged — **no NoteEditor.tsx edit was made**
  (Task 5 owns that file). `NoteDecorationConfig` gained an optional
  `onOpenNote` for the card's Open affordance. Editor hover uses the view's
  `contentDOM` as the detach anchor (decoration rebuilds replace spans while typing).
- `src/styles.css`: `.hover-preview` card + header/body/open-button styles next
  to the slash-menu block, token vars only (`--raised`, `--border`, `--text`,
  `--muted`, `--accent-fill`, `--accent-strong`, `--red`) — no hard-coded colors.

## Concerns

1. **Pending wiring (blocked on Task 5's file):** the editor-side card's
   "Open" affordance is inert until `NoteEditor.tsx` passes `onOpenNote` into
   `noteDecorationContext.of({...})` (the facet field exists and is consumed;
   one line when Task 5's mount edits settle). The preview-side Open works
   fully via `NotePreview`'s existing `onOpenNote`.
2. **`src/api` must stay out of the static import graph of anything `src/demo.ts`
   pulls in.** `demo.ts` statically imports `NotePreview`, so an eager
   `import { api }` in `HoverPreview` evaluated `isDemo` before tests' env
   stubs (broke `demo-ui`). The fetch therefore lazy-imports `../../api` —
   kept as a documented invariant in the code; don't re-eager it.
3. The shared popover root persists for the page lifetime (by design, one
   instance); it is hidden whenever its anchor detaches or on Esc/leave, and
   `hideNoteHoverPreview()` is exported for teardown.

## TDD notes

Step 1 wrote `tests/note-hover-preview.test.tsx` first (fake timers:
`advanceTimersByTime(349)` renders nothing, `350` renders the card with the
mocked note's first lines; leave/Esc unmount; own-note hover renders nothing —
plus shared-instance, clamping and editor-span tests). Step 2 ran it red
(missing module). Step 3 implemented. Step 4 full suite green. Step 5 committed
only the five paths above (`git status` checked first; Task 5's `NoteEditor.tsx`/
`gutter.ts` were already landed on the base by then and were not touched).


---

# Round 1 fix report — review 4 Important + 1 Minor

**Status:** DONE
**Commit:** `8ccb0f9` `fix(notes): hover preview — viewport-sized card, contiguous hover region, editor hover invalidation` (pushed to `origin/Notes`, base `32d8700` T5-fix)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48198596839 — **success** (run for `8ccb0f9`, job `verify` green)
**Tests:** 22/22 in `tests/note-hover-preview.test.tsx` green (10 red-first for this round's regressions); cohabitant suites green (gutter/slash/wikilink/pane/decorations/editor/preview — 180 tests); full suite 735/735 green locally; `npx tsc --noEmit` clean.

## Fixes (all red-first)

1. **Viewport-limited card dimensions** (`HoverPreview.tsx` `placeCard`, `styles.css`): the card
   now gets viewport-limited inline `maxWidth` (= min(420, vw−16)) AND `maxHeight`
   (= min(320, vh−16)) — `width: max-content` can no longer exceed narrow viewports and the
   320px cap shrinks on short viewports. Placement clamps the worst-case box (a card filling
   both caps) inside the window on both axes; the measured card height (or the cap before
   first layout) drives the below/above flip. Tests assert the worst-case bounding box
   (region position + card caps) inside the window at 320×200 and 1024×768 — jsdom has no
   layout, so the box is asserted from the exact inline values that define it in a browser.
2. **Contiguous hover region** (`HoverPreview.tsx` region/card split, `styles.css`): the popover
   is now `.hover-preview` (hover region) wrapping `.hover-preview__card`; the region's bridge
   padding (`--below`/`--above`, 8px) sits exactly between link and card — region top equals
   the anchor's bottom edge (above-flip: region bottom equals the anchor's top edge) — so the
   pointer path to Open crosses hoverable surface, never a dead zone. The 350ms opening delay
   is unchanged. Regression tests: region contiguous with the anchor (below and above), pointer
   link→region keeps the card and Open stays clickable, card→link return keeps the card
   (region mouseleave keeps same-path links).
3. **Editor hover invalidation on target death** (`decorations.ts`): `NoteDecorationPlugin.update`
   now runs a check on `docChanged`/`contextChanged` only — if the rebuilt decoration set no
   longer marks the hovered `data-wikilink-path`, the card/pending hover for that view is
   dismissed via `hideNoteHoverPreviewFrom(view.contentDOM)` (other surfaces' hovers untouched).
   Harmless rebuilds (cursor moves, viewport changes) don't run the check, so span replacement
   keeps the card; edits that keep the link keep the card. Regression tests: link-less doc
   replacement dismisses the shown card AND cancels a pending hover; rebuild/edit tolerance
   covered.
4. **Editor Open never silently no-ops** (`HoverPreview.tsx`, `decorations.ts`): `onOpen` is now
   optional on the request/props; when absent (editor hover context without `onOpenNote`, or a
   preview without `onOpenNote`) the Open button renders **disabled with a tooltip**
   ("Opening notes from this surface is not wired yet") and the disabled styling
   (`hover-preview__open--disabled`). The decorations hook passes `config.onOpenNote` directly,
   so a wired context delivers to it (tested). **Pending wiring (deferred per controller
   ruling):** `NoteEditor.tsx` → `noteDecorationContext.of({ onOpenNote })` and
   `XWorkspace.tsx` → pass an open handler; scoped integration dispatch after T14 lands.
5. **Same-link motion never restarts the timer** (`NotePreview.tsx`, `decorations.ts`,
   `HoverPreview.tsx`): hover handlers ignore over-events whose `relatedTarget` is already
   inside the same link (formatted inner text, nested marks), and `showNoteHoverPreview` dedupes
   requests by (path, source) so an already-running/active hover for the same link is untouched.
   Regression: `[outer **inner**](A.md)` — pointer enters `<strong>` at 300ms, card appears at
   350ms total (tested).

## Staging

Hunk-selective staging done: `git diff --cached --stat` verified before commit — exactly the
five round files; `styles.css` staged hunks are hover-class-only (`.hover-preview--below/​--above/​__card/​__open--disabled`). No T14 XWorkspace hunks were present in the tree at commit
time (T5-fix's `32d8700` had already landed as base and was not touched).

## Concerns

- Finding 4's real fix (editor Open delivery) is intentionally still pending behind the
  deferred NoteEditor/XWorkspace wiring dispatch; the button is honest (disabled + tooltip)
  until then, per the controller ruling.
- The bounding-box tests derive the box from the component's inline caps/position because jsdom
  performs no layout; a real-browser smoke check of one flipped placement is worth doing when
  the app is next exercised manually.

---

# Round 2 fix report — finding 2 residual (horizontal bridge)

**Status:** DONE
**Commit:** `ef21632` `fix(notes): hover preview — horizontal bridge to the anchor and a cancellable leave grace` (pushed to `origin/Notes`, base `cfe5e20` T14 properties)
**CI:** https://github.com/FTr3d/agent-os/actions/runs/48201357732 — **success** (run for `ef21632`, job `verify` green)
**Tests:** 24/24 in `tests/note-hover-preview.test.tsx` green (3 red-first this round: horizontal-contact, gap-crossing grace, grace-timed leave); named gate `tests/note-hover-preview.test.tsx + tests/note-preview.test.tsx` green (58); cohabitant suites green (gutter/slash/wikilink/pane/decorations/editor/properties — 142); full suite 755/755 green locally; `npx tsc --noEmit` clean.

## Residual defect (confirmed before fixing)

Horizontal clamping uses the card's MAX width (420px) while the card renders
`width: max-content` — a short card near the right edge lands entirely left of
its anchor (reproduced with the placement math: 120px card at a link with
rect.left=880 → card [596, 716], anchor [880, 940] → a 164px dead zone; the
reviewer's ~256px case is the same shape with a shorter card). The bridge was
vertical-only, so crossing that gap hit the page and the leave handler
dismissed.

## Fixes (combined (a) + (b), red-first)

- **(a) Horizontal bridge across the real gap** (`HoverPreview.tsx` `placeCard`,
  region inline `paddingLeft`/`paddingRight`): the region box now spans
  horizontally from the card to the anchor — `spanLeft = min(anchor.left,
  cardLeft)`, `spanRight = max(anchor.right, cardLeft + MEASURED card width)` —
  the span's excess over the card becomes hoverable region padding (the card's
  `width: max-content` plus padding makes the region box exactly the span).
  The card's ACTUAL rendered size is measured with `getBoundingClientRect` in
  the existing layout effect (both width and height now), so the bridge covers
  the real gap; before first measurement the span still contains the anchor
  (padding absorbs the unknown width), so contact is guaranteed from the first
  paint. Vertical contact and all round-1 placement behavior are unchanged
  (`region.top === anchor.bottom` below / region bottom at `anchor.top` above;
  the card's viewport-limited `maxWidth`/`maxHeight` caps untouched).
- **(b) Cancellable leave grace** (`HOVER_LEAVE_GRACE_MS = 120`,
  `scheduleHideNoteHoverPreview` / `cancelScheduledHideNoteHoverPreview`):
  every leave path (link mouseout, region mouseleave) now dismisses through a
  120ms grace; entering the region, the same link again (show()), or any
  explicit hide (Esc, Open, source detach, editor invalidation — all still
  immediate) cancels it. A pointer crossing any residual gap has the window to
  reach the card; Open stays clickable.

## Tests (red-first)

- `right-edge placement: the region bridges the real horizontal gap to the anchor` —
  jsdom cannot measure width, so `getBoundingClientRect` is stubbed to a realistic
  short card (120×40) and the rest is derived from the placement's computed
  values, covering the HORIZONTAL axis: the test first proves the defect
  geometry (card right edge < anchor left), then asserts the region box spans
  from the card to `anchor.right` (contact at every downward crossing point) and
  still touches `anchor.bottom` vertically.
- `a gap crossing survives the leave grace when the pointer reaches the region` —
  leave to the page, re-enter the region within the grace, advance past it: the
  card stays and Open delivers `onOpen`.
- The round-1 leave test is now `mouse-leave unmounts the card after the
  cancellable leave grace` (present at grace−1, gone at grace): the one prior
  test whose timing necessarily changed with the reviewer's sanctioned option
  (b) semantics — the dismissal behavior itself is preserved.

## Constraints

Only the four needed files changed (`HoverPreview.tsx`, `NotePreview.tsx`,
`decorations.ts`, `tests/note-hover-preview.test.tsx`); `src/styles.css`
needed no edits this round (inline paddings ride on the existing hover
classes), so there were no styles.css hunks to stage or guard. Staged diff
verified before commit (`git diff --cached --stat`) — exactly those four
files, no cohabitant hunks (T5-fix `32d8700` / T14 `cfe5e20` already landed
as base and were untouched).

## Concerns

- Finding 4's real fix (editor Open delivery) remains deferred behind the
  NoteEditor/XWorkspace wiring dispatch per the controller ruling; the button
  stays disabled-with-tooltip there.
- The horizontal-bridge geometry is asserted from derived values + stubbed
  measurement (jsdom has no layout); one real-browser pass at a right-edge
  link is still worth doing when the app is next exercised manually.