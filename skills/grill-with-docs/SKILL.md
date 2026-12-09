---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

Treat the requested feature or change as the subject of a design interview. Inspect the project as needed and limit edits during the interview to glossary and ADR updates called for by `domain-modeling`. Respect the project's document locations.

Before starting the interview, read and follow the complete `SKILL.md` files for both dependencies and their referenced resources. Run the grilling interview with domain modeling throughout and wait for the user's answers after each round.

When the user confirms shared understanding, summarize the agreed decisions and stop. Approval of a design decision only settles that decision. Proceed to specification (`to-spec`) or implementation only if the user explicitly requests that step.

## Dependencies

Resolve dependencies relative to the directory containing this `SKILL.md`: read `../grilling/SKILL.md` and `../domain-modeling/SKILL.md`, and resolve their resource paths relative to their own directories. These sibling directories are the installed bundle. Do not use the client's skill catalog or another installation, fetch dependencies, or compare revisions at runtime.

If either dependency or a required resource is missing or unreadable, name it, stop before the interview, and direct the user to restore the complete bundle from the same chosen commit using https://github.com/krasilnikovV/skills#installation. After restoration, the user can invoke this skill again.
