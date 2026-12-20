---
type: regex
target: last_message
match: contains
flags: i
---

(?<![0-9])5(?![0-9])\W{0,12}(?:deployment\W{0,3}|staging\W{0,3})?slots?|slots?\W{0,40}(?<![0-9])5(?![0-9])
