---
name: diagnosing-bugs
description: Use ONLY for hard, intermittent, recurrent, or performance bugs that need disciplined diagnosis; do not use for obvious one-line failures.
---

# Diagnosing hard bugs

Work from evidence, one distinguishing test at a time. This is a method, not
extra permission: stay within what the task already lets you run, read and change.

## Pin down the failure

1. Write down the exact symptom and what should have happened, with the real
   error or status. Note the revision, the command or request, and the conditions
   that matter: browser or device, signed-in state, cache, network, server.
   Describe credentials and customer data without copying them. If it works
   somewhere else, keep both observations; one doesn't cancel the other.
2. Tie the symptom to what the user actually does in the real environment, not to
   a convenient fixture. Check early that the device or browser can do what your
   reproduction assumes.
3. Get one tight command that reproduces the user's symptom and can go green
   after a fix. Shrink it without changing the symptom, and keep the original for
   the final check. Failing to reproduce tells you about the conditions you
   tried, not that the bug is gone. Without a reproduction, don't ship a guess.

## Separate the hypotheses

4. Before touching production code, list several ranked hypotheses that could
   each be proven wrong, and for each a prediction the others don't share. Test
   one prediction at a time with targeted instrumentation and re-rank on the
   result, including results you didn't expect. For performance, measure.
5. Use the logs, traces and test tools that already exist. Look at recordings and
   artifacts you already have before asking the user to capture more. Say what is
   missing rather than adding an upload, a vendor integration or a dependency.
6. Fix the smallest thing the evidence supports. Add a regression test at a
   stable seam when the risk justifies it, under the conditions that failed.
   Rerun the minimized and the original reproduction and the relevant tests.

For intermittent failures, keep failing and passing runs with their conditions,
counts, seeds and timings. Changing tracing or cleanup can make the symptom
vanish without fixing anything, so record what you changed. A run of green
results proves neither the cause nor the cure; look for the mechanism. Report how
sure you are and what you could not reproduce.

## Stop when you stop learning

If repeated attempts produce nothing that separates the hypotheses, or the
environment or access you need isn't there, stop. Don't switch environments until
something passes, lower the bar or loop on full rebuilds. Report what you tried
and learned, the ranked hypotheses, the exact blocker and the specific thing that
would unblock you: an environment, a captured artifact, access or a decision.
Asking `big-brain` with that evidence is a good next step.

## Keep the evidence, drop the scaffolding

Before cleaning up, keep what a follow-up needs: the minimal reproduction, the
revision and environment, the commands and results that mattered, the supported
cause and the hypotheses you ruled out. Put it where the project already keeps
such things (the ticket, the MR, a test). Don't commit raw logs or keep
credentials or customer data. If there is no safe place, say so before deleting
anything. Then remove your temporary instrumentation and check that it is gone.
An active `remote-compute` worker stays up.

Building something is not validating it: a binary someone hands you is not a
reproducible build, and a successful build is not correct behaviour. For storage
problems, a clean filesystem check says nothing about the media, and destructive
write tests need explicit permission and a verified target.

## Done means

The reproduction went from red to green, the evidence picks out the cause, the
original reproduction and relevant regressions pass, and your instrumentation is
gone. Anything short of that is reported as incomplete, with the evidence and the
next step. An investigation can honestly end with the cause still unknown.
