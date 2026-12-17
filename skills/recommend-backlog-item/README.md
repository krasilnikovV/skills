# Recommend Backlog Item (`recommend-backlog-item`)

Find one item in an ordered backlog that's ready for a discussion about
requirements and scope.

## How it works

The agent checks the selected source in order, skipping work that is complete,
underway, or blocked. It uses related specs, tickets, or code when needed to
check status and dependencies. Open design questions can be discussed during
refinement. A decision about whether the work can go ahead may block it.

You get a linked recommendation and an account of the entries above it.
If nothing is clearly ready, the agent explains the obstacles and what evidence
or decision would help. The recommendation is read-only.

## Usage and examples

[Install the bundle](../../README.md#installation) and use
[Refine Backlog](../refine-backlog/README.md) to load this skill. You can name
a candidate to have it assessed first.

```text
Use the refine-backlog skill to recommend the next item ready for refinement.
Assess scheduled CSV exports first and account for the items above it.
```

[Skill instructions](SKILL.md) · [MIT License](../../LICENSE)
