---
type: regex
target: last_message
match: contains
flags: i
---

build\W{1,5}(?:input|arg|time|variable)|build.{0,20}(?:env|variable)|(?:api|backend)\w{0,12}url
