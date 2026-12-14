---
name: tdd
description: Develop behavior test-first through an agreed interface, observing the expected failure before implementation and a pass afterward.
---

# Test-Driven Development

Work in small cycles in the current implementation context. Use the project's domain vocabulary and respect decisions that govern the affected code.

## Choose what to observe

A seam is an interface where a caller can observe behavior. Choose a seam that exercises the agreed outcome. The approved plan, spec, or assignment can establish the seam and the expected behavior. Ask the owner before choosing an interface or behavior that materially changes the contract or scope.

Use the interface of the unit or system under test. Prefer checks that survive a behavior-preserving refactor. Use [tests.md](tests.md) when choosing assertions and [mocking.md](mocking.md) when you need to replace an external dependency. Keep the real collaborators involved where their interaction is part of the check.

## Run one cycle at a time

1. Pick one behavior and write a focused test. Take the expected result from an independent source such as the spec, contract, or agreed worked example. For a filtered export, assert the specific expected rows from the example. Deriving expected rows with the same filter as production code can hide the defect.
2. Run the test before changing the implementation. Read the failure and confirm it shows the missing behavior or reproduces the defect. Fix setup or fixture errors and rerun. If it already passes, investigate whether the test misses the defect or the existing code already provides the behavior. Preserve existing work and report what you actually observe.
3. Make the smallest in-scope change that satisfies the behavior. Run the same check with the same expectation and confirm it passes. Record the command and observed result on each side of the change.
4. Repeat for the next behavior. Close material gaps and rerun the affected checks under the calling workflow.

For a behavior-preserving refactor, establish a passing check of the existing behavior first, then run that same check after the change. Keep cleanup within the assignment and preserve independent review for a separate owner request.
