# Notes: Notion feel on an Obsidian-compatible substrate (2026-12-09)

Status: implemented, task-reviewed, fix-waved, re-reviewed clean. Branch `Notes` (56 commits, `5a1073d..b483164`), PR #3, 874/874 tests across 56 files, both `tsc` configs clean, build clean. **Merged to `main` on 2026-12-09** and consumed by the minimal-shell branch, which replaced its sidebar with a strip + panel ([18](18-app-shell-minimal-rebuild.md)).

## What was built

Spec `starter/docs/superpowers/specs/2026-12-08-notes-notion-ux-design.md` + plan `2026-12-08-notes-notion-ux.md`. Governing ruling: "the visualisation should be more like Notion, however the underlying way they work should be compatible with Obsidian — frontmatter gets formatted the way properties would show and interact in Notion, but underneath it's just the frontmatter text being edited." Markdown files remain the only store; raw bytes (BOM/CRLF) round-trip; unresolved links render inert; `.obsidian/app.json` link-format settings are honored.

- **Editor**: CodeMirror 6 live-preview replaces the textarea (T2); live decorations — resolved/inert wikilinks, frontmatter, code fences, remark-derived link-exclusion spans (T3).
- **Editing affordances**: slash menu with explicit completion-key ownership (T4); gutter handles with insert-below and byte-exact line moves — CRLF separators travel whole, BOM pinned at byte 0 (T5 + final-review repair).
- **Page identity**: frontmatter-driven icon/cover (T6).
- **Navigation**: command palette + quick switcher (T7); app-wide two-accent token restyle with capture-phase chords, workspace-scoped history (T1/T15).
- **Links**: server backlink index + API (T8), backlinks rail (T9), rename/move rewriting with byte-exact surroundings, first-definition precedence, producer round-trip validation (ambiguous spellings get explicit root-qualified targets), and moved-note outgoing-relative rewrite (T10 + repairs); `[[` autocomplete + create-on-link (T11); hover previews with editor Open delivery (T12); embeds `![[...]]` with cycle/self/depth protection, decoded-for-checks/raw-for-display separation (T13).
- **Properties**: inspector rendering frontmatter as Notion-style properties, edited underneath as text (T14).
- **Panes**: tabs + split panes backed by a pure reducer with internal tree metadata (public pane-list interface retained); per-pane persistent Markdown editors (undo survives focus moves); workspace-scoped pane reads that fail closed; rename reconciles every pane showing the note, carrying the server's authoritative rewritten bytes while preserving newer drafts (T16 + repairs).
- **Demo parity**: schema v7 migration (chained v1→v7, no data change), `shared/links.ts` as the single verbatim source for index/rewrite/resolution (server re-exports it; demo consumes it; the committed parity guard passes unchanged) (T17).

## Review history

- 17 task-scoped reviews (implementer → reviewer → fix loop; every task needed at least one fix round; all re-reviewed clean). Task 16 took 3 fix rounds (workspace-isolation bypass → undo across empty-pane focus → duplicate general-file editor).
- Final whole-branch review: READY AFTER FIXES — no Criticals, 8 ordered repairs, 11 ledgered deferrals triaged (6 acceptable, 5 folded into repairs).
- Repair wave (3 disjoint tracks) + one interaction residual fixed (`b483164`), re-reviewed clean: "the branch meets the merge bar — references stay valid in Obsidian, raw formatting survives editing — pending browser acceptance."
- Browser acceptance (controller-executed, real browser against dev servers): recovery-gate policy review, note create/edit/save with revision churn, frontmatter→Properties, hover preview → Open navigation, split right → rename → sibling reconciliation (no "Note not found"), gutter insert, backlinks mention, demo-mode edit→save→reload persistence (v7 in storage). Tool limits documented: CDP native pointer events time out, so gutter drag, right-edge hover traversal and native pane-focus change were verified via DOM/synthetic equivalents only.

## Rulings (decisions taken on the human's behalf — cost if wrong noted)

1. CodeMirror 6 live-preview over a block editor (Notion's model): markdown source stays the document, avoiding round-trip mangling. Cost: no true block model.
2. Parallel-2 execution (user directive) with disjoint file sets, local-commit/no-push for the second implementer, CI as the integration proof. Cost: several provenance caveats, all resolved by exact-SHA/clean-export verification.
3. T3 approach change (round 3): link-exclusion spans derived from the unified/remark stack the preview uses, not a hand-rolled scanner. Cost: transitive parser imports — later promoted to direct dependencies.
4. Split-source contract: `splitPane` copies the context-menu target's path, not the active path; documented and pinned.
5. Editor-persistence invariant is Markdown-scoped: general-file textareas remount on focus round trips (content preserved via the workspace-scoped draft key). Cost: native undo lost for general files across focus changes.
6. Demo adapter got full parity (schema v7 + shared links), not a reduced twin. Cost: one-time migration code in demo.

## Residual parks (ledgered, non-blocking)

- CI flakes: `permissions-wiring` ENOTEMPTY teardown (suggested fix staged in the final review), `review-ui` stale-copy family.
- `BacklinksPane` `<style>` block (organization only); ≤760px hides the backlinks pane with no disclosure; stale parity-guard header comment.
- Rename resets undo history in reconciled panes (instance + bytes survive; rename-aware editor identity is the follow-up).
- `RenameResult` top-level field mirror cleanup; decode-once quirk for `%`-containing note names.
- Real-browser gutter drag / right-edge hover traversal / native pane-focus change (tool limitation, see acceptance notes).

## Non-goals honored

Canvas, database views, raw-HTML rendering — deferred in `starter/docs/notes-deferred-features.md` with revisit points. Graph view was never in scope for this pass.

## Evidence

- Per-task briefs/reports, the full ledger and all 37 review diffs: recovered into this wiki at [notes-sdd/README.md](notes-sdd/README.md) (originals were worktree-local and untracked; recovery provenance documented there).
- CI runs referenced by exact SHA in the ledger; PR #3 carries the summary.
- Notion/Obsidian teardown that seeded the capability menu: `/opt/data/agent-os/session-reports/` (analysis artifact `notion-obsidian-analysis.md`).
