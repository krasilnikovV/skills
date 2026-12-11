---
name: update-project-docs
description: Propose lasting project documentation updates from decisions made in this conversation and apply the edits you select.
disable-model-invocation: true
---

# Update project docs

An explicit invocation starts a read-only proposal turn. Apply proposals only on a separate, explicit instruction to write them after the user has seen the changes.

## Propose edits

1. Use decisions accepted in this conversation. After feature acceptance, capture the accepted behavior in the lasting contract that governs it. Keep unresolved questions in the conversation, with one exception for useful open questions in the product description. Label those explicitly as open.
2. Read the project instructions, follow their document map and links, and read the relevant sections. If there is no map, inspect the project layout and candidate documents. Use the existing authoritative home when clear. If several plausible homes remain, ask the user to choose. If no suitable document exists, propose a path that fits project conventions and give the full proposed contents. Use one authoritative home per decision. Where another document needs the same rule, use a link unless the reader needs the rule in place.
3. Target product descriptions, architecture, coding standards, agent instructions such as `AGENTS.md`, and other lasting guides and contracts. Honor any target restriction from the user. Use an existing README as a product description only if it already explains the product's purpose or scope. A README with only setup or usage instructions requires an explicit request to edit that file, even when it is the project's only document. Consult related ADRs, glossary entries, backlog items, specifications, and plans as context for the edit. Their maintenance belongs to the project steps that own them.
4. Check each proposed change against relevant documents and known facts. For a claim about current behavior, inspect the relevant code or tests if the facts are missing. Report material discrepancies alongside the affected proposal, with the disputed claim and its sources. Preserve the existing contract where a change depends on an unresolved choice about intended behavior, and ask the user to make that choice. Phrase an approved design awaiting implementation as intended behavior and state its status wherever you describe it. Link to the relevant ADR for the rationale and alternatives when one exists.
5. Show numbered proposals in the conversation. For each, give the project-relative path, section or insertion point (or say the file is new), the exact text to add or replace or a short diff, and the decision in the conversation that supports it. End the proposal turn with the files untouched so the user can choose specific items.

## Apply selected edits

1. Identify the proposals authorized by the user's explicit instruction. A file or section name is enough if it identifies the selection. Ask if the selection is ambiguous.
2. Immediately before editing, reread the affected sections and any context that determines the meaning of the selected edits. Check that proposed new paths are still free. If the latest state changes a proposal's meaning or requires a materially different edit, explain what changed and show the exact proposed text or diff against the current document. Set that item aside until the user approves the revised proposal. If the change is already present, report it as already present.
3. Apply the remaining authorized edits to the latest text, preserving unrelated content. Verify what was written and report the updated documents and proposals applied, along with any selected items that still need a decision or could not be applied.

Keep the workflow limited to these documentation edits. Leave implementation, acceptance, other development steps, and Git write or publish actions to their own requests.
