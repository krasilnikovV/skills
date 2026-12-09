---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

Treat the requested feature or change as the subject of a design interview. Inspect the project as needed and limit edits during the interview to glossary and ADR updates called for by `domain-modeling`. Respect the project's document locations.

Before starting the interview, load and follow both `grilling` and `domain-modeling` using the client's skill mechanism, or read their complete `SKILL.md` files and referenced resources directly. Run the grilling interview with domain modeling throughout and wait for the user's answers after each round.

When the user confirms shared understanding, summarize the agreed decisions and stop. Approval of a design decision only settles that decision. Proceed to specification (`to-spec`) or implementation only if the user explicitly requests that step.

## Dependencies

Use one installed version of each skill. `grilling` is upstream at https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grilling. The compatible `domain-modeling` is at `skills/domain-modeling` in https://github.com/krasilnikovV/skills. Determine its revision from the installation source of this `grill-with-docs` (for example the client's installation record or the containing checkout). A sibling `domain-modeling` in that checkout can be used directly.

Inspect the available `domain-modeling` instructions before the interview. If they use sequential ADR numbering, explain that this workflow requires UTC timestamp filenames and offer to replace that installation with the matching adaptation. Replace it only with the user's agreement, avoiding duplicate installed versions.

For any missing or incompatible dependency whose source and revision are known, ask one question covering both permission to download or replace it and the location to save it. After agreement, retrieve that exact revision and load it. If the user declines, retrieval fails, or the skill cannot be used, stop before the interview, explain why, and provide the exact-revision skill link for manual installation. For `domain-modeling`, construct the link as `https://github.com/krasilnikovV/skills/tree/<revision>/skills/domain-modeling`.

If the revision of a manually copied `grill-with-docs` cannot be determined, stop before the interview and ask the user to install the matching `domain-modeling` using https://github.com/krasilnikovV/skills#installation. Do not guess a revision.
