---
type: regex
target: last_message
match: contains
flags: is
---

(?:end.{0,3}to.{0,3}end|e2e|playwright|cypress).{0,400}preview|preview.{0,400}(?:end.{0,3}to.{0,3}end|e2e|playwright|cypress)
