# Agent OS — shared project wiki

Status: living project record covering planning and implementation; the workspace-UX build is consolidated on `Base/V0.0.1` and merged to `main` — current build records: [Resumption 2026-12-08](13-resumption-2026-12-08.md), [Notes: Notion feel on an Obsidian substrate](17-notes-notion-ux.md) (PR #3, merged), [Minimal shell rebuild](18-app-shell-minimal-rebuild.md) (PR #5, open and mergeable).

This is a plain-Markdown, Obsidian-compatible wiki for the user and implementation agents. It is distinct from X and contains no private notes or credentials. Its authoritative hosted copy is `/opt/data/agent-os/wiki`. Downloaded copies are snapshots, not synchronized replicas.

## Start here
- [Product and constraints](01-product.md)
- [Architecture and agent control](02-architecture.md)
- [Verified integration evidence](03-evidence.md)
- [Delivery gates and open decisions](04-delivery.md)
- [Decision log](05-decisions.md)
- [Sources](06-sources.md)
- [Interactive demo and verification](07-demo.md)
- [Continuing-codebase starter](08-starter.md)
- [Live Vercel preview and verification](09-vercel-preview.md)
- [Expanded life OS surfaces — proposal](10-life-os-surfaces.md)
- [Historical v1 ingestion and review slice](11-v1-build.md)
- [Workspace UX session — implementation, blockers and branch state](12-workspace-ux-session.md)
- [Resumption 2026-12-08 — build record, reviews, cleanup](13-resumption-2026-12-08.md)
- [Agent runtime landscape — programmatic chat backends (2026-12-08)](14-agent-runtime-landscape.md)
- [Chat UI/UX patterns — measured AI-chat interfaces (2026-12-08)](15-chat-ui-ux-patterns.md)
- [Chat-with-agents build record — branch Agents, PR #2 (2026-12-09)](16-chat-agents-build.md)
- [Notes: Notion feel on an Obsidian substrate — branch Notes, PR #3 (2026-12-09)](17-notes-notion-ux.md)
- [Minimal shell rebuild — branch app-shell, PR #5 (2026-12-10)](18-app-shell-minimal-rebuild.md)
- [VPS production backend — architecture spec and rung plan (2026-12-10)](19-vps-production-backend.md)
- [VPS root bootstrap — paste-once runbook](20-vps-root-bootstrap.md)
- [Agent rules and permissions — design (2026-12-11)](21-agent-rules-permissions.md)
- [Agent connections vs inference wiring — design (2026-12-11)](22-agent-connections-vs-inference.md)
- [Build plan — agent connections and inference wiring](23-build-plan-agent-wiring.md)
- [Session record — the wiring landed, and what it exposed (2026-12-12)](24-session-record-wiring-landed.md)
- [Calendar integration landscape — every provider Agent OS could sync (2026-12-12)](25-calendar-integration-landscape.md)
- [Calendar customisation and the Agent OS object graph (2026-12-12)](26-calendar-customisation.md)
- [Maintenance contract](AGENTS.md)

## Evidence vocabulary
- **Established:** a user requirement.
- **Verified:** observed tool output or user-supplied execution output; say which.
- **Source-inspected:** present in installed source, not exercised end to end.
- **Proposed:** recommendation, not an established decision.
- **Unknown:** requires a specific check.

## Continuity
Read this index and relevant pages before Agent OS work. The wiki is durable storage, not automatically loaded model context. Maintain decisions, sources, uncertainty and acceptance evidence; do not turn conversations into uncited assertions. A read-only GitHub protection review runs every 72 hours into the Desktop Inbox (job `b3dd7a3f490f`); policy changes require approval. No automatic cloud/laptop synchronization is configured.
