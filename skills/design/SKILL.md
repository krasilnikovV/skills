---
name: design
description: Interview the project owner to choose a technical design for an agreed feature, new project, refactor, or migration, or to run a bounded feasibility check.
disable-model-invocation: true
---

# Design

Agree on how to meet an existing goal or contract. The owner chooses each material trade-off and approves the complete design in chat.

## Find the starting point

Read the project instructions and follow its document map and tracker conventions. Open the reference for the current task.

- Existing feature: [Feature](references/feature.md)
- First scenario in a new project: [New project](references/new-project.md)
- Refactor or migration: [Maintenance](references/maintenance.md)
- Standalone feasibility check, or a decision that needs an experiment: [Experiment](references/experiment.md)

For design decisions, establish the relevant facts from code, tests, and project documents before asking the owner. Use primary external sources when local evidence is insufficient. Cite the evidence behind constraints and distinguish observed behavior from agreed behavior.

## Work in rounds

1. Group the material decisions whose prerequisites are settled into the current round. Show the owner one concrete example and compare the outcome for each option on that example. Explain what each costs or gives up and which constraints drive your recommendation. When only one option fits, explain the constraints that rule out the others and ask the owner to choose it explicitly.
2. Wait for the owner's answers. Carry settled choices forward and ask about unresolved choices before moving to decisions that depend on them. If a necessary fact can only be established experimentally, follow the experiment reference before proceeding with the affected choice.
3. Check how the choices work together on typical and edge cases. For an option that departs from agreed behavior, name the affected requirement and ask whether to retain it or reopen it for requirements discussion. Resolve any conflict or missing case that affects the design before asking for overall approval.

## Record qualifying decisions as they settle

Check related ADRs before the owner chooses. If you think a decision qualifies for an ADR, explain to the owner what would have to change to reverse it after implementation, what rationale the code would leave unclear, and which viable alternative remains under the same requirements. All three are required. Judge the cost of switching between the viable options under the agreed contract. Capture decisions dictated by that contract in the design itself. Write a qualifying ADR in the round where the owner explicitly chooses. The explicit choice is sufficient permission to record it.

For ADR recording, read and follow [ADR-FORMAT.md](../domain-modeling/ADR-FORMAT.md) from the installed sibling skill. If the resource is missing or unreadable, name it and pause ADR recording. Point the owner to the [bundle restoration instructions](https://github.com/krasilnikovV/skills#installation).

## Approve the design, then offer to save it

Once every choice that affects the design is settled, show the complete approach in chat. Include why it was chosen, the important interactions, the alternatives considered and their trade-offs, and the consequences for the agreed scenarios. Ask the owner to approve the whole design. Agreement on individual decisions leaves this approval pending.

After overall approval, offer to save the design and show the exact path. For a feature, use the specification's directory and the project's design filename if one is prescribed, otherwise `design.md`. In other cases use the document map or the tracker's specification placement rules. If there is no spec and those rules leave the location unclear, ask whether the owner wants a document and where it belongs.

Before saving a design, check the sequence in the conversation. The owner must have approved a complete design shown in chat, seen the proposed destination after that approval, and then explicitly authorized writing there in a separate turn. If asked to save earlier, resume at the first unmet step. If the owner declines, retain the approved summary in chat.

For a new design file, look in the project instructions and their linked documents for an explicit design template. Use it when specified, otherwise read and follow [DESIGN-FORMAT.md](DESIGN-FORMAT.md). Apply requested edits to an existing design in its current structure.

If a choice changes long-term system boundaries, data flow or storage, external dependencies, or system constraints, name the lasting architecture document in the summary and propose what it should capture. Describe approved work awaiting implementation as planned. Leave changes to lasting documents to a separate `update-project-docs` invocation.

Close with the agreed design and any files written. Leave planning, ticket creation, and implementation to separate requests.
