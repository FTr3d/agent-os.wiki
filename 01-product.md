# Product and established constraints

## Thesis
A private browser workspace for daily priorities, scheduling, knowledge and agent-assisted execution. Make attention, available actions and outcomes clear; do not build a second agent runtime.

## Authoritative systems
- Hermes: agent backend for account-proxy sessions (cloud + local); owns its own sessions, execution, profiles, jobs and real Kanban tasks. As of 2026-12-08 (`Agents` branch, spec `docs/superpowers/specs/2026-12-08-agents-chat-design.md`) Agent OS also runs config-driven agents on pluggable drivers — OpenAI-compatible APIs and Hermes — with transcripts owned by Agent OS. The sole-backend rule is overturned for chat; Hermes remains the execution backend for Work and Kanban.
- X: ordinary Obsidian-compatible Markdown files and attachments, hosted alongside the eventual app. App supports full CRUD+.
- Google Calendar: calendar authority; standalone app needs its own authorization.

## Deployment and development
User will develop in cloud and on Omarchy laptop while awaiting VPS order confirmation. Eventual app and X are hosted, not laptop-dependent. Current Hermes is a separate Nous-hosted instance. User intends to provide an MCP or API for agents to fully control the application. No infrastructure deployment or private-data transfer has been authorized by this planning record.

## Surfaces
Today, Calendar, Kanban, bounded Chat, tool-enabled Work, Agents, Jobs and X Workspace. Preserve context between tasks, sessions, notes, events and outputs.

## X state
X is undergoing heavy pruning/rewrite: mixed AI-generated material and useful content. Do not equate canonical storage with trusted knowledge. Current laptop migration source is `/home/ftr3d/X-canonical/`, not empty `~/X`. Syncthing is in use; future laptop replica is optional and undecided. Do not impose the current folder structure on the future application.

## Visual direction
Dark default, optional light. Black/white with purple/blue hues inspired by Cuberto's Blue Flower. Red, yellow, green and other semantic colours remain available for status, notifications and tags. Pair state colour with text/icon; avoid decoration dominating work surfaces.

## Not yet delivered
The original comparative research and connected ten-part design/implementation package remain incomplete. Integration spikes do not substitute for that deliverable.
