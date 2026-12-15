# Skills

A collection of skills for my own work with AI agents.

## Installation

Install the complete bundle from one chosen commit. Keep all skill directories together as siblings in a client skill directory; the calling skills read dependencies from these siblings, even when a skill with the same name is installed elsewhere. Do not mix directories from different revisions.

For example, for a project-scoped Codex installation, choose a commit and use an empty `.agents/skills` directory in the project where the skills will be used. From the project root:

```sh
git clone https://github.com/krasilnikovV/skills.git /tmp/my-skills-checkout
git -C /tmp/my-skills-checkout checkout --detach <chosen-commit>
mkdir -p .agents/skills
cp -R /tmp/my-skills-checkout/skills/. .agents/skills/
```

Replace `<chosen-commit>` with the chosen commit ID. Use a fresh checkout path and an empty destination so existing installations are not overwritten or mixed with the bundle. Other Agent Skills clients can use their own skill directory, provided the complete directories remain siblings. Restart the client or refresh its skill list. Record the chosen commit or keep the checkout for later recovery.

To restore a missing or unreadable dependency, reinstall the **whole** bundle from that same commit into a clean destination using the steps above. If you select a newer commit, replace the whole bundle together. Dependency resolution during a skill invocation needs no network or revision check.

Invoke `$grill-with-docs` to conduct an interview using the bundled `grilling` and adapted `domain-modeling`; the user chooses when to run `to-spec` afterward.

Invoke `$design` to choose a technical approach for an agreed feature, a new project, a refactor, or a migration. You can also use it to scope and run a feasibility check. Approve the design in chat, then tell the agent whether to save it at the proposed path.

Invoke `$create-plan export-csv` to write a `plan.md` for the agreed scope and approach. The agent saves the plan for your approval. To revise it after work starts, invoke `$create-plan` with the plan path and what changed.

Invoke `$implement-slice export-csv` to carry out the feature's approved plan, or specify a step or an agreed change to limit the assignment. You can approve the written plan and assign work in one request, for example `$implement-slice I approve the current export-csv plan. Implement step 1.` Add “use TDD” to work test-first with the bundled `tdd` skill. The agent runs focused checks where possible, marks each plan step after its agreed checks pass, and runs the project's regression suite before handing back the work.

Invoke `$verify-change` to review staged, unstaged, and new files in the main Git repository. Add a commit, for example `$verify-change abc1234`, to review that commit. The reviewer returns a Markdown report and saves a copy alongside the feature's specification and design.

Invoke `$update-project-docs` in the conversation where you made decisions to propose updates to lasting project documents. Then tell it which proposals to apply.

Invoke `$refine-backlog` and describe what you want done. For example, “Save the work we agreed to defer and suggest what to take next” records the deferred work and recommends one item from the updated backlog. You can also ask for a review of part of the backlog or request specific edits. The skill loads the relevant instructions from the bundled `save-deferred-work`, `recommend-backlog-item`, and `review-backlog` directories.

## Maintaining upstream skills

Each copied or adapted external skill has an `UPSTREAM.md` linking directly to the source directory at the commit underlying the current version. When considering an update, compare that directory with the candidate revision, including resources, metadata and supplied license files. Check the candidate on the affected working scenarios, including the interview and UTC ADR naming for `grill-with-docs`. Review the changes before adopting them; update the full skill and its `UPSTREAM.md` link together when changing its base commit. If a candidate is reviewed but not adopted, keep the existing link. Check the full dependency closure whenever dependencies change.
