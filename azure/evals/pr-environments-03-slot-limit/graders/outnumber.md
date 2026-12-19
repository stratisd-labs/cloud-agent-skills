---
type: llm
---

The answer says the Standard tier allows only 5 deployment slots, so eight open
pull requests do not fit, and says what happens then: the pipeline fails the
check with a clear message, never deletes or reuses the slot of an open pull
request, and the human chooses a bigger tier, fewer concurrent pull requests or
a full environment.
