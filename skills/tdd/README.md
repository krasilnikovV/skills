# Test-Driven Development (`tdd`)

Build one behavior at a time by seeing a focused test fail for the expected
reason and pass after the change.

## Workflow

```mermaid
flowchart LR
    Test["Write a focused behavior test"] --> Red["Observe the expected failure"]
    Red --> Fix["Make the smallest in-scope change"]
    Fix --> Green["Rerun the same test and observe a pass"]
    Green --> Test
```

Test through an interface a caller uses. Take the expected result from a
spec, contract, or worked example. If the test fails during setup, fix the
setup and rerun it before changing the implementation. For a behavior-preserving
refactor, run the same passing check before and after the change.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client. Provide an observable outcome and make the project's test
runner available.

```text
Use the tdd skill to make CSV export return the header row when the filter
matches no orders. Check the exported text through the existing export
interface.
```

You can also request TDD when assigning work with
[Implement Slice](../implement-slice/README.md).

[Skill instructions](SKILL.md) · [Test examples](tests.md) · [Mocking guidance](mocking.md) · [Upstream source](UPSTREAM.md) · [MIT License](LICENSE)
