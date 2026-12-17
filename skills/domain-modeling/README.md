# Domain Modeling (`domain-modeling`)

Agree on precise domain terms and record the rationale for architecture
decisions that would be costly to reverse.

## When to use it

- **Clarify a term.** Check the glossary and code, test the definition against
  a concrete scenario, and update the glossary once you agree.
- **Record an architecture decision.** After choosing among viable alternatives,
  record why you made the choice when it would be costly to reverse and the
  rationale would be hard to infer from code.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

```text
Use the domain-modeling skill to resolve what we mean by "account".
We use it for the person who signs in and for the organization that pays.
Check both meanings against the case where one person belongs to two
organizations.
```

## Files

The agent follows the project's document locations and templates. With
the defaults, `GLOSSARY.md` holds the agreed language and `docs/adr/` holds
UTC-stamped decision records. A `GLOSSARY-MAP.md` can point to the glossary
for each context in a project with several contexts.

- [Default glossary format](GLOSSARY-FORMAT.md)
- [Default ADR format](ADR-FORMAT.md)

[Skill instructions](SKILL.md) · [Upstream source](UPSTREAM.md) · [MIT License](LICENSE)
