---
name: to-tickets-draft
description: Draft and revise numbered implementation tickets from an agreed specification for review in chat.
---

# To tickets draft

Prepare a ticket draft from an agreed specification. This invocation is read-only: return the draft in chat and stop, without requesting approval or writing files or tracker records. Revise the draft in chat when the user supplies feedback. Approval, independent review, and publishing are separate steps.

## Resolve inputs

Read the explicitly supplied specification, or use the agreed specification when it is unambiguous in the current conversation. Read the design linked from the specification and any design explicitly supplied by the user. An explicit reference to an agreed specification is sufficient in a new session; do not require the prior conversation as proof of agreement.

If the agreed specification is absent or ambiguous, or a required document is inaccessible, ask one question identifying the missing choice or document and wait. If materials disagree in a way that changes ticket scope or acceptance, identify the specific conflict and wait for clarification. The agreed specification defines requirements; do not resolve a material conflict by guessing.

## Apply the dependency

Read `../to-tickets/SKILL.md` relative to the directory containing this `SKILL.md`; resolve its resource paths relative to the dependency's directory. Apply its context gathering, relevant codebase exploration, vertical slicing and blocking-edge rules, including referenced resources needed for those steps. Execute those steps directly; do not invoke its full workflow. This skill's inputs, output format, read-only boundary, and independently verifiable ticket requirement govern where they differ. Do not execute dependency steps for user approval or publishing, or require tracker setup for drafting.

The sibling directory is part of this installed bundle. Do not use the client's skill catalog or another installation, fetch dependencies, or compare revisions at runtime. If `to-tickets` or a required resource is missing or unreadable, name it, stop before applying it, and direct the user to restore the complete bundle from the same chosen commit using https://github.com/krasilnikovV/skills#installation. After restoration, the user can invoke this skill again.

## Draft and revise

Prefer small end-to-end slices. A migration or preparatory refactor may be a separate ticket when its result is independently verifiable and either enables a later ticket or is useful to verify on its own. Every ticket must be verifiable after its blockers are complete, including technical and refactoring tickets.

In the chat, give each ticket a unique number and title, its goal, a link to the specification, scope, blockers by number (or none), acceptance criteria, and a verification method. Number in dependency order: each blocker must exist and precede the ticket it blocks. Include only genuine prerequisites, not ordering alone. Check that the draft covers the agreed scope and that each ticket can be accepted independently after its blockers.

Keep numbers for targeted edits, such as a clarified criterion or verification method. If splitting, merging, or changing dependencies alters the structure, show the complete revised draft, identify old and new numbers for changed tickets, and update all blocker references consistently.
