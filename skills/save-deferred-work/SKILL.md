---
name: save-deferred-work
description: Record agreed deferred work and resolve semantic matches across the selected backlog.
---

Use the backlog source resolved by `refine-backlog`.

1. Identify each piece of future work the owner explicitly agreed to defer. Capture a title, purpose, and any agreed constraints that distinguish it from related work.
2. Check for semantic matches across the entire selected backlog, including all member files or all entries in the selected tracker view. If inaccessible entries could hide a match, report what you could not check and wait for access before writing the affected item.
3. For each deferred item, decide by the outcome and constraints.
   - Same meaning. Return the existing entry's link without editing it.
   - Same outcome with a compatible clarification. Add the clarification to the existing entry and preserve its earlier requirements.
   - Independently useful outcome. Create a separate entry.
   - Conflicting requirements or an ambiguous match that changes the edit. Explain the difference, cite the existing entry, and ask the owner to decide before editing that item.

For example, adding a period selector to re-fetch statements through the same API can clarify the API import. A stand-alone manual CSV import is a separate outcome. A requirement to start that same API import manually conflicts with an existing automatic-only requirement.

For new entries, follow the owner's placement instructions and project rules. When exactly one list fits and placement is unspecified, append to that list and preserve the order of existing items. If several destinations fit and the choice affects priority or visibility, ask where to write.

When the owner confirms creation of a local Markdown backlog file, look in the project instructions and linked documents for an explicit local backlog template. Use it when specified, otherwise read and follow [BACKLOG-FORMAT.md](BACKLOG-FORMAT.md). Preserve the structure and placement rules of existing sources. For tracker writes use the selected tracker's fields and formatting.

Compare later items with entries already saved during the request. Report each entry created, updated, or found with its tracker URL or a Markdown link to the heading or line. If a decision is needed, identify the pending items so the owner can resume from that point.
