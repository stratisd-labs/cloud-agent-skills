---
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
runs: 3
---

For pull request 123 of app shop we run a partial per-PR environment in West
Europe: only the orders API gets its own copy, ca-shop-orders-pr123-weu. It
calls the Service Bus namespace sbns-shop-shared-dev-weu that every pull request
and dev environment shares. Business unit marketing, run by the platform team
(mailbox platform-team@example.com), IaC in example-org/shop-infra. Which tags
should the Service Bus namespace get? Nothing is defined for tags yet.
