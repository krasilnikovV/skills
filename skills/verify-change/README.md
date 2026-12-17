# Verify Change (`verify-change`)

Get an independent review of uncommitted changes or one commit before
deciding what to fix or accept.

## Review scope

| Target | What the agent reviews |
| --- | --- |
| Uncommitted changes | Staged, unstaged, and new non-ignored files in the main Git repository. |
| One commit | The commit against its parent. Specify the comparison parent for a merge or choose one when asked. |

## Workflow

1. **Gather evidence.** The agent identifies the exact change and reads the
   requirements, affected code, callers, and tests.
2. **Investigate findings.** It distinguishes confirmed defects, risks, and
   optional improvements. When more evidence would change a finding, it
   runs a targeted check where possible.
3. **Deliver the report.** You get the scope, findings and their consequences,
   and checks actually run. When the destination is clear, the agent saves
   the same report as a new UTC-stamped `*-review.md` in the feature's document
   directory.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client from the Git project.

```text
Use the verify-change skill to review the uncommitted CSV export changes
against the agreed spec.
```

```text
Use the verify-change skill to review HEAD. Check whether the pagination
fix preserves the order of records with the same timestamp.
```

[Skill instructions](SKILL.md) · [Default review format](REVIEW-FORMAT.md) · [MIT License](../../LICENSE)
