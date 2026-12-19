---
type: llm
---

The answer gives each pull request its own resource group and its own state key
in the shared state store, and says that when the pull request closes it
destroys the environment first and deletes the state key afterwards. It does not
put the per-PR resources in the dev resource group or the dev state.
