# Task 1 report — Two-accent token system

**Status:** DONE_WITH_CONCERNS
**Commit:** `efdcad2` — `feat(tokens): two-accent system — violet connection, blue action`
**Branch:** `Notes` (pushed `4bc7a29..efdcad2` to origin)

## What changed

- `src/tokens.css`
  - Added `--link: #8B6CFF` (violet, connection) and `--link-soft: #26203B` to `:root`.
  - Added light-theme counterparts `--link: #6046D9`, `--link-soft: #ECE7FF`.
  - Retuned dark surfaces verbatim per brief: `--bg:#0E1015`, `--sidebar:#151821`,
    `--surface:#151821`, `--raised:#1B1F2A`, `--hover:#1B1F2A`, `--selected:#232837`,
    `--border:#2A2F3D`, `--text:#E7E9F0`, `--muted:#9AA1B2`, `--accent:#5B8CFF`.
  - Blue action family kept on the action hue: `--accent-fill:#3F6FE8`
    (brief value), `--accent-strong:#3563D6` (hover on `.primary`; white-text
    contrast 5.1:1), `--accent-soft:#1A2340`.
  - Violet family: `--purple:#B5A0FF`, `--purple-soft:#26203B`.
  - Light theme remapped analogously with no renames: `--bg:#f7f8fb`,
    `--sidebar:#eff1f7`, `--surface:#fff`, `--raised:#f3f4f9`, `--hover:#eaedf5`,
    `--selected:#e3e9f9`, `--border:#d9dee9`, `--text:#1b2030`, `--muted:#5c6476`,
    `--accent:#2F5FD0`, `--accent-fill:#3B63D9`, `--accent-strong:#2F55C4`,
    `--accent-soft:#E7EEFF`, `--purple:#5F44C8`, `--purple-soft:#EEE9FF`.
  - `--green*`, `--amber*`, `--red*` untouched.
- `tests/tokens.test.ts` (new) — reads `src/tokens.css` as text and asserts:
  dark `--link: #8b6cff` (case-insensitive), `--link-soft` present, `--link` ≠
  `--accent` in both themes, exact dark canvas values from the brief, every
  semantic role present in both `:root` and `:root[data-theme="light"]`, and no
  `#99b7ff` anywhere.

## TDD evidence

1. Wrote `tests/tokens.test.ts` first. Ran `npx vitest run tests/tokens.test.ts`
   before touching CSS → FAIL (4 failed / 1 passed; missing `--link`, old
   `#99b7ff` still present).
2. Retuned `src/tokens.css` → same command → PASS (5/5).
3. Full suite `npx vitest run` → **37 files / 524 tests passed** (~113 s).
4. `npx tsc --noEmit` → exit 0.

## Concerns

- The brief specifies dark values and `#3F6FE8` for `--accent-fill` but only says
  "analogous remap" for light; the light hexes above were chosen for contrast
  (`--link` 5.9:1, `--accent` 5.7:1 on `--bg`; white on `--accent-fill` 5.3:1).
  They are not pinned from a source spec — the referenced
  `research/02-notion-obsidian-analysis.md` §6 is not present in this worktree or
  the repo checkout.
- `--link` / `--link-soft` are produced but not yet consumed; wiring links,
  backlinks and the active node to `--link` belongs to later tasks. Consumers
  still use `--accent` for link-ish UI (e.g. `note-preview.css` link styles),
  which is out of this task's file scope.
- `--purple`/`--purple-soft` kept as the legacy violet role and aliased to the
  same hue family as `--link`; no rename made.
- Push included the previously unpushed local docs commit `e80d1ab`
  ("chore: ignore local worktrees dir") that sat on `Notes` ahead of origin.
- `.primary` in `src/styles.css` still hard-codes `color: #fff`; pre-existing,
  not introduced or touched here.
