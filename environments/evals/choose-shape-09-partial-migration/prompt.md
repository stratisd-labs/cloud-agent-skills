---
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

We use a partial per-PR environment: only the services a pull request changes
get their own copy, and the rest, including the database, are the shared dev
ones. This PR changes a service and adds a database migration. Can the PR's
environment run the migration?
