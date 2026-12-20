---
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

App shop, domain orders, has a container app for the orders API in dev. We
decided pull requests get a partial environment: only the changed service is
deployed per pull request, everything else stays dev. Plan it for pull request
123 on Azure Container Apps, West Europe. Don't run anything.
