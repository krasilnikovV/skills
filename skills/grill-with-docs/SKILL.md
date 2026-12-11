---
name: grill-with-docs
description: Interview the owner to agree on feature scope or the first release of a new project, recording terms and ADRs as decisions are made.
disable-model-invocation: true
---

Before the first round, load the dependencies below. Choose the interview path based on the user's goal.

## Existing feature

1. Establish current behavior using the relevant code, tests, and documentation. If sources disagree, show the documented or expected behavior and the observed behavior, citing the evidence. Ask the owner only for choices the evidence cannot settle.
2. Settle scope before detailing independent capabilities. Propose the nearest independently useful outcome, explain its value, and name the capabilities that can wait. After the owner chooses, limit the interview to that scope and retain a name and purpose for each deferred capability in the conversation. Keep a single useful outcome whole even when implementation will take several steps.
3. Agree on the goal, observable rules, and constraints that affect behavior. Work through a typical case and an edge case with concrete inputs and expected results. Leave implementation choices to later technical discussion.

## New project

1. Establish who does the work, how they do it today, where they struggle, and what observable result would show an improvement. Ask for a concrete example when it would help establish the problem. Ask the owner whether to proceed and capture that decision and any open questions in the conversation.
2. On the owner's explicit request to continue to the first release, use the agreed problem and decision from the same conversation. Walk through one scenario from input to result. Use a typical case and an edge case to agree on expected results and clarify the rules and terms that affect the scenario. Apply the same scope decision as for a feature if independent capabilities emerge.

## Run the rounds

Use the `grilling` rounds and wait for the owner's answers after each round. The chosen scope bounds the design tree. Agreement on an individual decision settles that question. If a decision still affects behavior in scope, ask the owner to resolve it or change the scope. Treat a general confirmation received at this point as agreement on the settled decisions and ask again about the remaining choices. Ask for overall confirmation once all decisions needed by the current stage are settled. Carry open questions outside the agreed scope into the summary.

Use `domain-modeling` throughout. Record each agreed term as it settles. When a decision meets the ADR criteria, check existing ADRs and discuss the alternatives with the owner. Once the owner explicitly chooses, record the decision and its rationale without asking for separate approval to write it. Follow the project's document locations and existing formats, with the bundled formats as defaults.

## Close the interview

After the owner confirms the overall understanding, end with a self-contained summary in the closing reply. Repeat the agreed scope, rules, and examples with their expected results in that reply even if the owner just confirmed a full draft.

- **Existing feature.** Summarize the goal, agreed scope, deferred capabilities with names and purposes, observable rules, and checkable examples with expected results. Give `to-spec` enough context to use in the same conversation.
- **New project.** Summarize the user's problem, the decision on whether to proceed, and open questions. After the first-release interview, also include release scope, observable rules, examples with expected results, and deferred capabilities with names and purposes.

Limit interview edits to glossary and ADR records. Treat overall confirmation as permission only to close the interview. After the closing reply, wait for a separate, explicit request from the owner before starting any next step. Use the agreed summary if the owner makes that request in the same conversation.

## Dependencies

Resolve dependencies relative to the directory containing this `SKILL.md`. Read the complete `../grilling/SKILL.md` and `../domain-modeling/SKILL.md`, including their referenced local resources, and resolve resource paths relative to their own directories. These sibling directories are the installed bundle. Do not use the client's skill catalog or another installation, fetch dependencies, or compare revisions at runtime.

If either dependency or a required resource is missing or unreadable, name it, stop before the interview, and direct the user to restore the complete bundle from the same chosen commit using https://github.com/krasilnikovV/skills#installation. After restoration, the user can invoke this skill again.
