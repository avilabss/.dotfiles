---
name: code-audit
description: Use when asked to audit, health-check or do maintenance on a whole repository or module rather than one change, such as dead code, dependency and security drift, stale docs, test and CI gaps, tests that check nothing or duplicated logic. Not for reviewing a diff.
---

# Code audit

An audit answers one question: what in this codebase will cost us, and what
should we do about it first? You are looking at code that already shipped, not a
change in flight. A short list of verified findings, each with a fix, is worth
more than complete coverage. The real risk is noise: findings that look right
but are wrong, and minor ones that bury the few that matter.

Report first. Change nothing unless the request asks for fixes, and then only
as described in [Fixing](#fixing).

## Map before judging

1. Read the repository's own guidance (`AGENTS.md`, README, contributing docs)
   and the way it builds, tests, lints and deploys, including CI. Its
   conventions are the standard you judge it by, not your own taste.
2. Find the entry points: binaries, services, exported APIs, CLI commands,
   scheduled jobs, plugins and config-loaded names. Code reached only through
   these is the code that matters, and anything reached by reflection,
   registration or config will look unused when it is not.
3. With a scope, stay inside it but follow its callers and consumers out. With
   no scope on a large repository, pick areas by risk: frequent churn
   over the last year or so (`git log --since=1.year --format= --name-only`,
   counted per file, ignoring files that no longer exist), code that
   handles money, auth, user data or deletion, and code nobody has touched in
   years that everything still depends on. Say which areas you skipped.

## Run what the project already has

Run the tests, linters, type checks and the build once, and note anything that
fails, is skipped, is flaky or is disabled in CI. Use the ecosystem's own
dependency and advisory tools when they are installed (`npm outdated` and
`npm audit`, `pip-audit`, `cargo audit`, `govulncheck`, `osv-scanner` and the
like). Most of these send the dependency list to a registry or advisory
service. That is fine for public dependencies; if the project uses private
packages or a private registry, ask before sending that list anywhere. Don't
install system software to run them; if a check needs a tool that isn't there,
name it under what you didn't check. Nothing you run may deploy, migrate,
publish or write outside the working tree.

## What to look for

- **Security and data loss**: known-vulnerable dependencies that are actually
  reachable, secrets in the tree or its history, injection, missing authorization,
  unsafe deletion or migration paths.
- **Broken or rotting**: failing or skipped tests, CI steps that pass without
  checking anything, setup instructions that no longer work, docs or comments
  that say something the code no longer does.
- **Dependency drift**: unmaintained or abandoned dependencies, major versions
  far behind, pinned forks, several libraries doing the same job.
- **Dead weight**: unused code, flags, config, files and dependencies, and
  scaffolding left from finished migrations.
- **Costly complexity**: duplicated logic that has already drifted apart,
  abstractions with one user, substantial hand-written logic an actively
  maintained library already does well. For a library, name it, show it is
  maintained and licensed for this project, and say what the switch would cost.
- **Test gaps** where a regression is likely and would hurt, not coverage for
  its own sake.
- **Tests that cost more than they protect**, common in generated code: tests
  that assert nothing or only that a mock was called, restate the
  implementation, check the language or framework rather than this code, pin
  private details so any refactor breaks them, or mock so much that the real
  code never runs. Also many near-identical tests of one behaviour, and
  snapshots nobody reads. The question for each is whether it would fail if
  the behaviour it names broke.

Leave out style, naming, formatting, hypothetical hardening, edge cases that
can't realistically happen and anything a configured linter already enforces.

## Verify every finding

Each finding needs evidence you checked, not a pattern you noticed:

- Before calling code dead, search for its name as a string, in config,
  templates, build files and other repositories you can see, and check for
  dynamic dispatch and public API use. If you can't rule those out, call it
  suspected.
- Before calling a vulnerability serious, check that the affected function or
  path is reachable from this code.
- Before calling a doc wrong, check the code it describes, and run the command
  where that is cheap and safe.
- Before calling a test worthless, trace what it actually asserts against the
  behaviour its name claims. Where that is cheap, break that behaviour in a
  disposable copy (a `git worktree` in your scratch directory, removed
  afterwards), never in the checkout you were given, and see whether the test
  fails. A test that survives one break missed that regression; it is worthless
  only if it guards nothing that another test doesn't.

Mark each finding **verified** (you ran or traced it) or **suspected** (it looks
that way and you say what would confirm it).

## Report

Open with two or three sentences on the overall state and the single most
important thing to do. Then the findings in three groups:

1. **Fix now**: security, data loss, broken builds or tests, anything already
   hurting.
2. **Worth doing**: clear payoff for reasonable effort.
3. **Watch**: real but not yet worth the cost.

At most fifteen findings in total; merge repeats of one problem into one finding
with its locations. Each gives the file and line, what is wrong and the evidence,
why it matters, the fix with a rough size (minutes, hours, days), and verified
or suspected. End with what you didn't check and why. If an area is healthy, one
line saying so is enough. Keep the report in the conversation unless the user
wants it filed; then put it where the project tracks work.

## Fixing

When the request asks for maintenance or fixes, or the user picks findings from
the report:

- Apply only what keeps behaviour the same or was explicitly chosen. Dependency
  bumps within the allowed range, removal of verified dead code, deletion of
  tests traced to guard nothing and corrected docs qualify. Major upgrades,
  library swaps and removing anything public need the user's say.
- Keep each fix separate so it can be reviewed and reverted on its own, and
  rerun the relevant checks after each one.
- Ask `reviewer` once on the finished set, as for any change of that size.
