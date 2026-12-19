---
type: regex
target: last_message
match: contains
flags: is
---

per.{0,3}(?:feature.{0,3})?(?:branch|pr\b|pull)|ephemeral|short.lived
