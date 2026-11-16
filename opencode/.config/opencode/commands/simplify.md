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

Also look for substantial logic we wrote ourselves that an actively maintained
library already does. For each candidate, name the library, show that it is
maintained (recent releases, open issues being handled) and licensed for this
project, and say what code it would replace and what the switch would cost. Never
swap one in on your own; that is always a decision for me.

Apply the simplifications that clearly keep behaviour the same, rerun the checks
and list what you changed. For anything bigger or debatable, describe it and wait
for my answer. Keep safety checks, useful tests and unrelated work. The goal is
easier to understand, not fewer lines.
