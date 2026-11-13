---
description: Write a short note for continuing in a fresh session
agent: dev
---

Write one handoff note for a fresh session. Focus, if given:

$ARGUMENTS

Save it as `~/.local/state/opencode/handoffs/YYYY-MM-DD-<short-name>.md`, using
lowercase letters, digits and hyphens. Never overwrite: if the name is taken, add
`-2`, `-3` and so on. Don't list the directory or touch other notes.

Include only what the next session needs:

- the goal and where things stand;
- decisions made and decisions still open;
- what was verified and what wasn't;
- the next step;
- the paths, branches, commits, tickets and MRs to pick up from, by reference
  rather than copied in.

Leave out credentials, tokens and personal or customer data. Write nothing else,
then tell me the note's full path.
