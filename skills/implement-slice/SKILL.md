---
name: implement-slice
description: Implement and verify an owner-assigned plan, plan step, or agreed change. Invoke explicitly to start implementation.
disable-model-invocation: true
---

# Implement Slice

Start on the owner's explicit invocation. Use their request to set the scope.

## Recover the assignment

- Follow the project's instructions and tracker conventions to find the plan, specification, design, and other relevant decisions. Use the approved version. The owner can approve an identifiable written version and assign work in the same invocation, including in a new session. If the plan is awaiting approval, confirm that the owner approved this version before implementing it and record that approval in its status. A feature name with one unambiguous approved plan assigns the whole plan. A numbered or named step or concrete change limits the assignment to that work.
- For an agreed change without a plan, derive the expected outcome and how to verify it from the request and its context. That context might be a spec, an approved approach, a reproduction, or an accepted review finding. Keep progress in the final report. Preserve those source documents unless the assignment explicitly includes updating them.
- Inspect the relevant code, tests, and existing staged, unstaged, and untracked changes before editing. Carry forward valid work already in progress and preserve other people's changes.
- Resolve questions from the evidence first. If several approved plans fit, list their paths and ask which to use before editing, even if they contain the same steps. For a conflict or material uncertainty about scope, behavior, the verification interface, or criteria, show the requirement, what the code or test does, and the decision needed before affected edits. If a necessary earlier step for a narrow assignment is still open, identify it and wait for the owner to expand the scope before taking it on.

## Implement in dependency order

Use completed steps as context. For each remaining assigned step in plan order, make that step's changes, run its checks, then record the observed result. Start edits for the next step after that cycle, even when both steps touch the same file. Keep blocked steps open and defer their dependents. Continue with assigned independent steps whose prerequisites are ready.

When a new fact emerges, continue if you can meet the approved steps and checks. If it requires changing steps, dependencies, or verification, explain the fact and the affected work. Suggest a concrete `$create-plan` call in the same conversation with the plan path and what needs revisiting. Leave the revision to that explicit request.

When the plan or observed behavior conflicts with the spec, architecture, an ADR, or other governing documentation, cite the requirement and the discrepancy. Follow any exception the owner explicitly agreed to. For an unresolved conflict, propose a separate task to resolve it through the full workflow starting with a grilling interview. Keep the affected step open if the conflict blocks its agreed verification.

Follow the owner's testing mode. When they leave the choice to you, consider TDD if the expected behavior is settled and you can run a reproducible check before changing the implementation. Check the starting state first so a change already present in the working tree is verified as it stands.

When using TDD, read [tdd](../tdd/SKILL.md) before the first cycle and follow it in the current context. Resolve it from this skill's directory and resolve its resources from the bundled `tdd` directory. If a required file is missing or unreadable, name it, point to the [bundle restoration instructions](https://github.com/krasilnikovV/skills#installation), and stop before the dependent work. Use the installed siblings and their resources without a network lookup, revision check, or substitute installation.

## Verify and record

1. Run the agreed checks through the agreed interface. Use the smallest set that verifies the current step when the project supports targeted runs. Run any broader check required by the step's criteria. After the first implementation run, compare the affected behavior with existing tests. Fill material gaps and rerun the affected checks.
   - Use unit checks through the unit's callable interface for distinct outcomes, including boundaries and errors that change the result. Use branch coverage, when available, to find missed outcomes.
   - Use integration tests for significant interactions and end-to-end tests for critical user scenarios. Give tests at the same level distinct purposes. Parameterize cases of the same rule when it makes the checks clearer.
   - Ask the owner before removing a check, weakening an assertion, or changing an expected result to make a check pass.
2. Record the checks actually run and their observed outcomes alongside the step for later revisions. After you observe all agreed checks pass for the step, edit its checkbox in place. Keep this progress update separate from the implementation patch and the test run. Preserve the step text and criteria. Leave the checkbox open if a check failed or was skipped.
3. Before handing back the assignment, check whether you already have a full applicable regression result for the final code, tests, and test environment.
   - If you have it, use it in the report. Skip the regression command during final verification, including after updating plan checkboxes or notes.
   - Otherwise, run the project's full applicable regression suite now.
   - If the suite fails or cannot run, report that outcome separately from the step checks. Reopen any assigned step whose agreed verification the result invalidates.
4. Report the changes and verified steps, the commands or other checks actually run and their observed results, and what remains open. For TDD, include the before-and-after evidence and name the failure observed before the fix. Identify blockers, why checks or dependent steps were skipped, and decisions needed from the owner. For verbose runs, save the output to a temporary log, preserve the command's exit status, and inspect and report the summary and relevant failures.

Finish with your implementation and checks. Leave independent review, acceptance, branch creation, commit, push, opening a pull request, and deployment to separate owner requests.
