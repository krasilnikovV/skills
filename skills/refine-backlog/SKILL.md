---
name: refine-backlog
description: Save agreed deferred work, recommend the next backlog item, or review and update a backlog.
disable-model-invocation: true
---

Interpret the owner's request in their own words. Identify each requested action and ask what they want done if the intent is unclear.

## Choose the source

Use the source in the request first. Otherwise, follow project rules, including any document they point to for backlog configuration. With neither, check `docs/backlog.md` relative to the project root.

Use the configured set of Markdown files or the selected tracker list or view. Use the project's available tracker tools and preserve the order of the chosen list or view for recommendation. Ask only for details needed for the current action, such as which files are members, how they are ordered, or where to write. If a needed local file is missing, ask whether to create it or use another source.

If access fails, identify what you could not read or write. Ask for access or for the relevant list when it would let you continue. A user-supplied snapshot can support review or recommendation. Identify material statuses or dependencies you could not verify from it.

## Carry out the request

Read the complete instructions for each action before performing it.

- To record work agreed for later in the conversation, read [save-deferred-work](../save-deferred-work/SKILL.md).
- To suggest what to take next or assess a candidate, read [recommend-backlog-item](../recommend-backlog-item/SKILL.md).
- To inspect the backlog for problems, propose changes, or apply requested edits, read [review-backlog](../review-backlog/SKILL.md).

Resolve these paths from the directory containing this file and any required resources from their own skill directories. Use the siblings from this installed bundle. If a needed dependency or resource is missing or unreadable, name it and stop before the dependent action. Point to the [bundle restoration instructions](https://github.com/krasilnikovV/skills#installation).

Run the requested actions in sequence. When asked to save deferred work and recommend next, finish saving and reread the updated source before recommending. If a decision or access problem pauses the work, report which items were saved or found, what remains pending, and what is needed to continue. Wait for resolution before proceeding to later actions.
