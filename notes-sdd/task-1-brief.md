### Task 1: Two-accent token system

**Files:**
- Modify: `src/tokens.css`
- Test: `tests/tokens.test.ts`

**Interfaces:**
- Produces: CSS vars `--link` (violet, connection: links/backlinks/active-node), `--link-soft`; retuned `--bg/--surface/--raised/--hover/--selected/--border/--text/--muted/--accent` in both themes per spec §"Token system" (dark canvas `#0E1015` family, violet `#8B6CFF` / `--link`, blue `#5B8CFF` / `--accent`). Existing var names must not be renamed.

- [ ] **Step 1: Write the failing test** — read `src/tokens.css` as text; assert `:root` defines `--link: #8b6cff` (case-insensitive) and both `:root` and `:root[data-theme="light"]` define `--link`, `--accent`, `--bg`, `--text`; assert no old accent hex `#99b7ff` remains anywhere.

- [ ] **Step 2: Run** `npx vitest run tests/tokens.test.ts` — expect FAIL (no `--link` yet).

- [ ] **Step 3: Retune `src/tokens.css`** — dark: `--bg:#0E1015; --sidebar:#151821; --surface:#151821; --raised:#1B1F2A; --hover:#1B1F2A; --selected:#232837; --border:#2A2F3D; --text:#E7E9F0; --muted:#9AA1B2; --link:#8B6CFF; --accent:#5B8CFF;` keep `--accent-fill/--accent-strong/--accent-soft/--purple*` mapped from these two hues (blue fill `#3F6FE8`); light theme: analogous remap of the same roles, no rename.

- [ ] **Step 4: Run** full `npx vitest run` — expect PASS (no consumer hard-codes removed hexes; fix any that surface by pointing them at the vars).

- [ ] **Step 5: Commit** `feat(tokens): two-accent system — violet connection, blue action`

