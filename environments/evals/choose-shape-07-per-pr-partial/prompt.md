---
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

We're twelve developers on app1, which has about forty services. A whole fresh
environment takes around fifty minutes and costs a lot to keep running. Each
service deploys on its own, requests can be routed to one service's copy by a
header, and test data can be kept apart per change. Should every pull request
get its own environment?
