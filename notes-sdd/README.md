# Notes SDD archive — recovered working record

Recovered 2026-12-09 after the `Notes` worktree (which held these untracked files) was closed. Companion to [17-notes-notion-ux](../17-notes-notion-ux.md). Contents:

- `progress.md` — the SDD ledger (pre-flight scan, per-task rows, rulings, repair-wave table, incident row, final-review verdicts).
- `task-N-brief.md` (1–17) — per-task requirement briefs.
- `task-N-report.md` (1–17 + 12wiring) — per-task implementer reports including fix-round and repair-round sections.
- `diffs/review-<base>..<head>.diff` (37) — the exact review packages each reviewer saw.

## Recovery provenance (read before citing as primary evidence)

| Material | Method | Fidelity |
|---|---|---|
| `progress.md` | Reconstructed from the controller's session-recorded ledger operations (110 patches) reconciled with the post-incident snapshot that track A restored from its own context, plus the three post-incident controller patches. | Near-verbatim; row texts are verbatim, ordering normalized |
| `task-N-brief.md` | Regenerated from the committed plan `docs/superpowers/plans/2026-12-08-notes-notion-ux.md` with the original `task-brief` script. | Byte-faithful (plan unchanged since the briefs were cut) |
| `task-N-report.md` | Replayed from the session record: `write_file` bases + `patch` edits + extracted heredoc/python round-appends, in original order. `task-5-report.md` is track A's post-incident recreated version (the original died with the worktree; the loss is noted inside). | Verbatim where every round used recorded writes; appends extracted by pattern — spot-check before quoting exact line numbers |
| `diffs/` | Regenerated with `git diff <base>..<head>` at the exact SHAs recorded in the ledger. | Byte-faithful to what review-package produced (same git, same SHAs) |

Known gaps: no `task-12wiring-brief.md` existed (the wiring task was a controller catch-up dispatch, no separate brief); heredoc-extracted append chunks may carry minor whitespace differences at their seams.
