### Task 17: Demo-mode parity (schema v7)

**Files:**
- Modify: `src/demo.ts` (v6→v7 migration at the chained-migration site `~:912-980`; adapter), `shared/types.ts` if needed
- Test: `tests/demo-parity.test.tsx`

**Interfaces:**
- Consumes: `createDemoApi` (`src/demo.ts:41,70`) — same shapes as Tasks 8–13.
- Produces: v7 adds `backlinksIndex` as a derived view (computed on demand from demo notes, not stored — mirroring the server's on-request build); rename in demo rewrites links with the same `rewriteLinks` semantics (import the shared pure functions where they are client-safe).

- [ ] **Step 1: Write the failing test** — seed a v6 fixture (chained migrate v1→v6 from the existing fixtures); assert migration to v7 succeeds with no data change; demo `getBacklinks` returns the same result as the pure `buildBacklinkIndex` over the same notes; demo rename rewrites links and bumps revisions.

- [ ] **Step 2: Run** `npx vitest run tests/demo-parity.test.tsx` — expect FAIL.

- [ ] **Step 3: Implement** — v7 stub `{ version: 7 }` migration + adapter methods; if `rewriteLinks` imports server-only code, extract it to `shared/links.ts` (pure, no node imports) and re-export from `server/links.ts`.

- [ ] **Step 4: Run** full suite + `npm run build` — expect PASS; click through demo mode manually (editor, slash, gutter, backlinks, properties, embeds, tabs/split).

- [ ] **Step 5: Commit** `feat(demo): schema v7 and full notes parity`

## Execution notes

- Tasks 2, 3, 4, 5, 11, 12, 13 all touch the editor surface (`NoteEditor.tsx` / `NotePreview.tsx` / `decorations.ts`) — implement strictly in order within phases; hard interface dependencies: 8→9, 8→10, 12→13 (embeds reuse the hover/preview pipeline), 9→16 (backlinks rail binds to the focused pane).
- Worktree: create an isolated worktree for the `Notes` branch at execution time (superpowers:using-git-worktrees).
- The VPS connect session happens before the build starts, per the user's plan.
