---
type: llm
---

The answer warns that the preview URL is public, even for a private repository,
so nothing sensitive or real can be reachable from it. It runs end-to-end tests
against the preview URL in the workflow before merge, deletes the preview when
the pull request closes, and passes the shared dev backend URL to the frontend
as a build input.
