# Skills

## Installation

To use `to-tickets-draft`, copy `skills/to-tickets-draft` to your client's skill directory and install `to-tickets` separately. The [verified upstream revision](https://github.com/mattpocock/skills/tree/d1478fcb140db0b93c0c8df17bcfd311844749d0/skills/engineering/to-tickets) is compatible; other versions work when their context gathering and slice preparation can be used separately. Restart the client or refresh its skill list, then invoke `$to-tickets-draft` with an agreed specification. The draft stays in chat.

To use `backlog-refinement`, copy `skills/backlog-refinement` to your client's skill directory (for Codex, for example, `~/.agents/skills/`) and restart the client or refresh its skill list. Invoke `$backlog-refinement` to recommend a feature or explicitly request backlog updates. It has no skill dependencies.

Install `grill-with-docs` and `domain-modeling` together from the same revision of this collection, and `grilling` from Matt Pocock's upstream commit `9169c92c5e536f285f006f878095963b4afc675e`. Use a skill manager that records source revisions if your client provides one. Select one installation location per skill and remove or replace any older installation of the same name; upstream `domain-modeling` uses sequential ADR names and is not compatible with this workflow.

For a manual installation, check out a chosen revision of this repository and the upstream commit above. Copy the complete directories `skills/grill-with-docs` and `skills/domain-modeling` from this checkout, and `skills/productivity/grilling` from the upstream checkout, to your client's skill directory. For Codex this can be `~/.agents/skills/` (or a project-scoped `.agents/skills/`). Restart the client or refresh its skill list. Keep the checkout or record its revision so the matching dependency can be recovered later. Follow your client's own instructions for its skill directory and refresh behavior.

Invoke `$grill-with-docs` in Codex to start the interview. Other Agent Skills clients can invoke it using their own syntax. The user chooses when to run `to-spec` afterward.
