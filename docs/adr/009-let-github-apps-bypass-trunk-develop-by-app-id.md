---
status: Accepted
date: 2026-12-01
scope: [AGENTS.md, README.md, main.tf, tests/, variables.tf]
summary: A develop_bypass_app_ids input lists the App IDs of GitHub Apps that may always bypass trunk-develop beside the Admin role, only for an App that pushes a release's back-merge; never a slug resolved through the github_app data source, a free-form bypass-actor list, or a bypass on trunk-main or tags-release.
revisit-when: Terraform authenticates with a credential that GitHub's /apps/{slug} endpoint answers for a private App; a repo needs a bypass actor on trunk-develop that isn't a GitHub App; an App needs the bypass for anything but a release back-merge; a release workflow needs to bypass trunk-main or tags-release.
---

# 009: Let GitHub Apps Bypass trunk-develop by App ID

## Context

The module's `trunk-develop` lets the Admin role bypass it, and nothing
else. phx-claude-siat's release workflow back-merges `main` into `develop`
as its release App, `phx-claude-siat-releaser` (App ID 4451198). Its
hand-made `trunk-develop` lists that App as a bypass actor beside the Admin
role. Adopting the repository would update that ruleset in place to the
module's, dropping the App's bypass, and GitHub would then refuse the
workflow's push. Keeping a hand-made ruleset beside the module's doesn't
help, since a push must satisfy every ruleset on the branch.

[ADR 008][] planned the release App as "one existing shared App, passed in
by slug". That App is private, and the provider's `github_app` data source
resolves a slug through `GET /apps/{slug}`. On 2026-12-01 that call
returned 404 for `phx-claude-siat-releaser` with the OAuth token
`gh auth token` returns, which the provider uses, while it resolved the
public `renovate` App (ID 2740) in the same plan.

## Options

### Option 1: Do nothing

**Pros:** `trunk-develop` stays the same in every repository.
**Cons:** phx-claude-siat can't adopt the module without losing its
automated back-merge.
**Risks:** None beyond that.

### Option 2: An input listing App IDs (Accepted)

`develop_bypass_app_ids`, a list of numbers that defaults to empty, adds
each App to `trunk-develop`'s bypass actors with the `Integration` actor
type and `always` mode.

**Pros:** It names only GitHub Apps, so a caller can't widen the bypass to
a team, a role or a deploy key.
**Cons:** A number in the caller's root says less than a slug, so it needs
a comment naming the App.
**Risks:** `always` exempts the App from every rule in `trunk-develop`, not
only the pull request and `gate`, so anyone holding the App's key can also
force-push or delete `develop`. A wrong ID grants all that to some other
App, which would still need installing on the repository to push.

### Option 3: An input taking App slugs, resolved by the `github_app` data source

**Pros:** The caller names the App by its readable slug.
**Cons:** The lookup fails for a private App with the provider's token, and
the one release App the account has is private.
**Risks:** Every plan fails at refresh.

### Option 4: An input taking free-form bypass actors

A list of objects, each with an actor ID, actor type and bypass mode.

**Pros:** It covers any actor GitHub supports.
**Cons:** A caller can admit an actor that isn't an App, such as a team or
the Write role, and the module can no longer say who bypasses `develop`.
**Risks:** A loosened bypass reaches review as an ordinary input change in
a dependent's root, where nothing flags it as weakening the standard.

### Option 5: Option 2, with deletion and force-push moved to a second `develop` ruleset that nothing bypasses

**Pros:** A leaked App key can't rewrite or delete `develop`.
**Cons:** A third branch ruleset, which every dependent plans as a new
resource beside an in-place update dropping two rules from `trunk-develop`.
**Risks:** The Admin role, which needs the bypass for corrections, loses it
for force-pushes too, unless the second ruleset also lists it.

## Decision

Option 2. It admits Apps and nothing else, for the one case there is: an
App pushing a back-merge. The input is a list rather than a single ID, so a
second App never means a breaking change to the input's type. Option 3
can't work with the provider's token, and Option 4 gives away the guarantee
that only the Admin role and named Apps bypass `develop`. Option 5 guards
against a leaked key, a risk phx-claude-siat already carries through its
hand-made ruleset, at the cost of a new ruleset in every repository.
`trunk-main` and `tags-release` take no such input: a release workflow
merges into neither, and only creates tags, which `tags-release` doesn't
restrict.

## Consequences

- The module's next release is a minor release. Its notes say the input has
  no effect on a private repository, which gets no rulesets.
- A caller identifies an App by its App ID, not its installation ID,
  readable from an existing ruleset's bypass list or the App's settings
  page, and names the App in a comment.
- The provider compares bypass actors sorted by actor ID, so the order a
  live ruleset lists them in never shows as drift.
- The validation rejects a duplicate ID, which GitHub would refuse at apply.
- A scratch plan of phx-claude-siat's adoption with
  `develop_bypass_app_ids = [4451198]` imported both trunk rulesets with no
  change (2026-12-01). Its `tags-release` gains `update`, which the release
  workflow never needs, since it only creates tags.
- Installing the App on the repository stays manual, for the reason ADR 008
  gives for Renovate: GitHub's installation endpoints reject the token the
  provider uses.
- Whether every repository shares one release App, as ADR 008 planned, or
  each has its own, as phx-claude-siat does, is left to the caller.
- This repository's own root passes no App, so its plan shows no changes.

[ADR 008]: 008-share-the-github-repo-standard-as-a-versioned-module-with-rulesets-on-public-repos-only.md
