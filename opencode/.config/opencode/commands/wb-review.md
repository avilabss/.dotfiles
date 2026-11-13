---
description: Review one Whitebox effort from work-item or MR URLs, read-only
---

Review the Whitebox effort behind these URLs using the `whitebox-review` skill:

$ARGUMENTS

Accept one or more Whitebox work-item or merge-request URLs, mixed freely, and
treat duplicates as one. If there is no usable URL, or an argument is ambiguous,
ask and stop. Don't guess a project or relationship from a bare ID, title or
branch name.

Resolve the complete ReviewBundle the way the skill describes before reviewing.
If the URLs turn out to belong to different efforts, stop and show which URL maps
to which effort.

This is read-only. Don't edit files, change branches or dependencies, or post,
approve, label, assign or otherwise change anything in GitLab. The report stays
in this session.

Report in this order:

1. `Review scope` and `ReviewBundle and readiness`, briefly.
2. Findings under `critical`, `high`, `medium` and `low`, skipping empty levels.
   Each needs the file and line, a plain explanation of the defect and why it
   matters, and how to reproduce it or a concrete failure scenario. Unusable
   setup steps, missing rationale and unreviewable structure count as findings;
   taste does not.
3. `Residual risks and validation gaps`, or `None identified`.

If there are no findings, say so.
