---
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

Our app shop's web frontend is an Azure Static Web App, repository on GitHub,
and the repository is private. We want a preview for each pull request with
end-to-end tests against it before merge, calling the shared dev backend. Plan
it for West Europe. Don't run anything.
