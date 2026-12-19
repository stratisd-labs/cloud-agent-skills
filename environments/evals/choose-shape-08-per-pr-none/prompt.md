---
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

We're ten developers on app1. Its services can only be deployed together, as one
unit, and they all use one message broker and one identity provider that we
can't create more than once. Could we have an environment per pull request?
