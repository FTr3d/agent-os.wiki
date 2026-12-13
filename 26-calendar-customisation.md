# Calendar customisation and the Agent OS object graph (2026-12-12)

Status: design record and prototype record. Accepted by the user on 2026-12-12 as the starting point for the build. The user's directive on 2026-12-12: note every customisation layer; the calendar must integrate with every Agent OS system and read as one cohesive product even while it displays data from many sources; build **2 (advanced views + versions)** and **1 (event types + templates)** first.

The provider landscape is in [Calendar integration landscape](25-calendar-integration-landscape.md). This page is the product and integration contract.

## Principle: one object graph, the calendar is a projection

The calendar is not a second database and not a Google skin. Events, tasks, projects, notes and people are objects with stable IDs; the calendar links to them and renders them. A view is a saved query over that graph. A calendar is a container for events, not a copy of anyone else's data.

This is what makes "sync everything or nothing, then build your own calendar" coherent: every source feeds the same store, and every surface reads the same objects.

## Integration contract

| Object | Source of truth | Calendar reads | Calendar writes |
|---|---|---|---|
| Event | Canonical event store; mirrored from Google/Graph/CalDAV/ICS | Everything | Event fields, times, links, status |
| Task | Task system | Title, project, due date, status | "Create task" from an event; plan links |
| Project | Project system | Name, colour, area | Project link on event; never a copy |
| Note | X / Notes surface (Obsidian-compatible files) | Title, project | Note link on event; no note body duplication |
| Person | People system | Name | Person link on event |
| Calendar source | Provider adapter | Colour, read/write mode | Writes only to writable sources |
| Saved view | Calendar surface | Query and versions | New version on update; restore makes another version |

Rules:

1. **Stable IDs, references only.** An event stores `project_id`, `task_id`, `note_id`, `person_id` (or a generic `event_links` table), never a copy of the linked object's content.
2. **One writer per object.** The calendar never edits a task's body or a note's text; it links and can create a new object through the owning service.
3. **Views are queries.** Changing a view never moves or duplicates events. Two views over the same week show the same event objects.
4. **Derived events are computed.** Task deadlines, planned work blocks and habit streaks are rendered from their objects; "commit to calendar" writes a real event to a chosen writable source. The derived layer is never the source of truth.
5. **Colour is presentation.** Colour can come from calendar, project or a view setting; it is not stored on the event as meaning. Type is carried by a glyph and the type field.
6. **Imported feeds stay read-only.** No silent write-back into an ICS snapshot. Live two-way sync only through an authorised adapter with a per-source write policy.
7. **Writes are explicit and auditable.** Agent-created changes carry an origin marker; the approval queue arrives with item 3.

## Customisation layers

1. **Views** — filters (calendars, types, project, search, hours, linked-only), layouts, density, colour-by, versions.
2. **Schema** — event types with glyph, default duration and (later) custom fields; templates; calendar sets; per-source write policy.
3. **Presentation** — density, chip style, colour source, week start, working hours, weekends, time zones, colour-blind palette, print.
4. **Agent** — rules (protect mornings, buffers, no meetings after 16:00), auto-scheduling policy, approval queue, natural-language view builder, generated calendars.
5. **Sharing** — publish a view as ICS/CalDAV, booking page, read/free-busy/write permissions, embeds, export.

Deferred, with the seam kept: per-type custom fields, plan scenarios (A/B schedules), data snapshots ("what the calendar looked like on 1 September"), booking pages, shared views.

## View versions vs other kinds of version

- **View version** (built): an immutable snapshot of a view's configuration — layout, calendars, types, project, search, hours, linked-only, colour-by, density. Updating a view appends the previous configuration; restoring an old version appends another. The events never change.
- **Plan scenario** (deferred): two alternative schedules for the same period, compared side by side. It needs a separate overlay of planned blocks, not a second event store.
- **Data snapshot** (deferred): an as-of copy of event state for review or export.

Conflating these three is the usual mistake; keep the names distinct in the UI.

## Built in the prototype (2026-12-12)

`prototypes/calendar.html` — outside the app, browser-local, not wired to the backend.

- **Event types**: six built-ins (Meeting, Focus, Deadline, Travel, Personal, Habit) plus custom types with a glyph and default duration; types are filterable in views; a type used by events cannot be deleted.
- **Templates**: 1:1, Deep work, Weekly review, School run, Workout; applying one sets title, type, notes and duration.
- **Links**: project, task, note and person on every event; "Create task" from the event editor; agenda rows show the type glyph, calendar and project chip.
- **View builder**: calendars, event types, project, search, working hours, linked-only, colour-by (calendar/project), density (comfortable/compact), layout.
- **View versions**: update a saved view to create v2, inspect a per-field diff against an old version, restore an old version as a new version.
- **Colour by project**: a project-linked event takes the project colour, so a project's meetings, focus blocks and deadlines read as one thread regardless of source calendar.

Not in the prototype: live sync, server persistence, custom fields, plan scenarios, sharing, agent rules, invitations. Those are build-order slices below.

## Build decisions (settled 2026-12-12)

- Events live in the server calendar store; notes stay files; links use stable IDs.
- `Task` gains `dueAt` only. Planned blocks remain linked events, not a second schedule.
- This build stops at ICS file/link import. Google, Microsoft Graph and CalDAV are deferred to their own adapter slice.
- Data shape is two records: `Task` and `Event`, composed by the view. No single `items` table.
- Calendar is a Board / Calendar / List view inside the existing **Kanban** surface; the label stays Kanban and no fifth tab is added. The view primitive is built for that surface only, with a registry seam for later.
- No `Project` object: the newest branch deleted Projects, so events link tasks and notes only; the prototype's project colour and project filter are dropped.
- Port spec: `docs/superpowers/specs/2026-12-13-calendar-surface.md` on branch `calendar`.
- Recurrence is in scope at full strength: RRULE with `EXDATE`/`RDATE`, `RECURRENCE-ID` exceptions and `THISANDFUTURE`.
- Meeting notes are created from an event, not merely linked.
- Agent access is read-only this build; propose/approve writes are deferred to the rules slice.
- No reminders or notifications; the app has no delivery channel.
- Branch cleanup is done: 12 stale remote branches deleted, PR #5 closed, `Notes` renamed `develop` (now the default), `main` kept as release, `app-shell` kept as fallback.
- First run is empty with an import CTA; no demo seed — the public demo is retired.

## Build order

1. **Views + versions** (done in prototype) — 3-4 days to port into the app with tests.
2. **Event types + templates** (done in prototype) — 3-4 days to port; the link fields become a generic `event_links` table.
3. **Agent rules + approval** — the next slice: protect windows, buffers, auto-schedule policy, approve/undo.
4. **Backend sync adapters** — ICS first, then Google, CalDAV, Graph (see the landscape page).

The prototype's link fields are deliberately concrete (`taskId`, `projectId`, `noteId`, `personId`) for speed. The app build should replace them with `event_links(event_id, object_type, object_id)` so new surfaces can join the graph without a schema migration.

## Open questions

- Custom fields per event type: which types justify them, and do they need to round-trip through ICS/CalDAV?
- Type colour vs glyph: keep colour for calendars/projects and glyph for type, or allow type colour as a third mode?
- View ownership and sharing when Agent OS becomes multi-tenant.
- Whether an event can link to more than one project (currently one).
- How plan scenarios and data snapshots should be stored without duplicating the event store.
