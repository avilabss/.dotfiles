---
description: Simplify the current change without changing what it does
agent: dev
---

Look at the current change for things that make it harder to read or maintain
than it needs to be. Scope, if given:

$ARGUMENTS

With no scope, use the uncommitted work, or the current branch against its base.
Look for abstractions or options nothing uses, duplicated code or docs, dead
scaffolding, tests that pin implementation details, and explanations longer than
the thing they explain.

Apply the simplifications that clearly keep behaviour the same, rerun the checks
and list what you changed. For anything bigger or debatable, describe it and wait
for my answer. Keep safety checks, useful tests and unrelated work. The goal is
easier to understand, not fewer lines.
