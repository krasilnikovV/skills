---
name: create-plan
description: Write or revise an implementation plan for an agreed feature, refactor, or migration. Invoke explicitly to prepare the plan for owner approval.
disable-model-invocation: true
---

# Create Plan

On explicit invocation, write one `plan.md` for the agreed scope and hand it back for approval.

## Recover the scope and find the file

- Read the relevant project instructions, tracker conventions, documents, code, and tests. Recover the scope and technical approach from agreed documents and explicit owner decisions. An approach chosen in conversation is sufficient. Include additional work only if the owner agrees to expand the scope.
- For a revision, find and update the existing `plan.md`. For a new plan, follow the project's placement rules. Without a rule, put it beside the spec or design, or in the unambiguous change directory when neither document exists. If the destination is unclear, propose a specific path and confirm it before writing.
- Resolve questions from the evidence first. Ask a focused question before writing if a choice materially affects the plan. For an unresolved conflict with a spec, architecture document, ADR, or other governing documentation, cite the requirement and the conflicting approach or observed behavior. Propose a separate task to resolve it through the full workflow starting with a grilling interview. Carry forward any exception the owner has explicitly agreed to.

## Write the steps

- For a new file, look in the project instructions and their linked documents for an explicit implementation plan template. Use it when specified, otherwise read and follow [PLAN-FORMAT.md](PLAN-FORMAT.md). For an existing plan, make the requested revision in its current structure.
- State the agreed goal, scope, and approach. Link the relevant documents and summarize decisions made in conversation so an executor can recover them in a new session.
- Give each step a numbered checkbox with a short title, an observable result, any prerequisites that actually block it, and a way to verify it with an expected outcome. Identify files and interfaces where they help the executor start independently. Use a single step when sufficient.
- Check that the steps cover the agreed requirements and work together in order. Tie the checks to concrete outcomes from the agreed scenarios, including boundaries that can change the result.

## Carry forward progress on revision

- Reset the status of the revised plan to awaiting approval, even for a targeted edit. Use the existing status field when present.
- Match old and revised steps by their intended result. Keep step identifiers where possible and update dependency references. Keep a step checked while its prior verification still establishes the revised result.
- Reopen a step if it needs further verification. Keep the factual record of checks already run and their outcomes, including evidence from steps that were split or removed. Identify which revised checks are still due.

## Hand back the written plan

The invocation authorizes writing the plan. Mark the new or revised version as awaiting approval, using the project's status convention if it has one. After saving, read back `plan.md`. In your final chat response, show its path and reproduce the entire saved file verbatim as Markdown, including the status, links, checkboxes, and any recorded verification. Keep the path and any handoff notes outside the copied plan.

End the turn after presenting the plan. The owner starts implementation manually in a new session and can approve this version and assign the whole plan or a named or numbered step in one explicit `$implement-slice` request there. Keep implementation, ticket creation, backlog updates, and requirements interviews outside the planning handoff.
