# Skills

A collection of AI agent skills for turning feature ideas into agreed plans, implementing and reviewing changes, and keeping project docs and backlogs current.

## Installation

You need Codex, Git, and a shell such as Bash or Zsh. Run the commands from the root of the project where you want to use the skills. Start with an empty `.agents/skills` directory or let the commands create it.

The example uses `HEAD`, the default branch tip of the fresh clone. To install a specific revision, replace `HEAD` in the block with that commit ID.

```sh
(
  set -e
  skills_revision=HEAD
  mkdir -p .agents/skills
  skills_existing=$(ls -A .agents/skills)
  if [ -n "$skills_existing" ]; then
    printf '%s\n' 'Use an empty .agents/skills directory.' >&2
    exit 1
  fi

  skills_checkout=$(mktemp -d "${TMPDIR:-/tmp}/agent-skills.XXXXXX")
  git clone https://github.com/krasilnikovV/skills.git "$skills_checkout"
  git -C "$skills_checkout" checkout --detach "$skills_revision"
  cp -R "$skills_checkout/skills/." .agents/skills/
  git -C "$skills_checkout" rev-parse HEAD
)
```

Save the commit ID printed on the last line. Each skill looks for its bundled dependencies in neighboring directories. For another Agent Skills client, use its skill directory and keep the full bundle together. Codex is the primary client for this collection. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### Repair or update the installation

If a bundled dependency or resource is missing or unreadable, move the current installation aside and repeat the steps above with the saved commit ID. To update, pick a newer commit and install the full bundle into a clean destination. Skills resolve their bundled dependencies from the installed files.

## Quick start

Open Codex in the project where you installed the bundle. If the skill is missing from the picker, restart Codex. Send this prompt in a project where you want to add CSV export.

```text
$grill-with-docs I want to add CSV export. Help me agree on what the first version should do.
```

The agent checks the relevant code and docs and asks questions to agree on scope, behavior, and examples you can verify.

## Choose a skill

| I want to… | Skill | What to expect |
| --- | --- | --- |
| Clarify a feature or a project's first release | [`$grill-with-docs`](skills/grill-with-docs/SKILL.md) | An interview that records agreed terms and architecture decisions as they come up. |
| Choose a technical approach or check feasibility | [`$design`](skills/design/SKILL.md) | A design to approve in chat, with a separate decision about saving it. |
| Plan an agreed change | [`$create-plan`](skills/create-plan/SKILL.md) | A new or revised `plan.md` with expected results and checks for each step, ready for approval. |
| Implement an approved plan or an agreed change | [`$implement-slice`](skills/implement-slice/SKILL.md) | The assigned work, with verification results. You can assign one step and ask for test-driven development. |
| Review working changes or a commit | [`$verify-change`](skills/verify-change/SKILL.md) | An independent review report. When the destination is clear, the agent also saves the report beside the spec or design. |
| Update project docs from decisions made in chat | [`$update-project-docs`](skills/update-project-docs/SKILL.md) | Proposed edits that the agent applies once you explicitly select them. |
| Save deferred work or decide what to tackle next | [`$refine-backlog`](skills/refine-backlog/SKILL.md) | A backlog update, a recommendation, or a review, depending on what you ask for. |

The bundle also includes skills for [stress-testing ideas](skills/grilling/SKILL.md), [recording domain terms and decisions](skills/domain-modeling/SKILL.md), and [test-driven development](skills/tdd/SKILL.md). The backlog skill uses [save-deferred-work](skills/save-deferred-work/SKILL.md), [recommend-backlog-item](skills/recommend-backlog-item/SKILL.md), and [review-backlog](skills/review-backlog/SKILL.md).

## Maintaining upstream skills

Each copied or adapted skill has an `UPSTREAM.md` that links to its source directory at the commit this bundle uses. Compare the full directories before adopting an update, including resources, metadata, and license files. Check the affected workflows and any new dependencies. For `grill-with-docs`, check the interview and UTC naming for architecture decision records. When adopting a new base commit, update the skill files and the `UPSTREAM.md` link together.

## License

This project is released under the [MIT License](LICENSE).

The copied and adapted skills carry their own MIT license files. [`domain-modeling`](skills/domain-modeling/LICENSE) · [`grill-with-docs`](skills/grill-with-docs/LICENSE) · [`grilling`](skills/grilling/LICENSE) · [`tdd`](skills/tdd/LICENSE)
