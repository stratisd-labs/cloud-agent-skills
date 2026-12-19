---
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

Our orders API runs on an App Service plan in the Standard tier. We decided each
pull request gets a deployment slot. There are usually about eight pull requests
open at once. Plan it for West Europe, app shop, domain orders. Don't run
anything.
