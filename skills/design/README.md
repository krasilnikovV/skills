# Design (`design`)

Choose a technical approach for an agreed feature, a new project's first
scenario, a refactor, or a migration.

## When to use it

- **Feature or new project.** Compare approaches against the behavior and
  constraints you have already agreed on.
- **Refactor or migration.** Trace the behavior that must survive the change,
  including version compatibility and rollback for a migration.
- **Feasibility question.** Propose a bounded experiment and run it after you
  approve the method and limits.

## Workflow

1. **Compare options.** The agent studies project evidence and walks the same
   example through each viable approach, including failure cases.
2. **Choose in rounds.** You decide the trade-offs. As you choose, the agent
   records decisions that meet the [ADR criteria](../domain-modeling/ADR-FORMAT.md).
3. **Approve the whole design.** The agent explains the selected approach,
   alternatives, and consequences in chat. After approval, it offers a path
   for saving the design and waits for separate permission to write there.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

### Compare feature designs

```text
Use the design skill with the approved CSV export spec. Compare buffering
and streaming the same filtered order list, including a read failure after
the export has started.
```

### Check feasibility

```text
Use the design skill to propose a small experiment to measure memory use
when exporting 100,000 orders. State the input, method, and time limit so I
can approve the check.
```

## Files

A saved feature design typically goes in `design.md` beside the spec.

- [Default design format](DESIGN-FORMAT.md)
- [Feature](references/feature.md), [new project](references/new-project.md),
  [maintenance](references/maintenance.md), and [experiment](references/experiment.md)
  guides

[Skill instructions](SKILL.md) · [Create Plan](../create-plan/README.md) · [MIT License](../../LICENSE)
