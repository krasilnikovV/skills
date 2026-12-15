---
name: verify-change
description: Independently review uncommitted changes or one commit in the main Git repository. Invoke explicitly to get a review report.
disable-model-invocation: true
---

# Verify Change

Start on the owner's explicit invocation. Review the selected change and stop at
the report. The owner chooses any fixes and accepts the change separately.

## Select the change

Locate the main Git root using the project instructions and Git. Keep any
separate private repository outside the review scope. Use its documents as
context when the project points there.

- **Working changes.** From the main root, use `git status --porcelain=v1
  --untracked-files=all`, `git diff --cached`, and `git diff` to inventory
  staged changes, unstaged changes, and new non-ignored files. Read the new
  files as part of the change. For paths changed in both the index and working
  tree, inspect both versions and identify which one supports each finding.
  If the main scope is empty, say so and stop.
- **One commit.** Resolve the commit to its object ID and inspect its parents.
  If a merge has no specified comparison parent, show the available parents
  and ask the owner to choose before reviewing the diff. Compare the commit
  with its chosen parent, or with the empty tree for a root commit. Read
  relevant code, contracts, and tests from the selected revision, for example
  with `git show <commit>:<path>`. For code and test locations, use a
  revision-pinned link or a reference such as `<commit>:<path>:<line>`.
  Leave the owner's checkout and index intact.

## Review the change

Follow project instructions and task context to find applicable specs, designs,
contracts, conventions, ADRs, and any implementation report. Use the available
requirements and evidence when a spec is absent. If sources materially
disagree, cite both requirements and the observed behavior, ask the owner
which expectation applies, and continue the checks independent of that choice.
Mark findings that depend on an unresolved answer as risks and include the
question for the owner in the report.

Read the affected code, its callers, and related tests. Check behavior against
the requirements, including applicable boundaries, failure paths, regressions,
and whether the tests would catch a violation. Evaluate maintainability,
project conventions, architecture, existing contracts, and security in the
affected paths. Check resource use and latency where the change can affect them.

Proceed to the report when inspection and existing evidence settle the findings.
Otherwise run the smallest available check whose outcome can change a finding.
For a historical commit, run checks in an isolated copy of that revision.
If the check cannot run there, report the limitation.
For uncommitted changes, identify which version the command exercised if the
index and working tree differ. Use the implementation report as attributed
evidence. Run the full suite only if needed for a specific finding.

## Report and save

Write a Markdown report with the reviewed scope and findings ordered by
severity. For each finding give its type, severity, observed issue or risk
condition, consequence, and a way to verify it. Cite a file and line or document
section when available. For a mismatch cite the implementation and requirement.
Say explicitly when there are no findings and describe what you covered.

- **Type.** Use **defect** for an established violation, **risk** for a
  concrete condition that could cause a violation with uncertainty remaining,
  or **optional improvement** for an opportunity without an established violation.
- **Severity.** Use **critical** for a serious consequence that needs
  attention before acceptance, such as exposing data the user cannot access.
  Use **important** for a material violation or regression with a concrete
  consequence. Use **low** for a limited consequence or optional improvement.

Record your check commands, versions, and observed outcomes, applicable checks
reported by the implementer, and gaps in coverage. State when you made no
test runs.

Resolve the report directory using the project's rules for `spec.md` and
`design.md` and the feature that matches the change. If the location is clear,
save the report as a new `YYYYMMDDTHHMMSSZ-review.md` file using UTC
(`date -u +%Y%m%dT%H%M%SZ`). Use exclusive creation and choose a fresh
timestamp if a report already exists. If you include the report path, put it
in the Markdown before saving. Read back the file and use its exact contents
as the entire final chat response.
If the directory is ambiguous, show the full report first, then ask for the
directory before writing. When the owner supplies it, save the same report.
