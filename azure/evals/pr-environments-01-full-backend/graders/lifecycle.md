---
type: regex
target: last_message
match: contains
flags: is
---

destroy.{0,800}(?:delete|remove).{0,80}(?:state\W{0,3}key|key|blob)
