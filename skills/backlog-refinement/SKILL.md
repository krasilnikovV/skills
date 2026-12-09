---
name: backlog-refinement
description: Recommend the next feature or update an ordered product backlog.
disable-model-invocation: true
---

# Backlog refinement

Use the source specified by the user. Otherwise, follow the project’s backlog instructions, reading any configuration file they reference for the source. If the project has no backlog instructions, use `docs/backlog.md` relative to the project root.

For a tracker, use the order of the specified list or view. If the source, membership, or order is unclear, ask the user before recommending. Use section names to narrow the scope only when the user or project instructions specify them.

If the source is inaccessible, say what could not be read and, as needed, ask for access or the ordered list. When using a supplied list, identify material statuses and dependencies that could not be checked.

## Recommend a feature

Treat a recommendation request as read-only. Check entries in order until the first clearly ready for refinement, consulting linked specifications, tickets, and code as needed. Skip completed work, work already underway, and features with explicit blockers. An open PR alone does not establish acceptance.

Ready for refinement means the check found no clear obstacle to starting a discussion of requirements and scope. Open design questions, including the report format or storage choice, can be resolved during refinement. A prerequisite decision about whether storing user data is permissible can block starting if it determines whether the feature is worth pursuing at all.

If the user names a feature, assess it first. Say whether refinement can start, then check whether a suitable item ranks above it. If the named feature is ready, recommend it and identify any suitable higher item so the user can weigh the priority. If it is blocked, recommend the first suitable item in the overall order.

Recommend one item with a link and why it is suitable. Account for every higher item: explain why it was skipped, or identify it as suitable when recommending the user's named feature. If a material condition on a higher item cannot be verified, continue looking for a clearly suitable item; state the condition and which answer would change the recommendation. If no item is clearly suitable, explain the obstacles and ask a question; if the nearest blocker is known, name the feature to revisit once it is removed. Leave the choice to the user.

## Update a backlog

On a separate request to update the backlog, check duplicates, stale or completed entries, order, and dependencies within the requested scope. Apply the changes the user asked to make; report changes requested as proposals separately in the conversation. Preserve the user's control over priorities and content.
