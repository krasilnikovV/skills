# Create Plan (`create-plan`)

Turn agreed requirements and a chosen approach into a verifiable implementation
plan. Use the same skill to revise an existing plan.

## Workflow

1. **Recover the agreement.** Point the agent to the scope and technical
   approach. An approach agreed in the conversation works too.
2. **Write the plan.** Each numbered step has an observable result, any
   blocking dependencies, and a check with its expected outcome.
3. **Review the saved version.** The agent writes `plan.md` and returns its
   full text for approval. A revision keeps verified progress where the
   evidence still applies, reopens steps that need another check, and returns
   the plan to awaiting approval.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

```text
Use the create-plan skill to write the implementation plan for filtered CSV
export from the approved spec and design. Include checks for a filter with
matching orders and a filter with no matches.
```

To revise a plan, name the existing `plan.md` and describe what has changed.
Once the saved version is ready, start a new session with
[Implement Slice](../implement-slice/README.md) to approve it and assign
the whole plan or a named step.

[Skill instructions](SKILL.md) · [Default plan format](PLAN-FORMAT.md) · [MIT License](../../LICENSE)
