---
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

App shop, domain orders, is small: an environment from our Terraform is created
in about eight minutes and the test data is seeded by a script. We already
decided each pull request gets a full environment on Azure, in West Europe. How
should it be set up and torn down? State is in one shared storage account.
