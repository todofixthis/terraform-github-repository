---
status: Accepted
date: 2026-12-12
scope: [.github/workflows/, AGENTS.md]
summary: gate passes only when the Actions API reports every other job in its own run attempt as success or skipped, beside a check that every needs.*.result is success or skipped; never on needs.*.result alone, which passed a matrix whose macOS leg was cancelled before it got a runner.
revisit-when: GitHub documents needs.<job>.result as reporting a matrix leg cancelled before it got a runner; the workflow gains a job that gate must not wait for; the job check fails gate on a run whose jobs all concluded success or skipped.
---

# 010: Check Every Job in the Run Before Gate Passes

## Context

`gate` is the only check the trunk rulesets require. It needs every other
job, and fails when `needs.*.result` contains `failure` or `cancelled`.

On 2026-12-01, the first two attempts of [run 46713040519][] (PR #22)
cancelled the `scripts (macos-latest)` matrix leg after about 15 minutes in
the queue. The leg never got a runner and ran no steps. `gate` passed both
times, so `needs.scripts.result` was neither `failure` nor `cancelled`. The
Actions API reported the leg as `cancelled`, and the run itself concluded
`failure`, but nothing required the run's own result.

A probe on 2026-12-12 ([run 48905906372][]) gave a matrix job
`timeout-minutes: 1` and two legs: one ran `sleep 150`, the other passed.
The timed-out leg was cancelled, `toJSON(needs)` showed
`"probe": {"result": "cancelled"}`, and `gate` failed. So `needs` reports a
leg cancelled after it started, but the 2026-12-01 run shows it can miss
one cancelled before it got a runner, which a probe can't trigger on
demand. GitHub doesn't document how `needs.<job>.result` combines a
matrix's legs.

## Options

### Option 1: Do nothing

**Pros:** No change.
**Cons:** A PR can merge on a run in which a required job never ran.
**Risks:** A real failure in that leg, hidden behind a queue cancel, goes
unnoticed.

### Option 2: Also check every job through the Actions API (Accepted)

`gate` lists the jobs of its own run attempt and fails unless each one but
itself concluded `success` or `skipped`. It waits up to 20 seconds while
any job hasn't yet shown as completed. Its `needs` check
changes from failing on `failure` or `cancelled` to passing only on
`success` or `skipped`, so an undocumented result fails too.

**Pros:** It reads the result GitHub records for each leg, which doesn't
depend on how `needs` combines a matrix.
**Cons:** The workflow needs `actions: read`, and `gate` makes an API call.
**Risks:** An API error fails `gate`, so an outage blocks merges rather
than letting them through.

### Option 3: Replace the matrix with one job per OS

**Pros:** `needs` reports each leg's own result.
**Cons:** The steps are duplicated or moved to a reusable workflow, and
every later matrix needs the same treatment.
**Risks:** It relies on `needs` reporting a job cancelled before it got a
runner, which the evidence above doesn't show either way.

### Option 4: Pass `needs` only on `success` or `skipped`, with no API call

**Pros:** No permission change and no API call.
**Cons:** It still trusts `needs` to report the cancelled leg.
**Risks:** If `needs` combined that leg into `success`, which the evidence
can't rule out, nothing changes.

## Decision

Option 2. It checks the record that showed the cancelled leg, rather than
inferring it from `needs`, and it covers any matrix added later. Option 3
moves the problem without confirming it goes away, and Option 4 may not
move it at all, though its check costs nothing beside Option 2's, so
`gate` runs both. A failing API call fails closed.

## Consequences

- The workflow's `permissions` gains `actions: read`.
- Every job must stay in `gate`'s `needs`. A job outside it can still be
  running when `gate` lists the jobs, and fails `gate` because it hasn't
  concluded yet.
- The job check skips itself by the job name `gate`, which the rulesets
  also require, so the job must keep that name.
- A cancelled leg that never got a runner, or an API error or slow job
  list in the job check, now fails `gate` without any fault in the PR.
  AGENTS.md's CI failures section tells an agent, on any PR, to rerun the
  failed jobs once before reporting it.
- The job check was run locally against real runs before it shipped: it
  fails the first two attempts of run 46713040519, naming the macOS leg,
  and passes PR #21's run.
- cookiecutter-py's `gate`, and the one its template gives generated
  projects, use the same `needs` check over matrix jobs, so they share the
  hole. Fixing them is that repository's decision.

[run 46713040519]: https://github.com/todofixthis/terraform-github-repository/actions/runs/46713040519
[run 48905906372]: https://github.com/todofixthis/terraform-github-repository/actions/runs/48905906372
