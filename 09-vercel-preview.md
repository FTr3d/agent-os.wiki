# Vercel preview deployment

User-supplied review URL: https://agent-os-three-lake.vercel.app/
Repository: private https://github.com/FTr3d/agent-os ; working source /opt/data/agent-os/starter.

Commit 4a3f48149c7ea0b7a13a9084d1c5cd630560766f adds explicit VITE_DATA_MODE=demo selected by vercel.json build command. Browser-storage sample data adapter shares the UI API interface; local default still HTTP/filesystem. This is not hosted canonical X or live Hermes access. No secrets in frontend. Deployment protection was NOT enabled/verified by this work. Treat this URL as public; use sample data only. Standard hostname may be production alias, not ephemeral branch Preview.

Verified after push: remote main SHA matches; Vercel GitHub commit status success; GitHub Actions run 47694381098 completed success. Actual deployed Chromium test: loaded DEMO badge, ran labeled simulated Work, edited sample note, saved and reopened after reload; no /api requests, page errors or mobile X overflow at 390px. Local tests 23 pass; builds pass; audit zero vulnerabilities; independent review cleared with nonblocking suggestion for editor quota-failure regression.

Future work can use Git branches/PRs for review links once Vercel preview settings are established. Never switch deployed frontend to real API without backend authentication, authorization and isolated staging storage. localStorage persistence is per origin/browser, not shared storage or backup; simultaneous-tab semantics are best effort.
