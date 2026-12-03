---
description: Audit a repository or module for what will cost us to maintain
agent: dev
model: claude-agent/fable#high
---

Load the `code-audit` skill and audit this repository. Scope or focus, if given:

$ARGUMENTS

With no scope, audit the whole repository, choosing areas by risk. Report only;
don't change files unless I asked for fixes above.
