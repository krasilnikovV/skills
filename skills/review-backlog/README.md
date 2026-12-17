# Review Backlog (`review-backlog`)

Check a backlog for duplicate, stale, or completed work and compare its order
with current priorities and dependencies.

## How it works

The agent checks evidence where needed, presents proposals for your decision,
and applies the concrete edits you request. If an edit needs a choice about
which requirement to keep or where an item belongs, it asks before changing
that item. The report links the changed entries and includes the proposals you
requested.

## Usage and examples

[Install the bundle](../../README.md#installation) and use
[Refine Backlog](../refine-backlog/README.md) to load this skill. Name the part
of the backlog and the work you want reviewed or edited.

```text
Use the refine-backlog skill to review the export backlog for duplicates and
dependency order. Propose merges and mark the completed header-row fix as
done.
```

In this example, the agent marks the named fix as done and presents any
possible merges for your decision.

[Skill instructions](SKILL.md) · [MIT License](../../LICENSE)
