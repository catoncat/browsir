# vNext Cutover Record

> date: 2026-05-27
> old repo: `catoncat/browsir`
> vNext repo: `catoncat/Snowy`
> status: old mainline enters maintenance / reference mode after vNext Level 2 acceptance

## Decision

Browser Brain Loop vNext is the accepted replacement candidate for this old browser extension mainline.

New replacement work should start from `catoncat/Snowy`, not by extending this repository's legacy plugin/runtime surface by default. This repository remains useful for:

- behavior reference and rollback archaeology
- maintenance of already deployed old-mainline behavior
- comparing old runtime details during vNext follow-up work

## Evidence

The vNext repository recorded the release/cutover evidence in:

- `docs/release-cutover-decision-packet-2026-05-27.md`
- `docs/level-2-cutover-acceptance-2026-05-27.md`
- `docs/level-2-uat-scenario-2026-05-27.md`
- `docs/cutover-readiness-criteria.md`

Current accepted vNext main state:

- repo: `git@github.com:catoncat/Snowy.git`
- PR #2: accepted repo-side Level 2 evidence pack
- PR #3: fixed the cutover rollback timestamp drift blocker
- PR #4: recorded release execution evidence
- accepted main commit after PR #4: `39d51f2b2dbea22fbe0c9faaa6cce7b9b92a144f`
- final cutover gate command: `bun run release:cutover:status`
- final cutover gate result: `ok: true`
- final gate coverage: acceptance docs, extension build, real Chromium MV3 smoke, repo-wide check, live queue, active leases
- live queue entries: `0`
- active leases: `0`
- blockers: `0`

Local release artifact produced during the vNext release pass:

- artifact: `.ml-cache/release-artifacts/browser-brain-loop-next-mv3-247b2fa.zip`
- SHA256: `842fb6e248dbc04502cf7ea446e0f9eb4bdd85af60a370907e88498dbae7ab2f`
- manifest: `Browser Brain Loop Next`, MV3, version `0.0.1`

## Operating Rule

Do not treat this old repository as the default place to continue feature work for the replacement product.

When a future task touches this repository:

1. Confirm whether it is old-mainline maintenance, rollback, or reference work.
2. If it is replacement-product work, move it to `catoncat/Snowy` unless the user explicitly says otherwise.
3. If this repository's main worktree is dirty, use an isolated worktree before writing.
4. Do not backfill vNext deferred breadth into this old repo just because vNext queue is empty.

This record does not upload to Chrome Web Store or perform any external deployment by itself. It closes the repo-routing side of the cutover: the old mainline is no longer the default engineering target for Browser Brain Loop replacement work.
