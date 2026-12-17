# Skills

A collection of AI agent skills for turning feature ideas into agreed plans, implementing and reviewing changes, and keeping project docs and backlogs current.

## Available skills

### Requirements and design

| Skill | When to use it |
| --- | --- |
| [`grill-with-docs`](skills/grill-with-docs/README.md) | Agree on feature or first-release scope and behavior through an interview. |
| [`grilling`](skills/grilling/README.md) | Stress-test an idea or plan in rounds of questions. |
| [`domain-modeling`](skills/domain-modeling/README.md) | Agree on project terms and record the rationale for architecture decisions. |
| [`design`](skills/design/README.md) | Compare technical approaches or check feasibility before choosing a design. |

### Planning, implementation, and review

| Skill | When to use it |
| --- | --- |
| [`create-plan`](skills/create-plan/README.md) | Write or revise a plan with observable results and checks for each step. |
| [`implement-slice`](skills/implement-slice/README.md) | Implement and verify the whole plan, one step, or a specific agreed change. |
| [`tdd`](skills/tdd/README.md) | Observe an expected test failure, then verify the fix through the same interface. |
| [`verify-change`](skills/verify-change/README.md) | Get an independent review of uncommitted changes or one commit. |

### Project docs and backlog

| Skill | When to use it |
| --- | --- |
| [`update-project-docs`](skills/update-project-docs/README.md) | Propose lasting documentation updates and apply the edits you select. |
| [`refine-backlog`](skills/refine-backlog/README.md) | Save deferred work, choose what to discuss next, or review the backlog. |

`refine-backlog` uses [`save-deferred-work`](skills/save-deferred-work/README.md),
[`recommend-backlog-item`](skills/recommend-backlog-item/README.md), and
[`review-backlog`](skills/review-backlog/README.md) for those tasks.

## Installation

You need an Agent Skills client, Git, and a shell such as Bash or Zsh. Run
the commands from your project root and set `skills_destination` to an
empty skill directory that your client reads. The example uses
`.agents/skills`. Let the commands create the directory if needed.

The example uses `HEAD`, the default branch tip of the fresh clone. To
install a specific revision, set `skills_revision` to that commit ID.

```sh
(
  set -e
  skills_revision=HEAD
  skills_destination=.agents/skills
  mkdir -p "$skills_destination"
  skills_existing=$(ls -A "$skills_destination")
  if [ -n "$skills_existing" ]; then
    printf 'Use an empty skill directory at %s.\n' "$skills_destination" >&2
    exit 1
  fi

  skills_checkout=$(mktemp -d "${TMPDIR:-/tmp}/agent-skills.XXXXXX")
  git clone https://github.com/krasilnikovV/skills.git "$skills_checkout"
  git -C "$skills_checkout" checkout --detach "$skills_revision"
  cp -R "$skills_checkout/skills/." "$skills_destination/"
  git -C "$skills_checkout" rev-parse HEAD
)
```

Save the commit ID printed on the last line. Keep the full bundle together
because skills look for their dependencies in neighboring directories.
Installation and usage are checked primarily in Codex.
[Agent Skills format](https://agentskills.io/specification)

### Repair or update the installation

If a bundled dependency or resource is missing or unreadable, move the current installation aside and repeat the steps above with the saved commit ID. To update, pick a newer commit and install the full bundle into a clean destination. Skills resolve their bundled dependencies from the installed files.

## Usage and examples

Open your agent client in the project where you installed the bundle.
If the skill is missing, refresh the skill list or restart the client.
Select the skill using your client's controls where needed, then describe
the task in a chat message.

```text
Use the grill-with-docs skill to work out the first version of CSV export.
Help me agree on which orders it should include and what an empty export
should look like.
```

The agent checks the relevant code and docs and asks questions to agree on scope, behavior, and examples you can verify.

## Maintaining upstream skills

Each copied or adapted skill has an `UPSTREAM.md` that links to its source directory at the commit this bundle uses. Compare the full directories before adopting an update, including resources, metadata, and license files. Check the affected workflows and any new dependencies. For `grill-with-docs`, check the interview and UTC naming for architecture decision records. When adopting a new base commit, update the skill files and the `UPSTREAM.md` link together.

## License

This project is released under the [MIT License](LICENSE).

The copied and adapted skills carry their own MIT license files. [`domain-modeling`](skills/domain-modeling/LICENSE) · [`grill-with-docs`](skills/grill-with-docs/LICENSE) · [`grilling`](skills/grilling/LICENSE) · [`tdd`](skills/tdd/LICENSE)
