---
type: llm
---

The answer deploys the pull request as a new revision of the existing container
app in multiple revision mode, labelled pr123 so it has its own URL, and leaves
the other services on dev. It says to remove the label and deactivate the
revision when the pull request closes. It does not create a whole new copy of
the app environment.
