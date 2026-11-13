---
description: Start or continue a Whitebox ticket across core and plugins
---

Use the `whitebox-development` skill to start or continue this Whitebox ticket.

Arguments: the ticket link, the branch name to use in core and every plugin
touched, and optional context.

$ARGUMENTS

Restate the ticket link and branch name. If either is missing or ambiguous, ask.
Check that the local worktrees and dependency setup are usable before changing
code.

Take the ticket through to draft MRs: once the final review says it is ready,
push the branches and open the MRs as drafts, following the skill's publication
order. Merging, marking MRs ready, releases, ticket closure and CI retries stay
with me.
