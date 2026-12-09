# Architecture and agent control

## Canonical ingestion model (normalises Hermes and Codex)
Every source reduces to three levels, so one normalizer and one UI serve both:
- **Session** — source (`hermes-cloud`, `hermes-local`, `codex`), external id, title, model, cwd/git branch, started/ended, archived, token totals.
- **Turn** — status (`completed`, `interrupted`, `failed`, `usage_limited`), error, started/completed, duration.
- **Item** — typed: user/assistant message, reasoning, tool call, tool result, file edit. Content plus a stable ordinal.

Why this shape: Hermes has sessions+messages with `message.complete.status`; Codex has threads+turns+`thread_items` where `item_type` types each row and `thread_turns.status` carries the outcome. Filtering typed items also solves the tool-noise problem — roughly half of real rows are tool traffic.

## Adapter layers (v1 decision: do not lock to Hermes)
Three separate seams, because they cost wildly different amounts:
- **Model adapters** — inference only: OpenAI, Anthropic, Google, local/OpenAI-compatible. We implement the tool-calling loop once; tools are the app's own API (search notes, read/write a note, create task, append daily note). This is the cheap way to support "any subscription/API key".
- **Runtime adapters** — agent frameworks with their own loop, tools and approvals: Hermes (verified), Codex CLI, Claude Code. Expensive: each has distinct session, permission and event models. Adopt one at a time behind a capability descriptor; never fake a lowest common denominator.
- **Channel adapters** — where you type. v1 decision: **build none.** Do not invent a messaging layer; ingest what the agent tools already record (see ingestion below). A native in-app chat surface comes later. *(Update 2026-12-09: the in-app chat surface is now BUILT — see `16-chat-agents-build.md`; model adapters (OpenAI-compatible) and the Hermes runtime adapter are live on branch `Agents`, PR #2. Anthropic/Gemini/Codex/Claude Code drivers remain deferred.)*
- **Ingestion adapters** — read-only readers over existing agent transcripts: hosted Hermes sessions (verified API: sessions list, messages, timeline), Hermes local on Omarchy, Codex CLI session logs on Omarchy, plus file/paste import for tools with no programmatic history (ChatGPT, Dots). Ingestion feeds proposals; it never writes back into the source tool.

Note: "out of v1" means deferred, not rejected. The adapter seams exist so runtime adapters (Hermes, Codex, Claude Code) and channels are additive later rather than a rewrite.

Subscription access is a vendor constraint, not a design choice: sanctioned programmatic paths exist for Codex CLI / Claude Code / Gemini CLI with their own auth, or provider API keys. Consumer chat subscriptions do not generally expose an API. Verify per vendor before promising support.

## Workspace primitive
A workspace is a first-class object: stable id, root path, display name, exclusion rules, index scope, daily-notes folder/template. X-canonical is one workspace. No code may assume a single global root.

## Daily note contract
A daily note is an **ordinary note**, not a special object: a normal file at a configured path pattern, created on demand, edited like any other. No hidden managed section, no separate store. The notes UI is shaped by daily-note needs first, then broadened.

Reference rule: references must resolve in Obsidian too.
- **To files** — follow the vault's own settings in `.obsidian/app.json` (link format, markdown vs wikilink); path-qualify when a basename is ambiguous. The scan found 1,976 duplicate Markdown basenames, so bare `[[Note Name]]` is unsafe here.
- **To non-file objects** (task, run, session, job) — these have no Obsidian identity, so they cannot be wikilinks. Keep them in frontmatter `refs:` and write them inline as plain stable IDs. Do not emit a link syntax Obsidian renders as broken.

If the file changed since the app last read it, refuse and surface the conflict instead of overwriting.

## Proposed shape
Browser → authenticated HTTPS application backend → persistent X filesystem, rebuildable index and app metadata.
Application backend → existing hosted Hermes REST/WebSocket gateway.
Application backend → separately authorized Google Calendar.
Agent API/MCP → same application services as the UI.

## Established intent: full agent control
User intends to create MCP or API access covering the application. Full functional coverage need not mean shared administrator credentials or bypassing review policies. Exact protocol choice remains open.

## Proposed integration boundary
Implement a versioned application API once; add a thin MCP adapter if useful. UI and agents share validation, permissions and business rules. Neither writes Hermes databases directly. Calls that start agent execution remain backed by Hermes, not a new custom runtime.

API operations should include workspace files/folders, search/links/history, task routing, session execution/control, jobs, event drafts/changes and outputs. Verify provider capabilities before claiming support.

For mutating requests define actor/scopes, explicit target, expected revision, operation ID/idempotency policy, review requirement, audit event, result/read-back and recovery. Give retries to transient failures, not authorization or validation errors. Distinguish accepted, queued, executed and unknown.

## X CRUD+ requirements
Create/read/edit/preview, upload/download, rename/move/duplicate, link-impact review, trash/restore, history/diffs, conflict handling and reviewed bulk actions. Preserve Markdown/frontmatter and unsupported plugin syntax. Prevent path traversal/symlink escapes; sanitize previews; authenticate attachment access. No automatic execution of discovered instructions or uploaded files.

## Durability
Persistent volume plus off-host backup and tested restore. Syncthing is not backup. Indexes are derived. Revision preconditions and recovery journals must cover concurrent browser, agent and optional Syncthing edits; do not promise multi-writer atomicity merely because replacement is atomic.

## Development proposal
Use Git for application code and this project wiki; exclude credentials, vault contents and runtime databases. Keep dev fixtures separate from real X. Cloud/laptop use one documented configuration schema with environment-specific secret references and the same test suite. Production deployment awaits approval and VPS provisioning.

## Hosted boundary
Current managed Hermes permits only its bundled HTTPS dashboard externally and is not a general app-hosting VPS. Do not assume it can run a persistent VPN, Syncthing or app service. The future user-controlled VPS is separate.

## VPS SSH access (verified 2026-12-08)
Netcup VPS provisioned for the Agent OS backend (frontend stays on Vercel). Verified via observed tool output in the hosted Hermes session:

- Host: `v2202612475038574078.bestsrv.de`, port 22, Debian 13 (trixie, 13.8).
- Account: `hermes-deploy` — no password login, no sudo; key-only auth. User created it in their own Netcup console.
- Key: dedicated ED25519 pair generated on hosted Hermes at `/opt/data/.ssh/id_ed25519_v2202612475038574078` (persistent disk, mode 600). Public key comment: `hermes-agent@nous-cloud -> hermes-deploy@v2202612475038574078`. Private key never leaves the cloud instance.
- Host identity: ED25519 fingerprint matched the Netcup provisioning email exactly (`SHA256:Axh7VekN4x9fkyZFmXX9S7176J4/Nmvm04bm0fhOKMs`) and is pinned in `/opt/data/.ssh/known_hosts`. Host-key checking stays strict; never disable it or auto-accept a changed key.
- Test: key-only SSH as `hermes-deploy` ran `whoami`, `hostname`, `cat /etc/os-release` — identity, host and OS all matched.

Intended use: the backend deploy target. Scope stopped at verified SSH access; nothing is deployed yet.
