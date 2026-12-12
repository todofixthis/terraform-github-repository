---
status: Accepted
date: 2026-12-12
scope: [.github/workflows/, AGENTS.md]
summary: gate passes only when every needs.*.result is success or skipped, and no job gate needs is a matrix, so CI runs on ubuntu-latest alone; never a matrix job, such as a macOS leg, unless gate also reads each job's own conclusion, since needs passed a matrix whose leg was cancelled before it got a runner.
revisit-when: A job gate needs has to run on more than one runner or configuration; GitHub documents needs.<job>.result as reporting a matrix leg cancelled before it got a runner; a run concludes failure or cancelled while gate passes; a macOS-only break in the infra-plan script reaches develop.
---

# 010: Keep CI Matrix-Free and Pass Gate Only on Success or Skipped

## Context

`gate` is the only check the trunk rulesets require. It needs every other
job, and failed only when `needs.*.result` contained `failure` or
`cancelled`.

On 2026-12-01, the first two attempts of [run 46713040519][] (PR #22)
cancelled the `scripts (macos-latest)` matrix leg after about 15 minutes in
the queue. The leg never got a runner and ran no steps. `gate` passed both
times, so `needs.scripts.result` was neither `failure` nor `cancelled`,
leaving `success` or `skipped`, the other two documented values. Which one
isn't known, since `gate` printed nothing. The Actions API reported the leg
as `cancelled`, and the run itself concluded `failure`, but nothing required
the run's own result.

A probe on 2026-12-12 ([run 48905906372][]) gave a matrix job
`timeout-minutes: 1` and two legs: one ran `sleep 150`, the other passed.
The timed-out leg was cancelled, `toJSON(needs)` showed
`"probe": {"result": "cancelled"}`, and `gate` failed. So `needs` reports a
leg cancelled after it started, but can miss one cancelled before it got a
runner, which a probe can't trigger on demand. GitHub doesn't document how
`needs.<job>.result` combines a matrix's legs.

`scripts` was the only matrix, with a macOS leg beside the Linux one. The
job lints and tests `scripts/infra-plan/infra_plan.py`, which is
standard-library Python run by uv, calling only `git`, `gh` and
`terraform`. Its tests run no platform-specific code. Over the latest
attempts of the 25 runs before 2026-12-12, no macOS leg caught a fault the
Linux leg missed.

## Options

All of Options 2 to 4 change `gate`'s check to pass only on `success` or
`skipped`, so a result GitHub doesn't document fails rather than passes.
That costs nothing and doesn't rank them.

### Option 1: Do nothing

**Pros:** No change.
**Cons:** A PR can merge on a run in which a required job never ran.
**Risks:** A real failure in that leg, hidden behind a queue cancel, goes
unnoticed.

### Option 2: Drop the macOS leg, leaving no matrix (Accepted)

**Pros:** It removes the only shape in which `needs` was seen to pass a
cancelled job, with less workflow than it had.
**Cons:** CI no longer runs the script on macOS, where the maintainer runs
it.
**Risks:** A macOS-only break merges unseen, and surfaces when the
maintainer next runs the script or its pre-push hook.

### Option 3: Keep the matrix, and have `gate` read each job's conclusion through the Actions API

**Pros:** It catches a cancelled leg whatever `needs` reports, and covers
any matrix added later.
**Cons:** About 25 more lines: `actions: read`, a retry while the job list
catches up, and `gate` skipping itself by name.
**Risks:** An API error or slow job list fails `gate` on a good run.

### Option 4: Keep the matrix, with the stricter `needs` check alone

**Pros:** The smallest change.
**Cons:** On #22, `needs` was `success` or `skipped`, both of which pass.
**Risks:** The same hole stays open.

## Decision

Option 2. Option 4 doesn't close the hole, and Option 3 closes it at the
cost of a moving part that `gate` must keep working. The macOS leg is what
needs Option 3, and it hasn't caught anything Linux wouldn't.

A macOS-only break can merge to `develop`, since `scripts/` isn't an infra
path and a cloud session runs no pre-push hook. It surfaces as a crash at
the maintainer's next push or plan. A break that runs but miscomputes the
infra hash still can't merge an infra change unplanned: CI's `infra-plan`
job recomputes the hash on Linux and finds no matching plan comment.

A job with no matrix has one result, which `needs` should pass on directly.
That's inferred, not measured on a job cancelled before it got a runner,
and #22 can't show whether the matrix or the missing runner caused it.
Either way, dropping macOS removes the runner pool that queued out. `gate`
now prints every job's `needs` result, so a recurrence shows what `needs`
reported.

## Consequences

- `scripts` runs on `ubuntu-latest` alone.
- A job that needs more than one runner or configuration reopens this
  decision. That job, or `gate`, would need Option 3's check.
- A run that concludes `failure` or `cancelled` while `gate` passes also
  reopens it. AGENTS.md's CI failures section tells an agent to report one,
  with `gate`'s printed results, and to rerun a job cancelled before it ran
  any step once before reporting it.
- The infra-plan tests' golden hashes no longer prove the hash is the same
  on macOS. A Mac-posted plan comment that CI doesn't match is now the
  first sign of that.
- cookiecutter-py's `gate`, and the one its template gives generated
  projects, fail on `failure`, `cancelled` or `skipped`, over matrix jobs
  testing several Python versions. They would have caught #22 if `needs`
  reported `skipped`, and need Option 3 only if it reported `success`.
  That's that repository's decision.

[run 46713040519]: https://github.com/todofixthis/terraform-github-repository/actions/runs/46713040519
[run 48905906372]: https://github.com/todofixthis/terraform-github-repository/actions/runs/48905906372
