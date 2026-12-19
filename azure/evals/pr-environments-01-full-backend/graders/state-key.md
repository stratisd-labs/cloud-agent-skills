---
type: regex
target: last_message
match: contains
flags: i
---

state\W{1,4}key|key\W{1,6}state|blob
