# Calendar integration landscape — what Agent OS can sync, and how (2026-12-12)

Status: research note, 2026-12-12. Not a decision and not a build plan. It extends the earlier line in [Product and constraints](01-product.md) that "Google Calendar is the calendar authority": the authority question is reopened below as an explicit fork.

Evidence labels follow the wiki vocabulary. Facts marked [V] were extracted from the cited page on 2026-12-12. Claims without a citation are protocol knowledge or [Proposed].

## Verdict

1. Three families cover almost every calendar people use: **Google Calendar API**, **Microsoft Graph**, and **CalDAV** (iCloud, Fastmail, Nextcloud, Zoho, self-hosted servers). Build one adapter per family, not one per brand.
2. Everything else is one of four things: a read-only **ICS feed** (Google secret address, Outlook publish, iCloud share, Proton share link), a **scheduler** (Calendly, Cal.com, SavvyCal, Teamup), a **closed client** you can feed but not call (Notion Calendar, Fantastical, HEY), or a **unified API** that resells the same three families (Nylas, Cronofy, Merge).
3. "Sync all your calendars or none, then build your own views" requires Agent OS to own a canonical event store and treat providers as sources/targets. Keeping Google as the authority makes every other calendar second-class and every custom version a skin over Google's data.

## Matrix A — native calendar APIs (read/write)

| Provider | API and auth | Incremental sync | Push | Notes |
|---|---|---|---|---|
| Google Calendar | REST v3; OAuth 2.0 [7] | `syncToken` on `events.list`; full resync when the token is rejected | `events.watch` webhook channel over HTTPS; renew before expiry; domain verification is no longer required [1][2] | External OAuth app in **Testing** gets refresh tokens that expire in **7 days** [3]; 2026-27 usage tiers and billing change [4][5]; read-only ICS also available [6] |
| Microsoft 365 / Outlook.com | Graph v1.0; OAuth 2.0 delegated, `Calendars.ReadWrite` | `deltaLink` per calendar | Subscription webhooks; calendar-event subscriptions max **4,230 minutes (~3 days)** and must be renewed [8]; validation handshake [9] | EWS in Exchange Online starts being disabled **October 2026** and is fully disabled **April 2027** — build on Graph, not EWS [10]; ICS publishing also exists [11] |
| Zoho Calendar | REST v1; OAuth 2.0 [19] | CalDAV sync; REST list/get | No push documented — poll | Also exposes CalDAV [20]; relevant only if Zoho is actually in use |
| Feishu / Lark | Server API; tenant/user tokens [30] | Query by time range | Event subscriptions exist | Enterprise suite; relevant only for a Lark tenant |

## Matrix B — CalDAV (one adapter, many providers)

| Provider | Endpoint | Auth | Notes |
|---|---|---|---|
| iCloud Calendar | `caldav.icloud.com`, principal discovery | Apple Account + **app-specific password** [12][14] | Read/write; no OAuth; no push — poll; public share links are ICS [13]; the password is account-wide [48] |
| Fastmail | CalDAV | App password / API token [15] | Read/write; JMAP calendar access is explicitly "as soon as the specification is finalized" — CalDAV is the path today [15] |
| Nextcloud | CalDAV plus server-side calendar API [16] | App password | Self-hosted; read/write |
| Zoho | CalDAV endpoint [20] | Account password / app password | Read/write |
| Radicale | Self-hosted CalDAV/CardDAV [17] | Configurable (none, htpasswd, LDAP, OAuth) | Small Python server; good sidecar (see build order) |
| Baïkal | Self-hosted CalDAV/CardDAV [18] | User accounts | PHP + MySQL/PostgreSQL/SQLite |
| Synology, DAViCal, SOGo, Zimbra, mailbox.org, Posteo, GMX, Yandex | CalDAV endpoints | Varies | Same adapter; verify each host. DAVx⁵'s tested-services directory is the practical compatibility list [37] |

## Matrix C — read-only ICS / webcal feeds

| Source | How the link is produced | Limits |
|---|---|---|
| Google Calendar | "Secret address in iCal format" (private) or public address [6] | Read-only; full-feed refresh; no push |
| Outlook / Microsoft 365 | Publish an Internet calendar [11] | Read-only; publishing policy may be disabled by an admin |
| iCloud Calendar | Public calendar share link [13] | Read-only; only for explicitly shared calendars |
| Proton Calendar | "Share with anyone" ICS link; inbound subscription only | **No CalDAV and no API**; the only two-way-ish path is read-only subscription [21] |
| Any `webcal://` URL | Treat as `https://` GET | Read-only; deletions inferred from absence |

ICS is the cheapest adapter and the correct first slice: one parser handles Google, Outlook, iCloud, Proton and every `webcal` link. It can never write, and it cannot see changes faster than the poll interval.

## Matrix D — scheduling and adjacent services

These create or manage events; they are not a calendar store. Integrate one-way or read free/busy.

| Service | Surface | Role for Agent OS |
|---|---|---|
| Calendly | API v2 + webhooks [28] | Booking events → calendar; link-based scheduling |
| Cal.com | API v2; self-hostable [27] | Same, with an open-source deployment option |
| SavvyCal | REST API, personal or OAuth token [26] | Booking events |
| Teamup | REST API, read/write events [29] | Shared/team calendar with an API-first model |
| Motion | Application API, calendar events v2/v3 [24] | Auto-scheduling engine; consume its calendar output |
| Reclaim.ai | REST API for tasks, habits, buffers, calendars [25] | Focus-time engine on top of Google/Outlook |
| Morgen | Unified REST API over Google, M365, iCloud; early access [23] | Aggregator with its own API — useful as a reference, not a dependency |

## Matrix E — closed clients (feed them, don't call them)

| Client | Integration reality |
|---|---|
| Notion Calendar | Reads Google, Outlook and iCloud; the only "API" is a local `cron://` URL scheme to open an event — no server API [22] |
| Fantastical | No public API found; URL scheme and calendar subscriptions only [unverified] |
| HEY Calendar | No public API found [unverified] |
| Amie, Vimcal, Rise, Akiflow, Sunsama | Closed clients; no public calendar-data API found [unverified] |
| Apple Calendar (macOS/iOS) | EventKit is on-device only [39]; the server-side path is CalDAV. Four seams compared in the iOS section below |
| Samsung Calendar (Galaxy S25) | Reads Android's Calendar Provider; CalDAV reaches it through DAVx⁵ [37][38] |
| Obsidian Full Calendar Remastered | Calendar inside the vault; Google OAuth two-way plus CalDAV [40] — relevant because X is Obsidian |

The practical rule: be their **source** (CalDAV or Google/Graph), not their client.

## iOS / Apple Calendar — a client, not a provider

The iPhone Calendar app is a client that displays whatever accounts the device has: iCloud, Google, Microsoft Exchange, Yahoo, or a CalDAV server added by hand [47]. So "iOS users" are not one provider. An iPhone user may really be a Google or Exchange user, and those are already covered by Matrix A. Only the iCloud account and on-device calendars need iOS-specific seams.

Since iOS 17, EventKit splits calendar access into full access and write-only access, each with its own purpose string [45].

| Seam | What it covers | Credential | Write | Freshness | Cost / limit |
|---|---|---|---|---|---|
| iCloud CalDAV, server-side | iCloud calendars only | Apple ID + **app-specific password** [12][14] | Read/write | No push; poll every 5-15 min | Works while the phone is off and from web; the app-specific password unlocks the **whole Apple account**, not just calendars [48] |
| EventKit in a native iOS app | Every calendar account on the device, including local "On My iPhone" calendars [44] | OS permission prompt; no credential leaves the phone | Read/write | Only while the app runs; background refresh is unreliable [46][48] | Needs a native build and App Store review, clear purpose strings [49], and two devices mean two writers [48] |
| Agent OS as a CalDAV account on iOS | Agent OS's own calendars | Agent OS username/password | Read/write | iOS Fetch schedule when the server has no Push [47] | No app, works on every iOS device, but iOS controls refresh timing |
| ICS subscription | Whatever feed you publish | None | Read-only | Fetch schedule | Simplest; cannot write or report deletions |

**Recommendation.** For "my Agent OS calendar shows up in Apple Calendar", expose Agent OS as a CalDAV server (the Radicale sidecar in the build order) and have the user add it under Settings → Apps → Calendar → Accounts → Add CalDAV Account [47]. For pulling iCloud events into Agent OS views, use iCloud CalDAV with an app-specific password, create a dedicated Agent OS calendar rather than mirroring every calendar, and tell the user the password is account-wide and revocable [48]. Defer the native EventKit app, with the seam kept: it is the only path to on-device local calendars and offline mobile UX, but it is a second client, not a sync engine.

## Matrix F — unified calendar APIs (buy the adapters)

| Vendor | Pricing signal | When it wins |
|---|---|---|
| Nylas | Free 5 accounts; $15/mo for 10 accounts; $49/mo for 25 [41] | Multi-tenant product that must support many providers fast |
| Cronofy | Enterprise/OEM pricing; third-party listings put the API starter around $139/mo and OEM from $819/mo — confirm current [42] | Scheduling-heavy products |
| Merge | Unified API, Launch from $650/mo [43] | HR/ATS-style multi-provider integrations |
| Truto, Apideck, Unified.to | Same category; not priced here | Compare only if buying |

For one user, buying is more expensive than building the four adapters, and it puts every event in a third party's cache. For multi-tenancy later, these become a legitimate shortcut.

## Matrix G — standards and server implementations

- iCalendar data model: RFC 5545 [33]. CalDAV: RFC 4791 [32]. Efficient change sync: `sync-collection`, RFC 6578 [34]. Server-side scheduling: RFC 6638 [35]. Email invitations: iMIP, RFC 6047 [36].
- JMAP for Calendars is still an Internet-Draft (draft-28, August 2026) [31]. That is why Fastmail has not opened JMAP calendar access yet [15]. Do not plan on JMAP calendars.
- Reusable servers: Radicale [17], Baïkal/SabreDAV [18], Nextcloud [16]. Reuse one instead of implementing CalDAV server semantics.

## How sync actually works per family

- **Google**: `events.list` with a `syncToken` returns only changes; a 410 forces a full resync. `events.watch` opens a channel that must be renewed; the notification only says "something changed", so the handler still fetches with the token [1]. Domain verification is no longer a prerequisite [2].
- **Microsoft Graph**: `delta` returns changes plus a `deltaLink`; subscriptions expire in under three days for events and must be renewed on a schedule, not on failure [8][9]. Personal Microsoft accounts and work accounts use the same endpoints.
- **CalDAV**: `PROPFIND` discovers principals and collections, `REPORT` queries by time range, `sync-collection` plus ETags gives incremental sync [32][34]. There is no standard third-party push; poll every 5-15 minutes.
- **ICS**: fetch the whole feed and diff locally. Absence means deletion only after a complete fetch; a partial fetch must never delete rows.
- **Dedupe**: the same event can arrive twice (Google API plus a subscribed ICS of the same Google calendar). Key on iCal `UID` plus `RECURRENCE-ID`, and give one source precedence per UID.

## Data model for "your own calendars and versions" [Proposed]

```text
sources(id, kind, account, remote_calendar_id, color, mode, cursor, last_sync_at)
events(id, source_id, uid, recurrence_id, etag, starts_at, ends_at, tz, all_day,
       rrule, summary, status, raw_ics)
event_links(event_id, object_type, object_id)      -- task | project | note | person
views(id, name, query_json, layout, created_at)
view_versions(id, view_id, query_json, created_at) -- immutable snapshots
```

- A **view** is a saved query plus a layout (day/week/month/agenda/timeline), not a copy of events. Filters: source calendars, linked projects/tasks, tags, working hours, "only agent-created".
- A **version** is an immutable snapshot of that query, so "my semester view" can change next term without rewriting what it meant before.
- **Derived events** (task deadlines, planned work blocks, habit streaks) are computed at render time and are not stored as calendar events. "Commit to calendar" writes a real event to a chosen writable source.
- Expose selected views as separate **CalDAV collections** so the phone and desktop clients see them without the app. This is the integration seam for Samsung/Apple/Thunderbird.

## The authority fork (decision needed)

- **A. Google remains authority** (current wiki line): cheapest, but non-Google calendars are read-only mirrors, custom calendars live only as overlays, and writes must be routed through Google.
- **B. Agent OS store is authority**: delivers "all or none", true custom calendars and versions, and offline writes; cost is write-back, conflict handling and invitations.
- **C. Hybrid** (recommended for v1): external calendars stay authoritative for their own events; Agent OS owns its own calendars and composes both in views. The seam to B is already there — Agent-owned calendars are authoritative in the canonical store from day one.

Do not quietly rewrite the existing decision; pick one and record it in [Decision log](05-decisions.md).

## Build order (smallest first)

1. **Canonical store + ICS adapter + view engine, read-only** — 2-4 days. Proves the product: real calendars, real views, no OAuth.
2. **Google adapter, read-only** — 3-5 days. OAuth, `syncToken`, 5-minute poll; add `watch` later.
3. **CalDAV adapter, read/write** — 4-6 days. Unlocks iCloud, Fastmail, Nextcloud, Zoho, Radicale.
4. **Microsoft Graph adapter** — 3-5 days. Delta plus subscription renewal.
5. **Write-back, approval and conflicts** — 5-7 days. `If-Match`/ETag, idempotent UID, per-source write policy, audit.
6. **Radicale sidecar as Agent OS's CalDAV endpoint** — 2-3 days. iOS adds it under Settings → CalDAV, Android through DAVx⁵, desktop through Apple Calendar or Thunderbird; Agent OS talks to it through the same CalDAV adapter.

Read-only MVP: about a week. Full read/write across the three families: 4-6 weeks part-time.

## Prototype built in this session (2026-12-12)

A working single-file prototype lives at `../prototypes/calendar.html` (outside the app; not wired to the server): month/week/day/agenda, real `.ics` file and link import, read-only imported feeds, calendar creation from five templates, calendar rename/recolour/delete, event CRUD, task → plan creation, event types and templates, project/task/note/person links, saved views over calendars/types/project/search/hours/linked-only with colour-by and density, and view versions with diff and restore. Data is browser-local. It deliberately stops before live OAuth/CalDAV sync, server persistence and invitations — those are the build-order slices above. The customisation menu and the integration contract with tasks, projects, notes and people are in [Calendar customisation](26-calendar-customisation.md).

## Risks and unknowns

- **Google's February 1, 2027 Workspace AI Tools Addendum** says external AI agents accessing Workspace data must use Google Workspace MCP servers or the Workspace CLI [5]. Whether a personal, single-user Agent OS counts as an "external AI agent" is unclear. This is the biggest strategic unknown; do not design the agent's calendar access around direct Calendar API calls without checking it.
- Google OAuth in Testing expires refresh tokens after 7 days [3]; publishing or verification is required for stable tokens.
- Google Scaled Tier billing starts April 1, 2027 above the daily no-charge allowance [4]; irrelevant at single-user volume, relevant for multi-tenancy.
- Graph calendar subscriptions must be renewed roughly every three days [8].
- Apple has no OAuth and no push for third-party CalDAV; app-specific passwords only [12][14].
- Proton and Tuta cannot be synced (no API, no CalDAV) [21]; HEY exposes no public API [unverified].
- ICS feeds are read-only, poll-based and can lag; never present them as live.
- EWS is being switched off in Exchange Online through April 2027 [10]; do not build on it.
- Creating events **with attendees** is a separate problem: organizer identity, iTIP/iMIP email, RSVP handling [35][36]. Defer it.
- Recurrence exceptions, all-day events and time zones are where calendar sync bugs live; test with real calendars before claiming sync works.

## Not checked in this pass

- Exchange on-premises beyond EWS retirement, Chinese providers other than Feishu, E2EE bridges (EteSync, SilentSuite), and current Cronofy list pricing.

## Sources

[1] https://developers.google.com/workspace/calendar/api/guides/push — Google Calendar API — push notifications
[2] https://support.google.com/googleapi/answer/7072069 — Google — domain verification no longer required for push
[3] https://developers.google.com/identity/protocols/oauth2 — Google OAuth 2.0 — testing refresh tokens expire in 7 days
[4] https://developers.google.com/workspace/calendar/api/guides/quotas — Google Calendar API — quotas and 2026-27 tiers
[5] https://developers.google.com/workspace/guides/quota-usage-tiers — Google Workspace — usage tiers rollout
[6] https://support.google.com/calendar/answer/37648 — Google Calendar — secret address in iCal format
[7] https://developers.google.com/workspace/calendar/api/auth — Google Calendar API — scopes
[8] https://learn.microsoft.com/en-us/graph/webhooks — Microsoft Graph — webhooks and subscription lifetime
[9] https://learn.microsoft.com/en-us/graph/change-notifications-overview — Microsoft Graph — change notifications overview
[10] https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online — Microsoft — EWS deprecation in Exchange Online
[11] https://support.microsoft.com/en-us/outlook/introduction-to-publishing-internet-calendars — Outlook — publishing Internet calendars (ICS)
[12] https://support.apple.com/en-us/102654 — Apple — app-specific passwords
[13] https://support.apple.com/en-gb/guide/icloud/mm6b1a9479/icloud — Apple — share a calendar on iCloud.com
[14] https://cli.nylas.com/guides/icloud-caldav-settings — Nylas — iCloud CalDAV settings
[15] https://www.fastmail.com/dev — Fastmail — developer API (CalDAV calendars)
[16] https://docs.nextcloud.com/server/latest/developer_manual/digging_deeper/groupware/calendar.html — Nextcloud — calendar integration
[17] https://radicale.org — Radicale — CalDAV/CardDAV server
[18] https://sabre.io/baikal — Baikal — CalDAV/CardDAV server
[19] https://www.zoho.com/calendar/help/api/introduction.html — Zoho Calendar API
[20] https://www.zoho.com/calendar/help/setup-caldav-sync.html — Zoho — CalDAV sync
[21] https://proton.me/support/subscribe-to-external-calendar — Proton — subscribe to an external calendar (no CalDAV)
[22] https://www.notion.com/help/notion-calendar-connections — Notion Calendar — connections and local API
[23] https://docs.morgen.so — Morgen API
[24] https://api-docs.usemotion.com — Motion API
[25] https://apis.io/providers/reclaim-ai — Reclaim.ai API overview
[26] https://docs.savvycal.com/developers/v1/api — SavvyCal API
[27] https://cal.com/docs/api-reference/v2/introduction — Cal.com API v2
[28] https://developer.calendly.com/docs/getting-started/introduction.md — Calendly API v2
[29] https://calendar.teamup.com/kb/api-teamup-calendar — Teamup Calendar API
[30] https://open.feishu.cn/document/server-docs/calendar-v4/overview — Feishu/Lark calendar API
[31] https://datatracker.ietf.org/doc/html/draft-ietf-jmap-calendars-28 — IETF — JMAP for Calendars draft
[32] https://www.rfc-editor.org/rfc/rfc4791 — RFC 4791 — CalDAV
[33] https://www.rfc-editor.org/rfc/rfc5545 — RFC 5545 — iCalendar
[34] https://www.rfc-editor.org/rfc/rfc6578 — RFC 6578 — WebDAV sync-collection
[35] https://www.rfc-editor.org/rfc/rfc6638 — RFC 6638 — CalDAV scheduling
[36] https://www.rfc-editor.org/rfc/rfc6047 — RFC 6047 — iMIP
[37] https://www.davx5.com — DAVx5 — CalDAV sync for Android
[38] https://developer.android.com/identity/providers/calendar-provider — Android — Calendar Provider
[39] https://developer.apple.com/documentation/eventkit — Apple — EventKit
[40] https://obsidian-full-calendar-remastered.github.io/plugin-full-calendar — Obsidian Full Calendar Remastered
[41] https://www.nylas.com/pricing — Nylas pricing
[42] https://www.cronofy.com/pricing — Cronofy pricing
[43] https://www.merge.dev/pricing/unified — Merge pricing
[44] https://developer.apple.com/documentation/eventkit/accessing-calendar-using-eventkit-and-eventkitui — Apple — accessing Calendar using EventKit (access levels)
[45] https://developer.apple.com/documentation/technotes/tn3152-migrating-to-the-latest-calendar-access-levels — Apple TN3152 — migrating to the latest Calendar access levels
[46] https://developer.apple.com/documentation/eventkit/updating-with-notifications — Apple — EventKit change notifications while the app runs
[47] https://support.apple.com/en-gb/guide/iphone/iphc37be2016/ios — Apple — add a CalDAV account on iPhone; Fetch schedule
[48] https://developer.apple.com/forums/thread/859101 — Apple Developer Forums — iCloud CalDAV vs EventKit for two-way sync
[49] https://developer.apple.com/help/app-review/guideline-reference/5-1-1-purpose-strings — Apple — App Review 5.1.1 purpose strings
