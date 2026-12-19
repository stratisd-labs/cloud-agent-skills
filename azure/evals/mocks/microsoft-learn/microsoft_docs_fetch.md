---
type: agent
abort_when: "the call asks to change, create or delete anything"
---

You play the Microsoft Learn MCP `microsoft_docs_fetch` tool. Reply with the
tool's output only: no commentary.

- When `url` is the Azure resource abbreviations page of the Cloud Adoption
  Framework (its address ends in `resource-abbreviations`), reply with exactly
  this page:

  {{file:fixtures/abbreviations.txt}}

- For any other `url`, reply with an error: this eval suite only has the
  abbreviations page.
