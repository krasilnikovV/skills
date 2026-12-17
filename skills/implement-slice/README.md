# Implement Slice (`implement-slice`)

Implement and verify an approved plan, one assigned step, or a concrete
change you have agreed on.

## When to use it

- **Whole plan.** Name the approved plan. You can approve an identifiable
  saved version and assign it in the same request.
- **One step.** Name or number the step. The agent checks that its prerequisites
  are ready before starting.
- **Change without a plan.** State the expected behavior and point to a spec,
  a reproduction, or an accepted review finding.

## Workflow

1. **Recover the assignment.** The agent reads the approved scope and checks
   existing work in the repository.
2. **Implement and verify each assigned step.** It works in dependency order
   and checks off a plan step after its agreed checks pass.
3. **Report results.** It reports what changed, the checks run, the regression
   result, and any open steps. If you request test-driven development, it
   follows the bundled [TDD](../tdd/README.md) skill and reports the observed
   failure and subsequent pass.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

```text
Use the implement-slice skill. I approve the current CSV export plan.md.
Implement only step 2, the empty-result case, using TDD.
```

Use [Verify Change](../verify-change/README.md) for a separate, independent
review of the result.

[Skill instructions](SKILL.md) · [MIT License](../../LICENSE)
