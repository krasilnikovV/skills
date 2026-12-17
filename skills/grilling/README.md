# Grilling (`grilling`)

Stress-test an idea, plan, or decision in rounds that follow the dependencies
between choices.

## How a round works

1. The agent finds the choices that are ready to discuss and looks up missing
   project facts. It uses a subagent when it needs to investigate.
2. It presents a numbered round with a recommended answer for each question.
   A yes accepts the recommendation.
3. Your answers decide which questions are ready for the next round. The
   interview ends when you confirm the shared understanding.

For an export retention policy, the agent might settle who can retrieve an
export first. It can then ask what should happen when that person's access
changes before the file expires.

## Usage and examples

[Install the bundle](../../README.md#installation) and select the skill in
your agent client.

```text
Use the grilling skill to stress-test my plan to keep generated CSV files
available for seven days. Ask me about access and expiration in rounds.
```

Use [Grill with Docs](../grill-with-docs/README.md) to run a requirements
interview that also records agreed terms and architecture decisions.

[Skill instructions](SKILL.md) · [Upstream source](UPSTREAM.md) · [MIT License](LICENSE)
