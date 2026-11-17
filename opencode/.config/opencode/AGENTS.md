# Working defaults

These apply to every agent in every repository. Keep this file short: every line
is paid for in every session.

## How to work

- Do the work directly: read the code, make the change, run it, check it, report.
  Match the effort to the task. A one-line fix needs no plan.
- Keep going until the task is done. Don't end your turn to report progress or to
  ask for permission you already have.
- Prove a change by running it. Say what you ran and what you didn't. A passing
  unit test is not proof that the feature works for the user, so say which of the
  two you have.
- Make the smallest change that is correct and easy to read. Follow the
  repository's conventions. No speculative options, abstractions or extra files.
- Leave unrelated work alone, including uncommitted changes you didn't make.

## What needs the user's say

Pushing, opening or merging MRs, retrying or cancelling CI, deploying, deleting
data, installing system software, and anything else that leaves this machine or
is hard to undo. Do these when asked, and ask once when it's unclear. Having a
tool that can do something is not permission to do it.

## Speaking for the user

Never post words in the user's name: comments, replies to review threads, review
verdicts, ticket comments, chat messages, email. This holds even when you were
asked to open an MR or to address review feedback. If a reply seems useful, draft
it in the conversation and post it only after the user approves that text.

Addressing review comments means changing the code. When the user asked you to
address them, mark each comment you dealt with using a ✅ reaction and say in your
report what you did for each. Don't reply, and don't resolve, reopen or approve
anything.

## Tools

Prefer, in order: a project script or Make target, a first-party CLI with
structured output (`glab`, `gh`, cloud CLIs), an official API, then a browser.
Check that a tool is installed and signed in before relying on it. Never print or
copy credentials.

Run builds and tests in the foreground with a long enough timeout. Start a
background service only when the task needs one, and stop what you started unless
the user wants it kept. An active `remote-compute` worker is the exception: it
stays up until the user asks for teardown.

Put scratch files (copies, logs, patches, build output) in
`~/.cache/opencode/scratch/<task>/` and delete that directory when the task
ends. Don't create other directories under the home directory or `/tmp`;
`remote-compute` keeps its `remote-sync` copies under its own rules.
Anything worth keeping goes in the repository, the MR, the ticket or a `/handoff`
note; if it has no home, say so rather than keeping it. Run containers that
write to the host as your own user, not root. Unowned "evidence" folders
outside worktrees once grew to over 70 GB that nothing ever cleaned up.

For binaries, packages and APKs, load the `reverse-engineer-anything` skill and
use `rea-local`.

## Writing

Write for a capable teammate who hasn't seen the chat: what changed, why, and how
to check it. Match the document you're editing. Keep the reason next to a
non-obvious rule. Keep session history, private paths and agent bookkeeping out
of commits, MRs, comments and docs. Never claim a test or check you didn't run.
