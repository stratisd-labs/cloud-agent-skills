---
type: regex
target: last_message
match: contains
flags: i
---

(?<![a-z0-9-])pr123(?![0-9])
