---
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

We're ten developers on app1, a product with two services and one database. Our
IaC creates a whole fresh environment in about six minutes, and a script seeds
the test data. Can we get an environment for every pull request?
