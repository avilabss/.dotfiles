# Whitebox publication and merge workflow

Read this reference for authorized branch/MR publication, ticket updates, or
merging a Whitebox effort. Publication, SBC testing, final readiness, and merging
are separate phases; publishing a draft is not permission to merge.

## Preparation and authority

Prepare the complete repository/ref inventory and review evidence using
[the development skill](../SKILL.md) before publication. For existing MRs, resolve
the [ReviewBundle](../../whitebox-review/SKILL.md#resolve-the-reviewbundle-first)
rather than assuming proposed links are real. Record original comparison bases
and exact reviewed revisions/state across the effort, including relevant
unchanged providers/consumers. Approving one repository does not approve the
whole effort.

Draft MR descriptions locally along with the change, including manual acceptance
steps, required visuals and known gaps. Use the actual templates and relationship
rules below. Real URLs that don't exist yet stay marked as pending in the draft;
never invent one or publish just to obtain one.

A local draft or readiness report authorizes no external action. Pushes, MR
creation/updates, feedback posting, ticket edits, approvals, merging, publication,
and CI retry/cancellation each remain subject to the user's authorized scope.
An explicitly authorized early/draft submission is allowed with missing checks
and limits reported using the [description guidance](#core-mr-description);
do not represent it as final approval. `/wb-review` remains
strictly read-only even when it produces a report suitable for later publication.

## Publish branches and draft MRs

Publication order is not merge order. A coordinated plugin MR needs a real core
`PARENT` URL, and plugin MR CI needs its `KERNEL` branch already pushed. Creating
plugin MRs first leaves those relationships unavailable.

1. Discover the actual repositories, provider/consumer edges and existing MRs,
   including affected SDKs/libraries. Reuse matching MRs; do not prepare every
   repository by default. Confirm publication authority and task-owned commits.
2. Commit and push changed providers before consumer references. For core/plugin
   co-development, push plugin branches, replace core editable overrides with
   those real Git refs using [push preparation](../SKILL.md#prepare-a-push),
   refresh lock-resolved commits, then commit and push core. Apply provider-first
   ordering to SDK/plugin dependencies too; local paths must not escape into CI.
3. If the effort needs a core MR and none exists, create a **draft core MR** now
   to obtain its URL. Use the [core description guidance](#core-mr-description)
   for unresolved relationships and missing checks. Referenced dependency branches
   must already exist.
   This intermediate MR is not ready for review, deployment, or merging.
4. Create/update coordinated plugin MRs with the real `PARENT` and `KERNEL` block
   below, then complete core `Related MRs` and ticket links, including libraries.
   SDK MRs use their own repository template, not the plugin-only block. If no
   template exists, describe scope, testing and actual relationships concisely.
5. Reconcile pushed refs, MR/ticket links and locks before declaring publication
   complete or starting [SBC reset/deployment](sbc-testing.md#complete-publication-before-device-operations).
   Report outstanding checks using that same description guidance.

Read back the published descriptions, relationships and exact refs. Filling in real
URLs and relationship links is expected. Anything else that changes at publication
(acceptance steps, support claims, dependency refs, source) is a new change to
check, not a link fix. Publishing never waives project review or CI.

Never publish a consumer ref to an unpushed provider. For later changes, push the
provider first, refresh the consumer's lock-resolved commit, push the consumer,
and update existing MRs. A branch label alone does not prove the new commit is
under test. Resume editable paths only for local development, then repeat push
preparation before publication.

### Standalone plugin or library efforts

Confirm through discovery that no coordinated core change/parent MR is needed.
Use core `main` where appropriate; do not create an empty core MR or fake `PARENT`.
Use the repository's applicable template, or, if none exists, a concise truthful
description of scope, testing and actual relationships. Explain the absent parent
in review context. Standalone plugin CI defaults to core `main` when `KERNEL` is
absent; include real `KERNEL` evidence when another branch is needed. A genuinely
inapplicable parent is not a missing required link.

## Plugin MR description

For a coordinated plugin MR, use only this relationship block as the description:

```md
PARENT: https://gitlab.com/whitebox-aero/whitebox/-/merge_requests/xxx

___

KERNEL: #<branch-name>
```

Replace both placeholders. `PARENT:` points to the core MR. `KERNEL: #<branch>`
selects the core feature branch required by plugin CI; retain the `#`, spelling
and capitalization exactly. Without `#`, the CI parser can interpret the branch
as a clone URL. Standalone MRs follow the exception above, not a fake parent block.

## Core MR description

Read the current core `.gitlab/merge_request_templates/default.md` and consolidate
the ticket's core, plugin, and library changes there. Use its existing headings
and managed sections, not a second readiness form. The description serves human
review and feature acceptance, not as an internal verification inventory.

Before drafting substantial description or manual-testing text, read the
[hypothetical MR example](../../technical-documentation/references/examples.md#write-an-mr-for-another-reviewer).
Write for another person's supported setup, often their own OPi, not the author's
private remote-compute worker. Keep relevant platform/revision facts and genuine
testing gaps; private artifact links must not be required reproduction inputs.

- **What**: state precisely what behavior changes and its affected scope.
- **Why**: lead with the actual linked tickets/work items; use closing syntax only
  when this MR fulfills their closure criteria. Add useful problem/rationale context,
  especially for additions not already justified by a ticket, rather than repeating it.
- **How**: explain the approach and consequential decisions at the depth the ticket
  and change need, not a fixed length or exhaustive file inventory. Keep Why and How as
  separate template headings, not a combined section.
  Link durable architectural detail rather than copying it. For substantial
  changes, give a short reading order and identify risky paths. Do not include
  a session diary or successive simplification/progress history.
- **Testing**: the manual steps a human reviewer follows to see the feature work,
  and nothing else.
  - Write setup and test steps as a numbered list, one action per step, with the
    result to expect where it matters. No paragraphs of instructions.
  - Never include commands that run automated tests, or lists of the tests you
    ran. CI runs them and shows the results.
  - Use only the routes that apply: Sandbox Testing Instructions for sandbox or
    container behaviour, Developer Testing Instructions for a local setup, and
    hardware such as an OPi for real device behaviour. Put steps that several
    routes share under Common Testing Instructions once; a route that adds
    nothing to them just says "Follow the common instructions".
  - Link the current setup docs rather than copying them, and find commands and
    URLs with the [current-source rule](../SKILL.md#discover-current-commands-and-setup),
    not from an old MR. No personal worker, snapshot or sync steps, and no
    destructive device reset as a routine prerequisite.
  - Do not manually edit Sandbox Hosting.
- **Anything Else?**: only what the reviewer needs and cannot see elsewhere, said
  once: a real limitation, or what could not be checked (for example "Not checked:
  physical phones and tablets, Firefox and Safari"). Leave out the obvious and
  anything automation already handles, such as the temporary-dependency cleanup CI
  does at merge. Never invent a working environment or claim a result nobody
  observed.
- **Follow-up Issues Or MRs**: real, linked issues or MRs only. No guesses about
  unproven causes and no notes for a future session.

Omit unused optional sections, empty testing routes and template prompts rather than
leaving placeholders or N/A scaffolding. Keep the required Before Merge Checklist and
automation-owned Sandbox Hosting section; coordinated plugin descriptions retain their
relationship-only exception above. Let ticket complexity and the selected acceptance
route determine the description's depth, not a mandatory inventory or length cap.

GitLab's Draft status already tells readers this is a draft. Put actionable gaps
briefly in the relevant template section, not an opening AI-readiness disclaimer
or repeated AI-versus-human approval language. Replace stale text rather than
appending progress reports. When you update an existing description, reread
every line you keep or restore: text from an earlier session is not automatically
still true or worth keeping. Approval requirements belong in the workflow and
checklist below.

Concise prose does not relax validation. Do the development skill's revision,
dependency and artifact checks and keep the results in CI, linked docs or your
report; no separate evidence document is needed.

Update the existing `Related MRs` section immediately after `What`; add it there
only if absent:

```md
## Related MRs

- https://gitlab.com/whitebox-aero/whitebox-plugin-name/-/merge_requests/xxx
```

List every related plugin/library MR once and omit the section when there are
none. Do not add plugin SHA inventories, pipeline tables or repeated temporary
dependency explanations. For coordinated efforts, keep the concise consolidated
explanation and reading/manual-testing guidance in the core MR, not in
relationship-only plugin descriptions.

Preserve the project's Before Merge Checklist: testing, documentation where
applicable, two code reviews with no outstanding comment, product review for
user-facing changes, and internal dependency version bumps where applicable.
Do not check review boxes because an AI review passed; those boxes belong to the
project's human code and product reviewers.

## Ticket

Add an `MRs` section at the top of the original ticket and list the core MR, when
applicable, followed by every related plugin/library MR:

```md
## MRs

- https://gitlab.com/whitebox-aero/whitebox/-/merge_requests/xxx
- https://gitlab.com/whitebox-aero/whitebox-plugin-name/-/merge_requests/xxx
```

Preserve the rest of the ticket exactly unless another change is explicitly
requested. Check for an existing `MRs` section and update it instead of adding
a duplicate.

Before finishing, check the links, branch names, dependency refs, and duplicate
sections.

## Review comments

When asked to address review comments, change the code and mark each comment you
dealt with using a ✅ reaction:

```sh
glab api -X POST "projects/<url-encoded-project>/merge_requests/<iid>/notes/<note-id>/award_emoji?name=white_check_mark"
```

Never reply to a thread, resolve or reopen one, or approve the MR unless the user
approved it. If a reply is needed, draft it in the conversation and post it only
after the user approves that text.

## Merge and verify publication

Begin only when the user authorizes merging this effort. Draft publication or a
manual-testing green flag is not merge approval. Check current project rules,
required code/product reviews, CI, resolved discussions and exact source/target
revisions for each MR. Internal AI votes do not replace project reviews or bypass
branch protection. Dependency edits change the reviewed state: validate, push,
and refresh required reviews/CI before merging it.

Before choosing merge, observation or recovery actions, establish each repository's
actual CI behavior from its current pipeline definitions, captured includes,
resolved source refs and jobs/artifacts. Identify testing, version bump commits,
tags, package/image builds, publication and temporary-dependency cleanup, including
their ordering and side effects. Determine what each build actually checks out;
neither a pipeline SHA nor a branch label proves the published input. SDKs, plugins
and core need not use identical jobs. Historical sources below explain safeguards,
not today's pipeline. If current behavior cannot satisfy those safeguards, stop for
a scoped decision before effects; discovery authorizes no alternative exception.

1. **SDK/library providers first.** Merge only eligible requested MRs in dependency
   order. Observe the resulting default-branch pipelines and the established
   versioning/publication path. Verify the publication's source, version and
   artifact contain the intended changes. A merged MR, tag, unrelated green
   pipeline or wrong package version is insufficient. Resolve any generated
   version-bump commit separately from the MR merge SHA.
2. **Consuming plugins next.** Replace this effort's temporary Git/path SDK overrides
   with the verified published releases, update locks in the repository's supported
   environment and test the installed resolved versions/artifacts. Preserve
   unrelated entries. Check cleanup and final package metadata explicitly: do not
   assume core's cleanup also sanitizes a plugin's SDK overrides. Leaving one can
   publish a temporary source in package metadata. Refresh reviews/CI, merge eligible plugins
   in dependency order and verify every needed publication before proceeding.
3. **Core last.** Update the actual normal dependency groups and lockfile to the
   verified latest intended compatible plugin releases. Remove this effort's
   corresponding temporary overrides, not unrelated work; a stale override can
   mask the published package. Validate installed versions/artifacts in normal
   install mode, not only with `plugins-temporary`. Do not broadly upgrade unrelated
   packages. Refresh reviews/CI, then merge eligible core.
4. **Observe completion.** Monitor core main's required CI and configured release/
   publication outputs. Inspect the actual pipeline: core is not assumed to publish
   PyPI. Verify resulting refs/artifacts and report complete or blocked state;
   clicking Merge does not finish the effort.

### Retained dependency reachability

Inspect source-branch deletion and merge policy before merging providers. Immediately
before any normal or exceptional core merge, verify each retained temporary
dependency's repository, named Git ref **and lock-resolved commit** can be fetched
under the consuming build's access. Include relevant transitive Git sources in the
consuming lock, such as an SDK referenced by a plugin. A local path unavailable to
CI is not a usable replacement. Apply provider-before-consumer preparation at
each level.

Squash/deletion can affect reachability but do not universally destroy it. A
reachable commit alone does not repair a missing branch selector. Keep necessary
branches/commits accessible until their dependencies are replaced. If a source is
missing or inaccessible, stop and prepare a reviewed dependency/lock correction
before merging core. Do not silently switch sources, recreate deleted branches,
retag or force-push to pass the gate.

## Failed jobs or publication

For SDKs, plugins and core, inspect the exact project, ref, SHA, pipeline, job and
failure before retrying. A recoverable transient failure may be retried once. If
it repeats without new evidence, stop and report what failed, what already merged/
published, what remains blocked and the next useful remedy. Do not retry
deterministic failures until lucky or loop indefinitely. Honor rate-limit/backoff;
do not busy-poll. No arbitrary version edits, overwritten artifacts, retagging or
force pushes.

Before a side-effectful retry, inspect whether bumps, commits, tags or publication
already happened. Prefer the narrow failed job when safe; never blindly replay a
successful bump/publish step. Pipeline retry can rerun failed/canceled jobs, not
restore consistency. Resolve the retried job's actual source/configuration inputs
and checkout behavior before deciding what it would build; moving refs and generated
release commits can differ from the original pipeline SHA. If those inputs or prior
side effects cannot be established, or retry is unsafe, stop for a recovery decision.

Job retries retain the pipeline's captured includes. When a shared CI definition
changed in core, create a new permitted pipeline if new configuration is needed,
after checking workflow rules and duplicate release side effects. Distinguish this
from retrying failed jobs in an existing pipeline.

## Exceptional core-first recovery

Normal order remains SDK → plugins → core. This exception applies only to an
evidenced plugin-main failure caused by required feature changes missing from core
main, not any failed test. Trace the failed job's actual core selection and ordering
to establish that the missing core feature blocks the required plugin tests and
publication. Do not assume every plugin pipeline tests core main or fails before
publication. If the evidence does not establish this trigger and the safe sequence
below, stop; ordinary merge authority does not permit another recovery strategy.

### Approval and preconditions

Ask for **explicit user approval for this effort's exception**, even if ordinary
merging was authorized. Explain intermediate main, affected consumers, retained
temporary refs, the whole pipeline to cancel, timing risk, completion owner and
the new dependency follow-up MR. Main will temporarily retain feature Git overrides
instead of the normal post-maintenance state. Canceled/not-run tests, docs
publication, versioning and other applicable jobs/releases are not validated or
completed by that pipeline; inspect what already ran rather than claim nothing did.

Whole-pipeline cancellation is the approved operation, not a narrower job cancel.
It halts the exceptional interim pipeline until the coherent published-dependency
follow-up runs normally. Establish which current jobs could remove temporary
dependencies, relock, bump versions or push commits/tags and when they can run.
Cleanup mid-sequence could discard overrides still needed by coordinated plugin
consumers; other release side effects could also leave an incoherent intermediate state.
This scoped exception does not authorize removing someone else's temporary work.
Cancellation is neither atomic with merge nor a way to undo completed side effects.

Before merging, inspect the actual current CI/DAG and cleanup/release jobs; verify merge/
cancel rights, normal project review/merge gates, exact source/target refs,
[dependency reachability](#retained-dependency-reachability), and the ability to
identify and observe the resulting pipeline promptly. If safe observation/
cancellation cannot be arranged, stop before merging. Do not bypass protections
or promise atomic cancellation.

### Merge, cancel and verify

1. After approval, merge the reviewed core state retaining required accessible
   temporary refs. Immediately identify and cancel the **whole exact main
   pipeline(s) for the actual merge SHA**. Never select an unrelated newer main
   pipeline solely because it is “latest”.
2. Inspect terminal pipeline/job status **and** current main dependency/lock
   contents, commits and tags. HTTP success does not prove cleanup was prevented;
   running/canceled jobs may already have side effects. Keep referenced branches
   and commits reachable. No blanket `[ci skip]`, runner disabling or CI changes
   are authorized by this workflow.
3. If cleanup/versioning ran, cancellation failed/arrived late, identity is
   ambiguous or unrelated main changes interfere, **stop**. Retain sanitized
   evidence and notify the user of actual state and a proposed minimal reviewed
   corrective MR/recovery. Do not retry plugins under false assumptions, rewrite
   main/tags, silently restore dependencies or report the exception complete.
   Approval of this sequence is not advance approval of destructive recovery.

### Publish dependencies and finish the follow-up

Once main retains the intended changes and temporary overrides with the target
pipeline stopped, resume blocked plugin-main tests/publication in dependency order.
Whether to retry a job or create a new pipeline depends on changed source/config
inputs; use the [failure checks](#failed-jobs-or-publication) first. Verify every
needed publication.

Create a **new core MR** replacing this effort's temporary refs with verified
published plugin versions and updated locks. Validate normal dependency mode,
obtain current required reviews/CI and merge as authorized. Let core CI run
normally and monitor required jobs/releases. Do not resume the intentionally
canceled interim cleanup pipeline. If the follow-up stalls, report intermediate
main and the exact next action; the exception remains incomplete.

## Source basis

These are historical inspected sources for the safeguards, not current navigation
or a recipe to execute. In particular, their checkout/publication and cleanup
mechanisms must not be assumed to hold at another revision. Reinspect each effort's
actual pipeline, captured includes and package configuration before acting:

- Core `5148ee47f2252acde1a1fb44aba0292a6e8d17bc`: `.gitlab-ci.yml` main rules,
  stages, maintenance and Pages; `.gitlab/config/shared-ci.yml` kernel selection
  (28–44), plugin tests (361–376), publish (479–494), cleanup/versioning (646–697);
  `packaging/scripts/maintenance/remove_temporary_dependencies.sh`;
  `backend/pyproject.toml` temporary/normal groups; `docs/development_guide.md`
  versioning/temporary dependencies; `.gitlab/merge_request_templates/default.md`.
- SDK example `insta360` at `9427a9613c84164bb9d766b66297a0f78d168baf` and plugin
  example `whitebox-plugin-device-insta360` at
  `9846474c1bbee6835b98033d9aaad0d22ab794e6`: their `.gitlab-ci.yml` includes core
  main and uses shared bump/publish jobs; the plugin's `pyproject.toml` has a normal
  SDK dependency. Examples are not universal SDK contracts.
- GitLab [cancel](https://docs.gitlab.com/api/pipelines/#cancel-all-jobs-for-a-pipeline)
  returns HTTP 200 regardless of state; identify/verify by project, ref and SHA.
  [Pipeline retry](https://docs.gitlab.com/api/pipelines/#retry-jobs-in-a-pipeline)
  reruns failed/canceled jobs; [include snapshots](https://docs.gitlab.com/ci/yaml/#include)
  persist for job retries, while new pipelines fetch includes anew.
