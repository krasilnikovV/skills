# Update Project Docs (`update-project-docs`)

Turn decisions accepted in the current conversation into lasting updates to
project docs, with a chance to approve each edit.

## When to use it

Record accepted behavior in a project contract, reflect a decision in the
architecture guide, or update standing instructions such as `AGENTS.md`.
Point to the relevant discussion and name any documents you want to target.

## Workflow

1. **Propose.** The agent uses the project's document map to find the home for
   each decision. It shows the exact wording, path, and rationale for each
   numbered proposal in a read-only turn.
2. **Select.** Reply with an explicit instruction naming the proposals to apply.
3. **Apply.** The agent rereads the affected docs and applies the selected
   edits that still fit. If the latest text changes what an edit would mean,
   the agent shows the revised proposal for approval.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
the conversation where you accepted the decision.

```text
Use the update-project-docs skill to propose how to record our accepted
CSV export behavior in the project docs.
```

After reviewing the proposals, reply with the edits you want applied.

```text
Apply proposal 1.
```

[Skill instructions](SKILL.md) · [MIT License](../../LICENSE)
