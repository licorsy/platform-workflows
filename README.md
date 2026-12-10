# platform-workflows

[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/licorsy/platform-workflows/badge)](https://securityscorecards.dev/viewer/?uri=github.com/licorsy/platform-workflows)

Platform-level CI/CD and workflow automation for licorsy repos.

Branch taxonomy: `develop` -> `staging` -> `main` (see [git-governance](https://github.com/licorsy/git-governance)).

License: MIT.

## Reusable workflows

**Availability.** `uses: ...@v1` resolves to whatever the floating `v1` tag points at, which
is **not** automatically the tip of `main` — it moves only when a promotion explicitly cuts a
release and re-points it, so a change merged to `develop` (for example the `secret-scanning`
permissions from #35) reaches callers only after that promotion. This README does not pin which
release `v1` is at; `git ls-remote --tags https://github.com/licorsy/platform-workflows` shows it,
and `release-integrity.yml` checks on a schedule that `v1` has not fallen behind `main`.

Call these at **job level** (`jobs.<id>.uses: ...`) — they are `workflow_call` reusable
workflows, not composite actions, so they cannot be invoked as a step inside another job.

### `ci-docs.yml`

Runs [docs-governance](https://github.com/licorsy/docs-governance) against the caller repo.

```yaml
jobs:
  ci-docs:
    uses: licorsy/platform-workflows/.github/workflows/ci-docs.yml@v1
    with:
      base-sha: ${{ github.event.pull_request.base.sha }}
```

Callers only need this job if they use `.docgov.config.js`. Don't gate it with
`if: hashFiles(...)` — `hashFiles()` is not a recognized function in a job-level `if:`
condition (only inside steps, after checkout), and using it there breaks the entire
caller workflow's parsing. If you need a conditional call, gate on something evaluable
at job level instead (e.g. a repo variable or `github.event` field).

### `ci-security.yml`

Two jobs: `dependency-review` (gated to PRs targeting `staging`/`main`) and `secret-scanning`
via [gitleaks](https://github.com/gitleaks/gitleaks-action).

`GITLEAKS_LICENSE` is **required for organization-owned repos**: without it `gitleaks-action`
stops with `[<org>] is an organization. License key is required.` Personal-account repos don't
need one. Get a free key at [gitleaks.io](https://gitleaks.io), set it once as an org-level
`GITLEAKS_LICENSE` secret, and pass it through with `secrets: inherit` so every caller picks it
up without repeating the key per repo.

**Private callers on GitHub Free** need three more things (issue #35):

- **The secret at repository level.** On GitHub Free, org secrets do not reach private repos,
  so the org-level key arrives empty there. Set the same `GITLEAKS_LICENSE` on the private repo.
- **`dependency-review: false`.** Dependency review needs the dependency graph with GitHub
  Advanced Security, which a private repo on GitHub Free cannot enable, so the job fails with
  "Dependency review is not supported on this repository" on every promotion PR. Pass
  `with: { dependency-review: false }` to skip it; the default (`true`) keeps it everywhere else.
- **`pull-requests: read` on the calling job.** `gitleaks-action` lists the PR's commits, and a
  private repo refuses that call without this permission (public repos answer it
  unauthenticated, which is why public callers never see the failure). The `secret-scanning`
  job declares it, but a called workflow can only keep or reduce what the caller's token
  carries, never raise it. With the restricted default token (`contents`/`metadata`/`packages`
  read), the caller must grant it on the calling job, as in the example below. Granting it there
  is harmless for public callers.

This is the description other repos' `pr-checks.yml`/`ci-security.yml` comments point back to.

```yaml
jobs:
  ci-security:
    uses: licorsy/platform-workflows/.github/workflows/ci-security.yml@v1
    permissions:          # required on private repos with the restricted default token
      contents: read
      pull-requests: read
    # with:
    #   dependency-review: false   # private repo on GitHub Free (no Advanced Security)
    secrets: inherit
```

### `governance-compliance.yml`

Checks that the caller carries the six artifacts that define "compliant" in
[licorsy/.github](https://github.com/licorsy/.github)'s `docs/org-governance-adoption.md`:
`AGENTS.md`, `CLAUDE.md`, `.pre-commit-config.yaml`, `.github/workflows/pr-checks.yml`,
`.docgov.config.js`, and `.claude/settings.json`. That document is the source of truth for
the list; this workflow is a mechanical reading of it, not a second definition.

```yaml
jobs:
  governance-compliance:
    uses: licorsy/platform-workflows/.github/workflows/governance-compliance.yml@v1
```

**Advisory by default** — it reports missing artifacts in the job summary and passes. A
repository can legitimately be mid-adoption, and a hard failure would make this the thing
that blocks work rather than the thing that reports on it. Once a repository is expected to
stay compliant, pass `strict: true` to fail instead:

```yaml
jobs:
  governance-compliance:
    uses: licorsy/platform-workflows/.github/workflows/governance-compliance.yml@v1
    with:
      strict: true
```

It is a **presence** check, not a content check, and deliberately so. What each file must
*say* is already enforced where it lives — `pre-commit` and `docgov` run against the caller's
own config — and re-checking it here would fork those rules by workflow. What nothing else
catches is a repository that simply never received one of the files, which is what happened
before `init-governance.sh` learned to write `.claude/settings.json`.

**Self-only today.** The only caller is this repository's own `pr-checks.yml`, which runs it
against itself in `strict` mode. No other repository calls it: the plugins and the template
receive five of the six artifacts from `git-governance`'s `init-governance.sh` and the sixth,
`.docgov.config.js`, from `docgov init`. It is the reusable form for a repository adopted
*outside* that scaffold, where nothing else guarantees the files exist.

### `release-integrity.yml`

Answers one question: **does what consumers receive match what is on `main`?** For a
Claude Code plugin that isn't obvious — consumers install by marketplace name from the
default branch and get a new copy only when `plugin.json`'s `version` changes, so work merged
to `main` without a bump and its release keeps serving the previous copy silently.

```yaml
on:
  schedule: [{ cron: '<minute> <hour> * * *' }]  # pick your own offset — see below
  release: { types: [published] }                # runs right after each release
  workflow_dispatch: {}

jobs:
  release-integrity:
    uses: licorsy/platform-workflows/.github/workflows/release-integrity.yml@v1
```

Each caller should use its own cron offset rather than copying this repo's own
(`17 6 * * *`, used by `release-integrity-self.yml`) — every repo running the same slot means
they'd all compete for runner capacity and land in the same drift-detection window instead of
spreading it across the day.

Inputs: `major-tag` (default `v1`), `version-file` (default `.claude-plugin/plugin.json`; set
empty to compare only the floating tag against `main`), and `changelog-file` (default
`CHANGELOG.md`; set empty to skip the fourth check below — a missing file is already a no-op,
not a failure, since no repository calling this workflow carries one yet).

It catches four failure modes, each of which has happened or nearly happened somewhere in
this organization:

1. `main` moved and nobody tagged — the original incident, in this repository, seven commits
   past `v1.1.0`.
2. Tagged, but the floating tag wasn't moved — semver tag right, consumers stale.
3. `git tag -f v1 v1.4.0` points the floating tag at the **tag object** rather than the
   commit. `git rev-list -n1 v1` still resolves correctly, so it looks fine.
4. Sha-only, and therefore invisible to the three above: a tag lands on a commit whose
   `CHANGELOG.md` `[Unreleased]` section is not empty — correct about *where* it points, wrong
   about *what* it claims to contain. Only checked once modes 1–3 already found nothing wrong.

**Scheduled plus `release: published`, not on push to `main`** — tagging happens *after* the
merge, so a push-triggered run would fail every release by construction and train everyone to
ignore it. `release: published` fires at the end of the release flow (`/promote-window` tags,
moves the floating tag, then publishes the GitHub Release), so it checks the release the moment
it exists. A promotion to `main` with no release at all is caught by the next scheduled run.

**GitHub disables scheduled workflows after 60 days without activity** on the default branch
of a public repository. The workflow then shows `disabled_inactivity` and stops running
without any notice — between October and November 2026 that silenced this check, and
Scorecard, in four repositories whose last runs had failed. Check with
`gh workflow list --all` (look for `disabled_inactivity`), and re-enable with
`gh workflow enable "<name>"`. The `release` trigger keeps the check running at each release,
but only commits to the default branch reset the 60-day clock.

Note on mode 3: it has to be read off the tag's immediate target via `git cat-file tag`.
`^{}` peels recursively and always lands on a commit, so a check written against it can
never fire — which is exactly what the first version of this check did, and what testing
caught.

### `release.yml` (deprecated)

**Deprecated since 2026-11-28 (#43); do not add callers.** Reusable semantic-release workflow
(Node 24 + `cycjimmy/semantic-release-action` v8.1.4) for repos with a `package.json`-based release setup.
No repository calls it, and none uses semantic-release: the plugins cut releases by tag through
`git-governance`'s `/promote-window`. It stays only until its deletion is decided.

```yaml
jobs:
  release:
    uses: licorsy/platform-workflows/.github/workflows/release.yml@v1
```

Do not pass `GITHUB_TOKEN` through `secrets:` here. It is a reserved name that a
called workflow receives automatically, and naming it explicitly — on either side
of the call — makes the workflow file invalid. An invalid workflow file is not a
quiet failure: GitHub emits a red startup-failure run on every push to every
branch until it is corrected.

## Versioning

Tags follow the same convention as `git-governance`/`docs-governance`: a semver tag (e.g.
`v1.0.0`) plus a floating major tag (`v1`) that moves forward with each release. Pin `uses:`
references to the floating `v1` tag.
