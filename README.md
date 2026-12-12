# terraform-github-repository

A Terraform module that creates a GitHub repo with the standard configuration of todofixthis projects, pushes its first commits, and applies its branch and tag rulesets (public repos only). It can also adopt an existing repo (see [Adopting an existing repo](#adopting-an-existing-repo)).

## What it configures

- **Merging:** merge commits only, titled from the PR title and described from its body. Branches are deleted on merge; auto-merge and the "Update branch" button are off.
- **Features:** issues on; wiki, projects and discussions off.
- **Security:** secret scanning and push protection on for public repos; Dependabot alerts on; Dependabot security updates off (Renovate opens update PRs).
- **Branches:** `develop` is the default. `trunk-develop` and `trunk-main` block deletion and force-pushes, and require a PR with resolved threads and a passing, up-to-date `gate` check. The Admin role, and any GitHub App in `develop_bypass_app_ids`, can bypass `trunk-develop`; nothing bypasses `trunk-main`.
- **Tags:** `tags-release` blocks deleting or moving any tag.
- **Private repos:** from v1.2.0, no rulesets, since GitHub Free refuses them on a private repo, even reads ([ADR 008](docs/adr/008-share-the-github-repo-standard-as-a-versioned-module-with-rulesets-on-public-repos-only.md)). The first apply after it goes public creates them, so its `gate` job (see [Usage](#usage)) must exist by then.
- **Destroy:** archives the repo rather than deleting it, after removing its rulesets and alert settings. The archived repo keeps its name, so applying again with the same `name` fails until you unarchive and `terraform import` it.

## Usage

```hcl
terraform {
  required_providers {
    github = {
      source  = "integrations/github"
      version = "~> 6.0"
    }
  }
}

provider "github" {
  owner = "todofixthis"
}

module "repository" {
  source = "github.com/todofixthis/terraform-github-repository?ref=v1.3.0"

  description = "A short description of the project"
  name        = "my-project"
}
```

Declare `integrations/github` in your root module as above; without it Terraform assumes `hashicorp/github`.

Before the first apply:

- **Branches.** The push step pushes `develop` and `main` from the checkout containing your root module (or `local_path`), but only those the remote doesn't have yet, so both local branches must exist. From a `main`-only checkout, run `git branch develop main` first.
- **Remote.** If the checkout has no `origin`, the push step adds the new repo's SSH URL. An existing `origin` wins, so check it points at the repo being created.
- **Credentials.** The provider uses `GITHUB_TOKEN`, or `gh auth token` when that's unset. The push uses your own git SSH credentials.
- **A `gate` job.** Both trunk rulesets require a check named `gate` from GitHub Actions, and nothing bypasses `trunk-main`. Ship a workflow with a job of that name, or nothing can merge into `main`.

After the first apply:

- **Renovate.** If Renovate is installed for selected repositories only, add the new repo at <https://github.com/settings/installations> → Renovate → Configure → Repository access. The module can't do it: GitHub's installation endpoints reject the OAuth token `gh` uses, even for reads, so managing it in Terraform would need a PAT (untested) for every plan.
- **A release App.** If `develop_bypass_app_ids` names an App, install it on the new repo from the App's settings. The module can't, for the same reason as Renovate.
- **Watching.** Unless the new repo already shows as watched, click Watch → All Activity on it. The module leaves this out by design: a watch belongs to a person, not the repo ([ADR 005](docs/adr/005-keep-personal-preferences-out-of-the-module.md)).

| Input | Default | Notes |
|---|---|---|
| `name` | — | Repository name |
| `description` | — | Repository description |
| `develop_bypass_app_ids` | `[]` | GitHub Apps that may bypass `trunk-develop`, such as a release App pushing its back-merge. Give each App's App ID, shown on its settings page or in an existing ruleset's bypass list, not its installation ID or client ID. Slugs don't work: GitHub won't resolve a private App's slug ([ADR 009](docs/adr/009-let-github-apps-bypass-trunk-develop-by-app-id.md)). Has no effect on a private repo, which gets no rulesets. |
| `homepage_url` | `null` | |
| `topics` | `[]` | |
| `visibility` | `"public"` | `"public"` or `"private"`. Private repos skip the rulesets, secret scanning and push protection. |
| `local_path` | root module directory | Any path inside the checkout to run `git push` from |

Outputs: `html_url`, `http_clone_url`, `ssh_clone_url`.

Going from private to public takes two steps, because the provider can't do it in one apply: run `gh repo edit <owner>/<name> --visibility public --accept-visibility-change-consequences`, then, straight away, set `visibility = "public"` (or remove it) and plan and apply, which also creates the rulesets. Until then the repo is public with no rulesets or secret scanning. Leave it `"private"` and the plan flips the repo back. Going from public to private takes one apply: set `visibility = "private"`, and the plan deletes the rulesets before it changes the visibility. Never make a managed repo private with `gh repo edit` or the UI: GitHub then refuses even reads of its rulesets, so every plan fails until the repo is public again.

## Adopting an existing repo

To bring a repo that already exists under the module, import its settings rather than creating them ([ADR 006](docs/adr/006-adopt-existing-repos-by-import-pushing-only-missing-branches.md)). Adopt public repos only. A private repo would gain no rulesets, and the steps below list and import them. The todofixthis private repos stay configured by hand: they use `main` alone and take direct pushes there, which a `develop` default branch would break ([ADR 008](docs/adr/008-share-the-github-repo-standard-as-a-versioned-module-with-rulesets-on-public-repos-only.md)). The checklists under [Usage](#usage) still apply: in particular, the repo's CI needs a job named `gate`, or nothing can merge once the rulesets apply.

1. **Sync the trunk branches.** Fetch. Where the remote has both `develop` and `main`, make sure both exist locally too. A `main`-only repo gets its `develop` at step 7, pushed by the module's push step, which pushes only the branches the remote lacks. If a hand-made ruleset targets `develop` without a bypass, by name or by a pattern such as `~ALL`, it can block that push and fail the apply, so narrow it to `main` first. A ruleset on `~DEFAULT_BRANCH` doesn't, since the default is still `main` when the push runs.
2. **List the repo's rulesets:** `gh api repos/<owner>/<name>/rulesets -q '.[] | "\(.id) \(.name) \(.target)"'`. For each branch ruleset, also list who can bypass it: `gh api repos/<owner>/<name>/rulesets/<id> -q '.bypass_actors'`. An `Integration` actor is a GitHub App, and its `actor_id` is the App ID that step 4 needs.
3. **Add `import` blocks** to the root module, beside the `module` block. Import each hand-made ruleset under the module address it most resembles, so the apply that takes it over also rewrites it and a branch already protected stays protected. A ruleset covering both trunk branches becomes the trunk it protects today: `trunk["main"]` for a `main`-only repo, otherwise `trunk["develop"]`. The module creates the other, which leaves that branch unprotected only until the same apply creates it. Leave out any address with no ruleset to import, and the module creates it.

   ```hcl
   import {
     id = "my-project"
     to = module.repository.github_repository.this
   }

   import {
     id = "my-project"
     to = module.repository.github_repository_vulnerability_alerts.this
   }

   import {
     id = "my-project"
     to = module.repository.github_repository_dependabot_security_updates.this
   }

   import {
     id = "my-project"
     to = module.repository.github_branch_default.this
   }

   import {
     # <repo>:<ruleset id>, from step 2
     id = "my-project:12345678"
     to = module.repository.github_repository_ruleset.trunk["develop"]
   }

   import {
     id = "my-project:12345679"
     to = module.repository.github_repository_ruleset.trunk["main"]
   }

   # Only where the repo already has a tag ruleset. Before v1.2.0 the address
   # has no [0]
   import {
     id = "my-project:12345680"
     to = module.repository.github_repository_ruleset.tags_release[0]
   }
   ```

4. **Set the module's inputs to match the repo.** `visibility` defaults to `"public"`, which suits the public repos adoption is for. Set `description`, `homepage_url` and `topics` to the repo's current values, unless you mean to change them: the plan overwrites them with the inputs. If an App can bypass the repo's `develop` ruleset, such as a release App pushing its back-merge, pass its ID in the `module` block's `develop_bypass_app_ids`, or the plan removes its bypass. Name the App in a comment on the line before:

   ```hcl
   # phx-claude-siat-releaser, which pushes the release back-merge
   develop_bypass_app_ids = [4451198]
   ```

   Any other bypass actor on `develop`, and any bypass on `main` or a tag ruleset, has no input: the plan removes it. On a `main`-only repo, an App's bypass sits on the `main` ruleset, so the apply removes it and the App's pushes to `main` stop working. Pass its ID only if its flow will push to `develop` instead, and change that flow first.
5. **Lock the provider** for every platform a plan runs on, and commit the lock. `init` records the current platform's `h1:` hash alone, so an `init` on another platform would otherwise rewrite the lock:

   ```bash
   terraform -chdir=infra/github init -input=false
   terraform -chdir=infra/github providers lock -platform=darwin_amd64 -platform=darwin_arm64 -platform=linux_amd64 -platform=linux_arm64
   ```
6. **Plan, and open the adoption PR.** Each import shows beside the changes it makes. Read the `github_repository` diff as closely as the rulesets: an unintended visibility or description change there is an ordinary update. Apart from the new push step, nothing should be created except module rulesets you didn't import, and anything replaced or destroyed means stop and check before applying. The PR targets `develop`, or `main` for a `main`-only repo, which has no `develop` yet.
7. **After it merges, apply from an up-to-date checkout:** `develop` for a repo already on both trunks. A `main`-only repo branches its `develop` from the merged `main` first, and checks just before the apply that nothing has merged since, or the push step publishes a stale `develop`:

   ```bash
   git switch main && git pull --ff-only && git branch develop main
   terraform -chdir=infra/github init -input=false
   terraform -chdir=infra/github plan -input=false
   git fetch origin && test "$(git rev-parse develop)" = "$(git rev-parse origin/main)" && terraform -chdir=infra/github apply
   ```

   If the `test` fails, `main` moved: rerun from the top with `git branch -f develop main` in place of `git branch develop main`.
8. **Check what the plan couldn't show, and delete any ruleset left over.** A hand-made ruleset you didn't import still applies alongside the module's. The provider can't manage a pull-request rule's `require_extra_approval_for_unattributed_changes`. Every trunk ruleset the module has created or rewritten so far reads `true`, a rewritten import included. Check each with `gh api repos/<owner>/<name>/rulesets/<id> -q '.rules[]|select(.type=="pull_request").parameters.require_extra_approval_for_unattributed_changes'`, and if one reads `false`, turn it back on in the ruleset's settings page: no apply touches it. Where the default branch moved to `develop`, Renovate retargets its own open PRs on its next run. Retarget any it leaves with `gh pr edit <n> --base develop`, and don't close one: Renovate then ignores that version.

Then remove the `import` blocks in a follow-up PR. Left in, a module release that renames one of these addresses would fail the repo's plan.

For worked examples of `main`-only repos, see todofixthis/cookiecutter-browser-plugin [#86](https://github.com/todofixthis/cookiecutter-browser-plugin/pull/86), whose ruleset covered both trunks and was imported as `trunk["main"]`, and todofixthis/purrductivity [#12](https://github.com/todofixthis/purrductivity/pull/12), which had no rulesets to import. Each PR's description holds its plan and after-merge steps, and [#87](https://github.com/todofixthis/cookiecutter-browser-plugin/pull/87) and [#15](https://github.com/todofixthis/purrductivity/pull/15) are their follow-ups.

## Previewing infra changes

State is local to the maintainer's machine (`infra/github/terraform.tfstate`, gitignored, backed up by hand), so CI can't plan. `scripts/infra-plan/infra_plan.py` (needs [uv](https://docs.astral.sh/uv/)) plans on your machine and posts the plan to the branch's PR. On PRs into `develop`, CI's `infra-plan` job fails until a plan comment from an owner or collaborator matches the PR's current infra files.

Run `git config core.hooksPath .githooks` once per clone, and the pre-push hook runs the script whenever a push of the checked-out branch changes the infra files. The script can only post to an existing PR, so on a new branch: push, open the PR, then run `scripts/infra-plan/infra_plan.py` yourself. For a PR you didn't push (Renovate, a cloud agent), run `gh pr checkout <n>` then `scripts/infra-plan/infra_plan.py`.

After an infra PR merges, run `terraform -chdir=infra/github apply` from an up-to-date `develop`.

## Rolling out a release

Every repo using the module keeps its state on the maintainer's machine, and its CI runs no plan, so nothing stops a module bump merging without a plan or sitting unapplied after it merges ([cookiecutter-py ADR 025](https://github.com/todofixthis/cookiecutter-py/blob/develop/docs/adr/025-ship-github-settings-as-terraform-planned-by-hand.md)). That's deliberate: a person reviews every change to a repo's GitHub settings. This repo needs nothing more, since its own config follows the module through `source = "../.."` and was applied when each infra PR merged. When Renovate opens a provider-major PR in this repo, or a release's notes say the provider constraint moved to a new major, follow [A release that moves the provider constraint](#a-release-that-moves-the-provider-constraint) instead of steps 1 and 2. Otherwise, after publishing a release:

1. **Update the templates.** In each template repo that ships `infra/github/` (today, todofixthis/cookiecutter-py), Renovate opens a PR bumping the module pin, in `template/infra/github/main.tf.jinja` for cookiecutter-py. Its CI bakes a project and validates it against the new release. Merge it, then release the template, following that repo's AGENTS.md.
2. **Update each project.** A project gets a Renovate PR bumping its pin directly, a template-update PR carrying the new pin, or both. On each, plan from your machine:

   ```bash
   gh pr checkout <n>
   terraform -chdir=infra/github init -input=false
   terraform -chdir=infra/github plan
   ```

   Check the plan against the release notes, which list any address a `moved` block shifts. A plan that fails on an `import` address means the project kept its `imports.tf` after adopting: remove it on the same PR. If `init` rewrote `.terraform.lock.hcl`, commit it to the PR. Merge, then apply from an up-to-date `develop`:

   ```bash
   git checkout develop && git pull --ff-only
   terraform -chdir=infra/github apply
   ```

   Where a project gets both PRs, merge whichever arrives first. On its next run Renovate closes the direct bump once the pin is current, and a template update landing on a different version conflicts on the pin's line: keep the higher version.
3. **Check nothing was missed.** This lists every repo whose default branch pins the module, in `infra/github/main.tf` or a template's `template/infra/github/main.tf.jinja`, flagging any pinned behind the latest release:

   ```bash
   latest=$(gh api repos/todofixthis/terraform-github-repository/releases/latest -q .tag_name)
   for r in $(gh repo list todofixthis --no-archived --limit 200 --json name -q '.[].name'); do
     for f in infra/github/main.tf template/infra/github/main.tf.jinja; do
       ref=$(gh api "repos/todofixthis/$r/contents/$f" -H 'Accept: application/vnd.github.raw' 2>/dev/null | rg -o 'terraform-github-repository\?ref=(v[0-9.]+)' -r '$1')
       if [ -n "$ref" ]; then
         echo "$r $ref$([ "$ref" = "$latest" ] || echo " (behind $latest)")"
       fi
     done
   done
   ```

   A repo flagged behind with no open bump PR usually means Renovate hasn't run there yet, or can't reach it: check the repo's Dependency Dashboard issue, and its access at <https://github.com/settings/installations>.

   A bump merged but never applied only shows in a plan. With each project checked out under one directory (`~/Documents` below), this plans every checkout that holds state, naming the branch each is on:

   ```bash
   for d in ~/Documents/*/infra/github; do
     [ -f "$d/terraform.tfstate" ] || continue
     repo=${d%/infra/github}
     branch=$(git -C "$repo" branch --show-current)
     terraform -chdir="$d" init -input=false >/dev/null 2>&1
     terraform -chdir="$d" plan -detailed-exitcode -input=false -lock=false >/dev/null 2>&1
     case $? in
       0) echo "$repo ($branch): applied" ;;
       2) echo "$repo ($branch): CHANGES PENDING, review and apply" ;;
       *) echo "$repo ($branch): plan failed, run it by hand" ;;
     esac
   done
   ```

   It reports only what's checked out with state, so match every project from the pin check against a line here: a missing one hasn't been checked. A result means something only for a checkout on an up-to-date `develop`. A repo reported as pending needs its plan reviewed and applied as in step 2.

### A release that moves the provider constraint

A new provider major starts in this repo, whose Renovate blocks no majors: it opens a PR raising the provider constraint in both `versions.tf` and `infra/github/main.tf`, which needs this repo's usual plan comment before it merges. Land it, adjusting the module if the new major needs it, then release, with notes saying the constraint moved.

Each project's own root module pins the provider too (`~> 6.0` in the template's `main.tf.jinja`), and Renovate never offers a provider major there, so a direct module bump alone fails `init`. Then:

1. In the template, raise the provider constraint in `template/infra/github/main.tf.jinja` on the same PR as the module bump, then release the template. Raise it by hand: the template repo's own Renovate config blocks provider majors, so the constraint never moves without a module pin that needs it.
2. In each project, close the direct module-bump PR and take the template update, which moves both lines. Plan it with `terraform -chdir=infra/github init -input=false -upgrade`, which rewrites the lock for the new provider, then `plan`. Commit the new lock to the PR, then merge and apply as in **Update each project** above.
