---
name: whitebox-review
description: Reviews Whitebox.aero merge requests across core, kernel, plugins, and shared architecture boundaries. Use when reviewing Whitebox code changes or merge requests.
---

# Whitebox architecture-aware review

## Resolve the ReviewBundle first

Before detailed review, build a ReviewBundle containing:

- the parent/core MR in `whitebox-aero/whitebox`, or core `main` when no parent
  MR exists after discovery;
- related plugin/library MRs;
- work items or issue references;
- the kernel/core branch used by plugin CI;
- `plugins-temporary` dependency overrides in the current dependency manifests;
- each repository's original comparison base, exact reviewed revision and
  staged/unstaged/untracked state (including relevant dirty diffs/contents), plus
  resolved installed versions/commits and lock state used by validation;
- relevant unchanged providers and consumers of changed contracts, not just
  repositories with MRs;
- inferred architecture edges through capabilities, plugin models, class
  registries, events, URLs, JSX slots/components, state stores, sockets, and
  lifecycle hooks.

### Bundle resolution procedure

1. Read the MR metadata: project, source/target branch, draft state,
   description, labels, reviewers, discussions, and changed files.
2. Parse explicit modern links:
   - Core/parent MRs should consolidate core and plugin changes in the default
     template and list child MRs under `Related MRs`.
   - Coordinated plugin/child MR descriptions should contain only
     `PARENT: <core MR URL>`, a `___` divider, and `KERNEL: #<core branch>`.
     `KERNEL:` is case-sensitive and the `#` is required for branch selection.
   - SDK/library and genuinely standalone plugin MRs use their applicable
     template or the [canonical no-template fallback](../whitebox-development/references/merge-request-workflow.md#standalone-plugin-or-library-efforts).
3. For a core MR, treat it as the likely source of truth. Locate the dependency
   manifests and locks through current project guidance/tooling. Inspect changes
   to `plugins-temporary`; its Git sources identify plugin repos and branch/rev
   refs that must be reconciled with related plugin MRs and resolved lock commits.
4. For a plugin-only MR, prefer explicit `PARENT:` and `KERNEL:`. If no core
   parent is found, use core `main` only after checking explicit links, work
   item context, branch correlation, reverse links from other MRs, and
   `plugins-temporary` evidence.
5. Treat old or loose linking patterns only as discovery clues. Request the
   expected relationship block or `Related MRs` section when required links are
   missing. Distinguish an inapplicable standalone parent from a missing required
   parent; never demand an empty core MR or fake URL. Inspect SDK dependency refs
   and locks in consuming plugins as well as core's temporary group.
6. If associated MRs are still draft or inconsistent, make the bundle/readiness
   issue clear before doing or trusting a full review unless an early pass was
   explicitly requested.

For review of unpublished work, identify the planned repositories, bases, branches,
current state and unresolved relationships without fabricating MR URLs. Reconcile
actual MRs through discovery when they exist. Assess the full combined effort
against its original bases and state exactly which combined state you reviewed;
approving one repository does not approve the effort.

## Whitebox architecture model for review

Apply the [development skill's project-fit discovery](../whitebox-development/SKILL.md#establish-scope)
independently at the reviewed revisions. Use the model and checks below as
review questions, establishing task-relevant responsibilities and supported behavior
against current project guidance and actual providers/consumers. Distinguish a
supported configuration from a mechanism's possibilities; assess departures by
the task need and evidence, not familiarity with an older architecture.

Establish kernel, core and plugin responsibilities from those sources rather than
assigning fixed ownership of compilation, assembly or runtime loading here. Trace
the affected backend, frontend, data and hardware boundaries, including the build
and installed application paths when they differ. A copied symbol inventory would
hide moved responsibilities; the questions below remain useful when APIs move.

Check cross-repository consumers and providers of changed shared contracts.

Apply the canonical [developer-host and flight-runtime constraints](../whitebox-development/SKILL.md#developer-hosts-and-flight-runtime)
to affected paths: distinguish macOS/Linux developer tooling from aircraft runtime,
Internet independence from LAN/local-service availability, and prepared runtime from
offline bootstrap. Assess relevant provisioning and runtime risks without imposing an
unrelated platform/offline matrix. Use the [current-source discovery rule](../whitebox-development/SKILL.md#discover-current-commands-and-setup)
to assess commands, prerequisites and URLs at the reviewed revisions.

## Architecture-aware checks

### Plugin discovery and dependency ordering

- Establish how the reviewed revision discovers installed packages, resolves their
  modules/entry points and selects exported plugin classes. Follow each supported
  backend/Django/hybrid path through loading; metadata alone does not prove a plugin
  will be discovered or initialized.
- Trace required/provided capabilities and actual dependency sorting. Check missing
  providers, cycles, capability renames/removals and load-order changes through
  consumers. Locate existing validators and their tests for executable validation
  under the task's authority; do not build a duplicate dependency-analysis utility.

### Backend contracts

- **Model registry**: locate model declarations, registration, lookup and migration
  paths; trace cross-plugin consumers before treating a rename or schema change as
  local. Check existing data and supported migrations, not just fresh registration.
- **Global class registry**: trace identifiers through the shared namespace and
  coordinate renames/removals with consumers. For inheritance, establish whether a
  lookup returns a class or a proxy instance and use the supported class-returning
  path; a proxy instance cannot safely stand in for a base class.
- **Plugin-local classes**: trace scoped registration and lifecycle-based discovery
  (for example device providers). Confirm names remain owned by the plugin and
  consumers release references/resources when it unloads.
- **Events**: trace registration/emission/dispatch. Treat changes to names, payloads,
  handler context return shapes, callback registration/timing and WebSocket message
  `type` values as shared contracts.
- **URLs/APIs**: changes to route registration, Django/DRF routes, route names,
  plugin URL namespaces, serializers, or frontend API consumers need
  compatibility checks across core and plugins.
- **Security/request context**: trace authentication, tenant scope, and request
  context across plugin routes, event handlers/callbacks, and WebSocket consumers.
  Verify identity and tenant data are preserved from the originating request or
  socket scope, authorization is enforced at each boundary, and no context can be
  dropped, spoofed, or reused across tenants.
- **Sync/async boundaries**: inspect the complete execution path through call
  sites, wrappers, handlers, callbacks, and lifecycle cleanup. Confirm every
  coroutine is awaited exactly once, sync/async bridges are deliberate, and
  background work has explicit lifetime and error handling; do not judge only the
  line that creates a coroutine.
- **Lifecycle**: find the actual load/unload hooks and their owners. Verify callback,
  resource and local-class registration/cleanup is safe and idempotent, including
  partial-load failure and consumers holding references during unload.

### Frontend and module federation contracts

- Follow packaged frontend inputs through the current build/assembly, admission,
  serving and browser-loading paths. Establish when output is generated and how
  stale/missing output fails; do not assume startup compiles it or registration
  alone makes a component visible.
- Locate slot and direct-component exports and their actual UI consumers. Check
  name/prop changes, missing slots, capability alignment and host/plugin runtime
  compatibility across the selected revisions.
- Trace exported state through lookup/import helpers, initialization and consumers.
  Check key stability, async loading and shared instance identity: two stores built
  with the same library/version need not share state or subscriptions.
- Follow current component, socket and API-URL helpers through their callers and
  providers, including cached component identity and request context. An unchanged
  helper name does not establish compatible behavior or dependency sharing.
- Frontend changes that affect flight, map, camera, device, recording, or mobile
  flows should include realistic cross-device or integration evidence when risk
  is meaningful. Compare that evidence with the acceptance anchor's normal
  journey and target environment; synthetic/component success cannot establish
  the complete feature. Report an unavailable target as a specific evidence gap.

### Compatibility and artifact evidence

Apply the [development skill's compatibility decision criteria](../whitebox-development/SKILL.md#compatibility-decisions)
to consequential packaging/shared-contract changes. Independently trace actual
providers and consumers, including unchanged ones, and the federation, build,
loader, and dependency-resolution configuration at the reviewed revisions.
Separate source/API compatibility from artifact/runtime compatibility; accepting
"federation handles it" without those contracts and configuration is not review.

Check that selected scenarios establish the stated supported scope and user
impact through the ordinary supported setup, provisioned data and consumer paths,
not only convenient fixtures or the author's environment. For compatibility risks,
include relevant older published plugins/newer hosts, shared version resolution,
upgrades or mixed versions, and non-developer installation/error/recovery paths.
Require evidence for a narrower policy and its tradeoffs, not universal backwards
compatibility or an unrelated version matrix for a low-risk plugin fix.

For packaging/production-install changes, inspect built/published-equivalent
artifacts and verify the required execution evidence as well as relevant dev
behavior. Trace installed consumer refs and lock/dependency state; editable-only
success can mask missing packaged files and is not artifact validation. Local
artifact tests need no registry publication. Review-only authority permits
inspection of evidence, not installing packages or running mutating experiments.
Distinguish inspected source from executed checks. Unsupported critical claims
or missing required validation block approval; identify the decision/evidence
owner and next action rather than assuming compatibility.

### `plugins-temporary` and CI/sandbox coherence

- Core's `plugins-temporary` group is reserved for temporary plugin replacements
  during core/plugin co-development. Discover its manifests, lock resolution and
  supported install selection at the reviewed revision. Verify that CI/sandbox
  actually enables the intended overrides rather than assuming a group entry alone
  proves which package is installed; preserve the workflow's dependency modes.
- Map each git dependency package to its GitLab repo and branch/rev, then verify:
  - the core MR lists the matching plugin MR;
  - each plugin MR points back to the parent with `PARENT:`;
  - each plugin MR uses the correct `KERNEL:` value;
  - stale temporary refs are removed or intentionally retained before merge.

Assess readiness against the [canonical phase gates](../whitebox-development/references/merge-request-workflow.md#merge-and-verify-publication),
not a single blanket CI requirement. Early draft/manual testing can have labeled
CI gaps; final merges retain current project reviews/CI and exact reviewed state.
For consuming plugins, verify this effort's temporary Git/path SDK overrides are
replaced by verified published releases, locks refreshed and installed artifacts
tested before merge. Do not rely on core cleanup to sanitize plugin package metadata.
For core, check normal dependency groups and normal install evidence, so stale
temporary overrides cannot mask published packages.

Check retained named Git refs and lock commits, including relevant transitive
sources, for consuming-build fetchability before core merge. Inspect publication
provenance/version/artifact evidence, not just merge/tag/pipeline labels. The
[core-first exception](../whitebox-development/references/merge-request-workflow.md#exceptional-core-first-recovery)
needs separate informed user approval, exact pipeline/content verification and
a new dependency follow-up MR. Review reports do not grant that approval or
authorize cancellation/recovery. Report an incomplete exception as intermediate
main with its next action, not final readiness.

## Output

Start with bundle status and architecture risks, then actionable file findings.
For each, give severity, location, evidence, consequence, the requested change
and whether it is a defect, a documented-standard violation or a judgment call.

Do not approve while required bundle links, relevant temporary refs or cross-plugin
contracts are unresolved. Severity is not relevance: an unrelated inherited issue
need not block, but one this change worsens or newly exposes can. Rare serious
risks are not nits. Number findings `W-1`, `W-2` and so on, and keep the numbers
across follow-ups. Judge relevance against the ticket's acceptance criteria. Ask
for tests or manual evidence only for an identified risk, and don't create a
ticket just to obtain a URL.

Assess explanation and reviewability against the
[MR reference](../whitebox-development/references/merge-request-workflow.md) and
use `technical-documentation` for substantial documentation/contracts. Missing
durable rationale, a material readability barrier, unusable setup instructions,
or missing cross-repository reading guidance can be actionable defects. Name the
location and concrete reader/maintenance impact; omit cosmetic preferences and
speculation about prose origin. The author fixes; the reviewer does not rewrite
the submission. Review the proposed or published description and acceptance
instructions too.
Check the [canonical description rules](../whitebox-development/references/merge-request-workflow.md#core-mr-description)
for precise What, ticket-led Why, proportionate How and usable selected testing routes
without unused scaffolding. Missing material requirements or unsubstantiated acceptance
claims are findings, not optional stylistic advice; preserve checklist, managed-section
and coordinated-plugin exceptions.

State the reviewed scope/state, evidence, limits, and readiness separately from
findings. An explicitly requested early/draft review can report useful findings
without final approval. AI approval does not certify human author understanding
or replace the project's two code reviews and applicable product review. A
report does not authorize posting, approving, or other external actions;
`/wb-review` returns its report only in-session and never mutates reviewed or
external state.
