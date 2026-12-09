### Task 8: Server backlink index + API

**Files:**
- Modify: `server/links.ts` (add index builder), `server/app.ts` (route), `shared/types.ts` (DTOs)
- Test: `tests/backlinks-api.test.ts`

**Interfaces:**
- Produces: `type BacklinkHit = { source: string; line: number; context: string }`; `type BacklinksResult = { linked: BacklinkHit[]; unlinked: BacklinkHit[] }` in `shared/types.ts`; `buildBacklinkIndex(files: { path: string; content: string }[], settings: WorkspaceLinkSettings): Map<string, BacklinksResult>` (pure; resolution identical to `resolveObsidianNotePath`, unlinked = plain-text occurrences of the target's basename outside code fences); route `GET /api/backlinks?path=<workspace-relative>`; index excludes the same trees as `server/workspace.ts:6-11`.

- [ ] **Step 1: Write the failing test** — temp vault fixture (three notes, one with an alias link, one with an unlinked mention, one in a nested dir with duplicate basename): assert `GET /api/backlinks?path=…` returns linked hits with 1-based `line` and a one-line `context`, the unlinked mention classified correctly, and an unknown path returns `{ linked: [], unlinked: [] }` (not 404).

- [ ] **Step 2: Run** `npx vitest run tests/backlinks-api.test.ts` — expect FAIL (no route).

- [ ] **Step 3: Implement** — index built on request from the file listing already used by the tree (vault sizes are small; no cache until proven slow); wire through the same auth/gate middleware as other read routes.

- [ ] **Step 4: Run** `npx vitest run tests/backlinks-api.test.ts` then full suite — expect PASS.

- [ ] **Step 5: Commit** `feat(server): backlink index and GET /api/backlinks`

