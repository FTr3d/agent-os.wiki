# Expanded life OS surfaces — proposal, not approved scope

User intends separate development sessions/branches per tab; wants full Agent OS including life administration and PKM. Established intent, not approval of every proposed feature below.

## Recommended additions
- Inbox: unified capture/triage for user-submitted notes, links, files and ideas. Optional imports later with separate authorization; not implicitly email client. Promote to X/task/project/event draft; preserve provenance; reversible processed/archive decisions.
- Projects: outcome with linked Hermes tasks, X notes, Work sessions, events and outputs. Metadata links references rather than creating second task DB. Areas of responsibility are persistent collections, not projects without ends.
- Life Admin: obligations and reference documents (renewals, appointments, bills, warranties). Domain records + linked X files; actions represented by Hermes tasks, dates optionally Calendar; no autonomous payments or legal/medical claims. Start manual entry.
- Review: daily/weekly review workflow across stale work, inbox, waiting tasks, unresolved agent decisions and projects. Update authoritative objects; no second planning task store. Could start as Today subview.
- Activity/Approvals: cross-cutting inspectable event trail and decision queue; persistent global entry and Today summary, not necessarily primary sidebar tab.
- Connections/Settings: auth/scopes, API/MCP keys, integration health, privacy, data export, recovery. Shared foundation, not independent late UI garnish.

## Within X before adding separate primary tabs
Library/sources/reading, journal/daily notes, pruning/intake review, knowledge collections, links/backlinks. Derived views of same canonical files. Reading-specific annotations optional later. Knowledge trust explicit/user-curated, not inferred from canonical location.

## Later optional domains
Finance (manual obligations first, bank integrations later), health (highly sensitive, minimum data and explicit controls), people/contact context (not scraped surveillance), goals (Projects subview until useful alone). Avoid separate tabs for every noun; routines share Hermes Jobs with different trigger policies.

## Proposed navigation grouping
Daily: Today, Inbox, Calendar, Review.
Doing: Projects, Kanban, Chat, Work.
Knowledge: X (notes, library, journal, intake subviews).
Life: Life Admin (finance/people/health as optional modules).
System: Agents, Jobs, Activity/Approvals, Connections/Settings.
Keep infrequent items collapsed and promote only with daily use evidence.

## Parallel development contract
Separate worktrees for sessions, not simultaneous branch switches in one checkout. Before parallel branches fix stable IDs, shared typed DTOs, adapter contract, design tokens/navigation registration, revisions/errors, demo fixtures and authorization vocabulary. Per-feature component directories; no simultaneous changes to shared api/types/App/tokens/package lock without coordination. Feature manifests/route registry changes go through integrator. Each surface has storage/authority table, real/demo adapter, tests and explicit out-of-scope list. Private fixture-only Vercel previews, no real credentials or X. Small PRs and integration checks; tabs are UI slices, not separate domain stores or runtimes.

## Suggested sequence
Shared foundations → Inbox + Projects alongside existing X/Kanban/Work strengthening → Calendar + Life Admin → Review + deeper PKM views → optional sensitive domains. Authentication before real remotely hosted data.
