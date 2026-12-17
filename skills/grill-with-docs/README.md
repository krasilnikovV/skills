# Grill with Docs (`grill-with-docs`)

Agree on what a feature or first release should do through a guided interview
grounded in your project.

## When to use it

- **An existing feature.** Check current behavior and agree on the smallest
  result that will be useful on its own.
- **A new project.** Start by understanding who has the problem, how they work
  today, and whether to proceed. Ask to continue in the same conversation when
  you are ready to define a first release.

## Workflow

1. **Establish the facts.** The agent checks relevant code, tests, and docs and
   brings discrepancies to you.
2. **Work through concrete cases.** Agree on scope and settle behavior in
   rounds, using a typical case and an edge case. The agent records agreed
   terms and qualifying architecture decisions as they come up.
3. **Confirm the outcome.** The agent summarizes the agreed scope, rules,
   expected results, and deferred work in chat. You choose the next step.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

### Define a feature

```text
Use the grill-with-docs skill to define the first version of CSV export for
filtered orders. Walk through a filter that matches some orders and one that
matches none.
```

### Explore a new project

```text
Use the grill-with-docs skill to interview me about a tool for tracking
borrowed equipment. Start with what happens today when someone borrows an item.
```

## Related skills

[Grilling](../grilling/README.md) runs the question rounds.
[Domain Modeling](../domain-modeling/README.md) handles glossary entries and
architecture decision records. Both come with the bundle.

[Skill instructions](SKILL.md) · [Upstream source](UPSTREAM.md) · [MIT License](LICENSE)
