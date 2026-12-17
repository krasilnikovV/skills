# Refine Backlog (`refine-backlog`)

Save agreed deferred work, choose what to discuss next, or review an existing
backlog from one entry point.

## What you can ask for

| Task | Result | Bundled skill |
| --- | --- | --- |
| Save agreed deferred work | Links to entries created, updated, or already present. | [Save Deferred Work](../save-deferred-work/README.md) |
| Recommend the next item | A recommendation if an item is ready, with an account of the entries above it. | [Recommend Backlog Item](../recommend-backlog-item/README.md) |
| Check duplicates, status, or dependencies | Findings, proposed changes, and any concrete edits you request. | [Review Backlog](../review-backlog/README.md) |

## Backlog sources

The agent uses the source you name, then project rules, then `docs/backlog.md`.
The source can be one or more Markdown files, or a tracker list or view.
For tracker work, the agent needs access through the project's tools.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill
in your agent client. You can combine actions in one request.

```text
Use the refine-backlog skill to save scheduled CSV exports as agreed for
later, then recommend the next item ready for refinement.
```

The agent saves the deferred item and rereads the updated backlog before
recommending the next item.

[Skill instructions](SKILL.md) · [MIT License](../../LICENSE)
