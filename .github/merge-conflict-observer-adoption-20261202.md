# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/Academic-project-page-template` on `master`, starting from commit
`9f22cec3a68015571d150ae3cc5d3ba4300f2ad6` (tree `5ce6486e69c5c486e834bb8c9736ff36652cafbe`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This fork-specific infrastructure addition leaves the academic page, HTML/CSS/JavaScript assets, embedded media, attribution and upstream site licence unchanged. It does not publish a site or submit a change upstream.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #5 (`e3cab3b1bda9`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The contribution guide records no root package manifest or project-wide build/test command. Page layout, browser and accessibility checks were not run because no page or asset changed; no rendered-page qualification is claimed. The existing privacy workflow and final proposed-head checks remain required.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/Academic-project-page-template/blob/9f22cec3a68015571d150ae3cc5d3ba4300f2ad6/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/Academic-project-page-template/blob/9f22cec3a68015571d150ae3cc5d3ba4300f2ad6/CONTRIBUTING.md)

[.github/pull_request_template.md](https://github.com/edithatogo/Academic-project-page-template/blob/9f22cec3a68015571d150ae3cc5d3ba4300f2ad6/.github/pull_request_template.md)

## Bounded subscription correction — 29 December 2026

The December 2 source and qualification record above remains historical. The
current default source is `21882b8089b83cf933808143b8b2e07a0ca911bf` (tree
`44d2fd1ce5cdad880a0eba5c900b9f1b42576c35`). Its wildcard workflow subscription
and `requested` activity are rejected by the received subscription auditor.
No open pull request overlapped this correction at preparation.

- **Must:** select the received controller
  `47d11100b2be3174c9f00d2031e532e3171eb304` in both immutable pins, with
  `cache-mode: none`, the unchanged read permissions, exclusion guard and
  non-cancelling concurrency.
- **Must:** use all-branch pushes, completion of the registered
  `Privacy and secrets` workflow, the existing daily schedule and manual dispatch.
  The event wakes a current-state observation; CI success grants no publication
  or acceptance authority.
- **Must:** remove legacy direct PR-target events from this primary caller.
  No replacement PR-target caller or Actions-policy exception is installed;
  direct PR-target coverage remains held for a separate owner policy decision.
- **Should:** independently verify the resulting default tree, active caller and
  original push/CI-completion artifacts after ordinary PR receiving.
- **Won't:** change application assets, protections, privacy checks, model or
  writer activation, or the central audit's fork-repository scope.

The original bytes fail the existing subscription audit and the exact generated
candidate passes. Native Git tree comparison proves that only this caller and
this appended record change. The declared ESLint 10.17.0 command passes on Node
24.24.0. Page/browser checks are not applicable to these unchanged assets;
complete application assets were not materialized. Existing Privacy and secrets
checks, advisory agent-panel review and fresh owner receiving remain pending.
Configuration preparation does not establish event execution or estate service
qualification. This bounded correction supports the Repository Standards
F03/F06/F07 detection-first record without marking those tracks complete.

- [x] Reconcile the actual source, policy and active upstream workflow identity.
- [x] Prepare the bounded caller and retain source-contract failure/pass evidence.
- [ ] Complete advisory review and actual candidate hosted checks.
- [ ] Receive through the ordinary PR process and verify postmerge originals.
