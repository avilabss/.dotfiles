---
name: whitebox-development
description: Develop Whitebox.aero efforts across core, plugins and SDK/library consumers using coordinated worktrees, dependencies, validation and merge requests. Use when starting or continuing tickets, preparing publication, raising or merging MRs, or explicitly asked to test or deploy that work on an SBC. Each operational phase requires its own authority.
---

# Whitebox ticket development

Only when the user explicitly requests SBC testing or deployment, read and follow
[references/sbc-testing.md](references/sbc-testing.md) before taking operational
steps. It covers allocation, one initial Docker reset, and pushed-ref deployment
for manual testing. It does not activate remote-compute.

## Establish scope

1. Resolve the ticket, acceptance criteria, and requested branch.
   Identify the normal user journey, target environment and smallest early
   end-to-end proof. Component tests or editable installs alone must not stand in
   for that journey.
2. Inspect the current repository, worktree, branch, status, remotes, existing
   worktrees, and relevant plugin dependencies before changing anything. Read its
   current project guidance and follow the relevant architecture/development docs
   to establish the project's purpose, responsibilities, supported behavior and
   conventions before selecting a solution. Keep discovery task-relevant, not a
   fresh whole-project architecture report for every change.
3. Map the complete core/plugin/library effort and the actual providers and
   consumers of changed contracts, including relevant unchanged repositories.
   Record each repository's original comparison base and starting revision,
   staged/unstaged/untracked state, and role in the effort. Inspect unchanged
   consumers without preparing or modifying every plugin by default.
4. Preserve unrelated changes and stop on unsafe worktree or branch conflicts.

Distinguish supported product configurations from what an extension API permits
or a defensive branch happens to tolerate. Trace declared contracts and actual
consumers, not just registration metadata. Prefer established patterns; a departure
needs a present task need and evidence that it fits the supported behavior. Current
guidance and execution paths inform that judgment together: neither existing code,
an old proposal nor generic best practice settles intent alone. Bring consequential
conflicts to the user rather than inventing a policy.
This keeps project fit grounded as the architecture evolves, without speculative
flexibility or enforcing stale assumptions.

Agree the scope with the user before changing code, and settle consequential
decisions on evidence before building broadly. Before calling the effort ready,
review all of it against each repository's original base, not only the repository
you touched last. Record exact revisions and dirty state, including untracked
files. Keep follow-ups you can't act on now in the ticket or your report; a
missing ticket is no reason to lose one or invent a URL.

Use the same requested feature branch name in core and every plugin touched,
unless the ticket explicitly requires a different branch.

## Developer hosts and flight runtime

Whitebox developer tooling must support macOS and Linux. That does not require
aircraft hardware services to run natively on macOS; choose the supported execution
environment for the task from the relevant repository's current guidance.

Normal flight operation must not require Internet access. Setup and post-flight
work may use it; local/private networking and local services remain available in
flight. A prepared offline runtime is not an offline-bootstrap guarantee. For
affected paths, identify what must be provisioned before flight (dependencies,
images, assets or data) and what services must remain reachable at runtime. Check
relevant offline failure risks, such as a new external fetch or an Internet-only
fallback, proportionately to the change. Do not impose an all-platform/offline
matrix on every edit; state relevant missing evidence without claiming support
or flight validation from a container/component check.

## Discover current commands and setup

Before choosing implementation locations, APIs or setup, dependency, build, test
and deployment commands, read the relevant repository/revision's project guidance
and maintained architecture, development and plugin docs. Follow task-relevant
source, manifests and configuration through actual providers and consumers. For
publication, inspect current pipeline definitions, captured includes and resolved
inputs; for deployment, also establish the installed service configuration. Record
which revisions and installed state support the chosen procedure.

Discover prerequisites, supported execution environments and worktree-specific
URLs there; do not reuse historical code tours, MR recipes, global container names
or fixed ports as current truth. Docs are entry points, not proof that they match
implementation. Resolve discrepancies at their sources or escalate material
uncertainty before the dependent decision or operation. Do not substitute today's
path/API/job inventory for an older one in this workflow: it would drift again.
Discovery grants no additional operational authority. If current mechanisms cannot
satisfy the workflow's safeguards, stop for a scoped decision rather than invent
new policy or improvise a different procedure.

Keep this workflow about intent and ordering, not a copied command cookbook that
drifts from the project. In the actual MR, link the current authoritative setup
docs and include necessary commands only after verifying them against its target
revision, with their working directory, prerequisites and effects where needed.
Distinguish source verification from commands actually executed.

## Compatibility decisions

For consequential packaging or shared-contract changes, establish the supported
host/plugin/library combinations and the user-visible behavior before choosing
an implementation. Inspect the repositories' guidance and actual contracts, not
only the changed code. Keep the decision, evidence, alternatives, and known
limits in the relevant tracked project docs or contracts, and link them from the
core MR. Use `technical-documentation` for substantial explanations.

- Distinguish source/API breaks from build-artifact, runtime, and dependency
  resolution incompatibilities. An unchanged API does not prove that an older
  compiled plugin will load or share dependencies correctly on a newer host.
- For frontend packaging, trace the actual host and plugin federation/build
  configuration, shared dependency versions/resolution, generated artifacts,
  and loader behavior. Use the current project docs to locate the relevant build,
  assembly and runtime contracts, then follow their implementation inputs and
  consumers at the selected revisions. Establish what each package contains, when
  output is built and validated, what is shared, and how mismatches fail.
  A library name, analogy, or popularity claim is not compatibility evidence.
- Select credible risk-appropriate scenarios: older published plugins on a newer
  host, shared dependency/version resolution, upgrades or mixed-version operation,
  and non-developer installation, failure, and recovery. State expected outcomes,
  supported scope, and why excluded cases are unsupported or irrelevant. A small
  plugin fix with no such risk does not need an unrelated version matrix.
- Explain the end-user impact and migration/recovery tradeoff of deliberately
  unsupported combinations. Do not assume every plugin supports every core
  version or require indefinite backwards compatibility. Neither prebuilt assets
  nor install-time building is correct by default; justify the choice from the
  actual paths and supported scope.

Unsupported critical claims block the dependent decision and implementation.
Ask the user for a decision or for permission to run an experiment; do not
substitute optimistic assumptions for evidence.

## Repository layout

- Parent core worktree: `~/Code/Work/Whitebox/whitebox`
- Parent plugin repositories:
  `~/Code/Work/Whitebox/whitebox/plugins`
- Feature plugin worktrees: the active core feature worktree's `plugins`
  directory

Create plugin worktrees from their corresponding parent repositories. Never use
another feature worktree as the canonical parent.

## Synchronize and prepare worktrees

Before creating or switching feature branches or worktrees:

1. Fetch the latest remote state for the parent core repository.
2. Update the parent core repository's local `main` without discarding changes
   or rewriting history.
3. Synchronize each relevant parent plugin's `main` using its current supported
   tooling, discovered as above.
4. Create feature worktrees from the updated `main`, unless the ticket
   explicitly names another base.
5. Verify every selected worktree is on the requested branch and has the
   expected upstream/base.

Do not overwrite dirty worktrees, delete worktrees, force branches, or repair
divergent history without explicit authorization.

## Develop with local plugin dependencies

For core/plugin co-development, use the current supported backend development
environment to add each modified plugin to core's `plugins-temporary` dependency
group as an editable local path. Discover the dependency command, mounted paths
and any frontend editable-session prerequisites from that revision's docs/tooling.
Verify each path, resulting dependency configuration and lockfile. Keep editable
dependencies during local development and validate cross-repository behavior;
editable success is not published-artifact validation.

## Prepare a push

This ordering applies only when publication is explicitly authorized. Preparing
a draft or readiness report does not authorize any push or MR/ticket mutation.
An explicitly requested early/draft push or review may proceed with truthful
reporting of missing checks and limits; it is not final readiness. For MR prose,
use the [canonical description guidance](references/merge-request-workflow.md#core-mr-description).

Before pushing core changes, reconcile the planned repository set, branches,
dependency refs, and unresolved relationships locally. No MR URLs are needed to
plan or review unpublished changes; never invent them. Once MRs exist, use the
[ReviewBundle discovery](../whitebox-review/SKILL.md#resolve-the-reviewbundle-first)
to reconcile the actual effort. Follow the canonical
[branch and draft-MR publication order](references/merge-request-workflow.md#publish-branches-and-draft-mrs),
including affected SDK/library providers and standalone cases. It obtains a real
core `PARENT` URL before creating coordinated child MRs; publication order is not
merge order.

Replace this effort's editable plugin dependencies in core with Git dependencies
targeting their real pushed branches in `plugins-temporary`. Use the current
dependency tooling in core's supported backend environment, with its documented
working directory and prerequisites. Verify pushed refs and refreshed lock-resolved
commits, and validate the resulting configuration before pushing core. Preserve
unrelated dependency entries. Published releases replace these temporary sources
later under the canonical merge sequence, not prematurely during co-development.

For later provider changes or resumed local development, follow that same
canonical publication procedure; do not leave a consumer lock on an old commit.

## Validate

For explicitly requested SBC testing, keep the focused checks needed for safe,
credible testing, but do not wait for CI during the manual push/pull/deploy loop.
Track missing or failing checks without claiming readiness. The user's manual
green flag starts CI cleanup and the normal final validation/project-review gates;
it is not permission to merge or bypass them. Follow the SBC reference for this
phase distinction and for retaining the deployment the user is testing.

- Run repository-provided focused tests, linting, and formatting for every
  changed repository. Select data and setup representative of the ordinary
  supported journey, including its provisioning and relevant ambiguity or scale;
  convenient fixtures or the author's prepared environment alone do not establish
  that path.
- Validate core with the touched plugins installed through the dependency mode
  appropriate to the current phase.
- For packaging or production-installation changes, inspect the built or
  published-equivalent artifacts and exercise the relevant installation/runtime
  paths in an authorized safe environment when needed to establish the claimed
  behavior. Also check relevant development behavior. Editable installs expose
  source files that may be absent from a package; their success cannot replace
  required artifact validation. Local builds can supply equivalent artifacts;
  real registry publication is not required or implicitly authorized.
- Trace what core and relevant consumers actually installed: package versions,
  resolved Git commits, artifact identity, dependency entries, and lock state.
  Branch labels or an intended override alone do not establish what was tested.
  Confirm worktrees and branches as well.
- Report the selected scenarios, environment, exact revisions/artifacts, commands,
  expected outcomes, actual results, and unavailable checks. Separate source
  inspection from execution. Missing required evidence blocks readiness; say what
  is missing and what would supply it rather than calling it a minor risk.
  These are your validation records, not a default inventory to paste into the
  MR's human manual-testing instructions; use the publication reference below.
- Say whether the evidence covers a component or the normal target journey.
  Load `diagnosing-bugs` for hard failures. Don't add tooling just to repeat a
  check.

## Merge requests and ticket

Read and follow [references/merge-request-workflow.md](references/merge-request-workflow.md)
for MR and ticket writing and publication. Draft the MR description locally along
with the change, so it is ready when the user asks to push.

For an explicitly authorized merge, follow its
[SDK → plugins → core sequence](references/merge-request-workflow.md#merge-and-verify-publication)
and [failed-job/publication checks](references/merge-request-workflow.md#failed-jobs-or-publication).
An evidenced core-first recovery needs
[separate informed approval](references/merge-request-workflow.md#exceptional-core-first-recovery)
and a new published-dependency follow-up MR; ordinary merge authority is not that
approval. Reading this skill grants no permission to push, merge or deploy.

When a human reviewer disagrees, check the evidence, record the resolution and
bring unresolved decisions to the user rather than quietly dropping the feedback
or asking the reviewer to rewrite the submission. An AI review never counts as one
of the project's required code or product reviews.

Creating or updating branches, pushes, merge requests, and tickets changes
external state. Do it only when the user's request authorizes that phase; never
infer authorization merely from inspecting or setting up the ticket.

Do not put ticket-specific refs or paths in persistent configuration, or
permanent dependencies in `plugins-temporary`.
