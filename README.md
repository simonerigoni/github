# GitHub

[![Workflow lint](https://github.com/simonerigoni/github/actions/workflows/workflow-lint.yml/badge.svg?branch=main)](https://github.com/simonerigoni/github/actions/workflows/workflow-lint.yml?query=branch%3Amain) [![Release](https://img.shields.io/github/v/release/simonerigoni/github)](https://github.com/simonerigoni/github/releases) [![License](https://img.shields.io/github/license/simonerigoni/github)](LICENSE.md) [![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](https://renovatebot.com)

## Introduction

Shared GitHub Actions workflows and Renovate config for the `simonerigoni` repos.
The reusable CI workflows cover Python projects managed with uv (`python-uv-ci.yml`) and standalone SQL linting (`sqlfluff-ci.yml`). The reusable
CD workflow is general: caller repos keep their own build, then turn on the
deploy targets they need (today, GitHub Pages).

## Reusable CI workflow: `python-uv-ci.yml`

Two jobs on `ubuntu-26.04` with a read-only token:

**checks** (20-minute timeout):

1. checks out the repo (`persist-credentials: false`)
2. installs uv with caching (`astral-sh/setup-uv`)
3. `uv lock --locked` (lock file is up to date)
4. `uv sync --locked --all-groups`
5. `ruff check` (GitHub annotations) and `ruff format --check`
6. `sqlfluff lint` (optional)
7. `pyright` (optional)
8. `pytest` with coverage; the markdown coverage report is added to the run summary

Steps 5–8 all run even if an earlier check fails, so one run shows every problem.
The job sets `ENV=github`.

**pip-audit** (15-minute timeout, on by default): exports the locked dependencies
(including dev groups, without hashes) and audits them with `pip-audit`. The
markdown report is added to the run summary. Packages missing from PyPI (for
example a CUDA build of torch) are skipped rather than failing the job; known
vulnerabilities still fail it.

**Python version:** nothing is hard-coded. uv uses the calling repo's `.python-version`
(and `requires-python`), so each repo can be on its own Python version.

### Usage

`.github/workflows/ci.yml` in a project repo:

```yaml
name: Continuous Integration

on:
  push:
    branches: [main, master]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: "0 6 * * 1"

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: simonerigoni/github/.github/workflows/python-uv-ci.yml@7b7b4a8a6bfc5c676e58119d083bd1bf43a4dcb9 # v1.5
```

The weekly `schedule` runs every Monday at 06:00 UTC so a repo nobody has
pushed to still gets a pip-audit. Cron minutes are spread per repo so the
runs do not all start at once. `cancel-in-progress` is limited to pull
requests, so a new push to `main` or `master` does not cancel an in-flight
run.

Pin the reusable workflow to a commit SHA and keep the `# v1.5` comment.
Renovate (`helpers:pinGitHubActionDigests`) keeps the SHA and the version
comment up to date. The floating `@v1` tag also works and currently points
at the same commit as `v1.5`.

Inputs (all optional):

| Input | Type | Default | Meaning |
|---|---|---|---|
| `pyright` | boolean | `true` | Run `pyright .` |
| `pytest` | boolean | `true` | Run pytest + coverage |
| `pytest-args` | string | `-v --durations=0` | Extra pytest arguments |
| `pip-audit` | boolean | `true` | Audit locked dependencies with pip-audit |
| `pip-audit-ignore` | string | `""` | Space- or comma-separated vulnerability IDs to ignore (for example `GHSA-xxxx` or `CVE-2024-xxxx`) |
| `django-secret-key` | string | `""` | Optional Django `SECRET_KEY` for pytest (test-only dummy; do not pass a production key) |
| `env-vars` | string | `""` | Optional extra environment variables for the checks job, as `KEY=VALUE` lines (see below) |
| `coverage-file` | string | `COVERAGE.md` | Path of the markdown coverage report written by pytest and added to the run summary (from v1.8) |
| `sqlfluff` | boolean | `false` | Run `uv run sqlfluff lint` |
| `sqlfluff-paths` | string | `.` | Space-separated paths passed to `sqlfluff lint` when `sqlfluff` is true |

Secrets (optional): `QUANDL_API_KEY` is exposed to the pytest step. Pass it with
`secrets: { QUANDL_API_KEY: ${{ secrets.QUANDL_API_KEY }} }` (or `secrets: inherit`).

Example with options:

```yaml
jobs:
  ci:
    uses: simonerigoni/github/.github/workflows/python-uv-ci.yml@7b7b4a8a6bfc5c676e58119d083bd1bf43a4dcb9 # v1.5
    with:
      pyright: false
      pytest-args: "-v tests"
      pip-audit-ignore: "GHSA-xxxx"
      django-secret-key: django-insecure-ci-only
    secrets:
      QUANDL_API_KEY: ${{ secrets.QUANDL_API_KEY }}
```

**Extra environment variables (`env-vars`, from v1.7):** a caller whose code reads
settings from the environment can pass them as `KEY=VALUE` lines. A step right
after checkout adds them to the checks job, so every later step of that job sees
them: `uv lock`, `uv sync`, ruff, pyright and pytest. The pip-audit job is not
affected. Blank lines and comment lines (a `#` as the first non-blank character)
are ignored, the name must be made of letters, digits and underscores and not
start with a digit, and everything after the first `=` is the value, spaces
included. A line that is not `KEY=VALUE`, or a reserved name (`ENV`, `GITHUB_*`,
`RUNNER_*`), fails the job with the line number. Use it for non-secret values
only: inputs are visible in the workflow files and the logs. For a secret, use a
named secret such as `QUANDL_API_KEY`.

```yaml
jobs:
  ci:
    uses: simonerigoni/github/.github/workflows/python-uv-ci.yml@<sha> # v1.7
    with:
      env-vars: |
        SHOP_DB_USER=shop
        SHOP_DB_PASSWORD=shop
```

**Coverage report path (`coverage-file`, from v1.8):** by default pytest writes the
markdown coverage report to `COVERAGE.md` in the repository root, and the
"Coverage summary" step adds that file to the run summary. A caller that keeps
the report elsewhere, for example `tests/COVERAGE.md`, can pass that path:

```yaml
jobs:
  ci:
    uses: simonerigoni/github/.github/workflows/python-uv-ci.yml@<sha> # v1.8
    with:
      coverage-file: tests/COVERAGE.md
```

Callers that omit it behave exactly as before.

Each project needs `ruff`, `pyright` (if enabled) and `pytest-cov` in a dependency group,
plus a pinned `[tool.ruff.lint] select` so ruff upgrades can't silently add rules.

## Reusable SQL CI workflow: `sqlfluff-ci.yml`

One job (`sqlfluff`) on `ubuntu-26.04` with a 15-minute timeout and a read-only
token, for repos that contain SQL files without a root `uv` project:

1. checks out the repo (`persist-credentials: false`)
2. installs uv (`astral-sh/setup-uv`)
3. runs `uvx --from "sqlfluff==<version>" sqlfluff lint <paths>`

### Usage

`.github/workflows/ci.yml` in a repo without a root `uv` project:

```yaml
name: Continuous Integration

on:
  push:
    branches: [main, master]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: simonerigoni/github/.github/workflows/sqlfluff-ci.yml@<sha> # v1.9
```

Inputs (all optional):

| Input | Type | Default | Meaning |
|---|---|---|---|
| `paths` | string | `.` | Space-separated paths passed to `sqlfluff lint` |
| `sqlfluff-version` | string | `4.6.1` | Pinned SQLFluff version installed with `uvx` |

## Reusable CD workflow: `cd.yml`

A general reusable deploy workflow. Jobs are gated by boolean inputs so a
caller enables only the targets it uses. Today the only target is GitHub
Pages; further deploy jobs can be added the same way later.

The caller always owns the **build**. For Pages, that means generating the
site (or using a pre-built `site/` tree) and running
`actions/upload-pages-artifact` in the caller's own job. This workflow then
configures Pages and deploys the uploaded artifact.

**deploy-pages** (10-minute timeout, `ubuntu-26.04`, only when `pages: true`):

1. `actions/configure-pages` (v6.0.0)
2. `actions/deploy-pages` (v5.0.1), using the artifact name the caller uploaded
3. writes the deployed `page_url` to the job summary

`configure-pages` mainly provides `base_url` / `base_path` for static site
generators. It does **not** have to run before the caller uploads the
artifact, so it lives in this deploy job. If a caller's build needs that
metadata (for example a site generator that must know the Pages base path),
run `configure-pages` in the caller's build job as well, before generating
and uploading the site.

The job uses the `github-pages` environment and sets its URL from the deploy
step output. Environments and their protection rules are evaluated in the
**caller** repository, not in `simonerigoni/github`. The OIDC token used by
`deploy-pages` is also minted in the caller's context.

**Permissions:** a reusable workflow can only downgrade the `GITHUB_TOKEN`
permissions it receives, not elevate them. The calling job must grant
`pages: write` and `id-token: write` so the deploy can request an OIDC
token and publish to Pages. From v1.6 this workflow no longer declares
top-level `contents: read`, so that permission is no longer required
from the caller. Granting `contents: read` as well is harmless. Callers
still pinned to v1.5 must keep `contents: read` on the calling job, or
the run fails at startup.

**Concurrency:** `deploy-pages` sets job-level `concurrency` with
`group: pages` and `cancel-in-progress: false`, so only one Pages deploy
runs at a time in the caller repository and an in-progress deploy is never
cancelled. This belongs in the reusable job so every Pages repo gets the
same guarantee. Do **not** also set workflow- or job-level concurrency to
`group: pages` in the caller: in a called workflow, `github.workflow` is the
caller's name, and sharing the same group between the caller workflow and
this job can stall or cancel the run. To serialize the caller's build job as
well, use a different group, for example `${{ github.workflow }}`.

### Usage

`.github/workflows/cd.yml` in a Pages repo. Pin the reusable workflow to a
commit SHA with a `# v1.6` comment once that tag exists (it is not created
by this change). Set the repository's Pages source to "GitHub Actions"
before the first deploy.

```yaml
name: Continuous Delivery

on:
  push:
    branches: [main]
  workflow_dispatch:

# Do not use group: pages here. The reusable deploy-pages job already
# uses that group (cancel-in-progress: false). Sharing the same group
# between the caller workflow and the called job can stall or cancel
# the run. To serialize the build job as well, use a different group,
# for example ${{ github.workflow }}.

permissions:
  contents: read

jobs:
  build:
    name: build
    runs-on: ubuntu-26.04
    timeout-minutes: 10
    permissions:
      contents: read
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      # Optional: run actions/configure-pages here if a static site
      # generator needs base_url / base_path at build time.

      - name: Upload the Pages artifact
        uses: actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9 # v5.0.0
        with:
          path: site

  deploy:
    needs: build
    permissions:
      pages: write
      id-token: write
    uses: simonerigoni/github/.github/workflows/cd.yml@<sha> # v1.6
    with:
      pages: true
```

Inputs (all optional):

| Input | Type | Default | Meaning |
|---|---|---|---|
| `pages` | boolean | `false` | Deploy the previously uploaded Pages artifact |
| `artifact-name` | string | `github-pages` | Artifact name; must match the caller's `upload-pages-artifact` |

Output: `page_url` is the deployed GitHub Pages URL when `pages` is true.
The same URL is also written to the deploy job's summary.

Renovate (`helpers:pinGitHubActionDigests`) keeps the SHA and the version
comment up to date, the same way it does for `python-uv-ci.yml`. Action
pins inside this reusable workflow are also covered by this repository's
Renovate GitHub Actions group; no extra Renovate config is required.

## Shared Renovate preset: `renovate-config.json`

A project's `renovate.json` becomes:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>simonerigoni/github:renovate-config"]
}
```

The preset provides:

- `config:recommended`, Europe/Amsterdam timezone, schedule `before 9am on monday`
- lock file maintenance (same schedule, automerge) and pre-commit updates enabled
- `rebaseWhen: behind-base-branch` so lock-file PRs are rebased after other merges, `prHourlyLimit: 0`
- one grouped PR for all minor/patch updates (automerge), one for GitHub Actions, one for pre-commit hooks
- `helpers:pinGitHubActionDigests`: actions are pinned to commit SHAs and kept up to date

It does **not** pin Python. Repos that must stay on a Python version keep that rule in their
own `renovate.json` `packageRules`.

## Versioning

Callers pin a commit SHA with a version comment (currently
`@7b7b4a8a6bfc5c676e58119d083bd1bf43a4dcb9 # v1.5` for both
`python-uv-ci.yml` and `cd.yml`). Renovate keeps that pin and comment
current. `@v1` also works and now points at `v1.5`. After a compatible
change, cut a new `v1.x` tag and move `v1` there (or cut `v2` for
breaking changes). The reusable workflow-lint entry point and the
`page_url` job summary in `cd.yml` are not part of `v1.5`; callers should
pin them after a `v1.6` tag is created. This repository does not create
that tag as part of adding them. The optional `env-vars` input of
`python-uv-ci.yml` is likewise not part of `v1.6`; callers should pin it after a
`v1.7` tag is created. This repository does not create that tag as part of
adding it. The optional `coverage-file` input of
`python-uv-ci.yml` is likewise not part of `v1.7`; callers should pin it after a
`v1.8` tag is created.

## Workflow lint

`workflow-lint.yml` runs actionlint 1.7.12 and zizmor on `ubuntu-26.04`.
This repository runs it on push, pull request and `workflow_dispatch`. Other
repos can call the same workflow. The calling job must grant `contents: read`.

If the caller has a `.github/actionlint.yaml`, actionlint uses it. Otherwise
the job writes a temporary config that lists the `ubuntu-26.04` and
`ubuntu-26.04-arm` labels, because actionlint 1.7.12 does not know them yet
([rhysd/actionlint#682](https://github.com/rhysd/actionlint/issues/682)). This
repository keeps its own `.github/actionlint.yaml` with those labels.

Job-level concurrency uses the group
`${{ github.workflow }}-${{ github.ref }}-workflow-lint`, so it does not
collide with a caller that already uses `${{ github.workflow }}-${{ github.ref }}`.

`.github/workflows/workflow-lint.yml` in a project repo. Pin the reusable
workflow to a commit SHA with a `# v1.6` comment once that tag exists (it is
not created by this change).

```yaml
name: Workflow lint

on:
  push:
    branches: [main, master]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  lint:
    uses: simonerigoni/github/.github/workflows/workflow-lint.yml@<sha> # v1.6
    permissions:
      contents: read
```

## List of activities

In the [TODO.md](TODO.md) file you can find the list of tasks and ongoing activities.

## Licensing and Acknowledgements

Have a look at [LICENSE.md](LICENSE.md).

## Outro

I hope this repository was interesting and thank you for taking the time to check it out. On my website you can find an [article](https://www.simonerigoni.net/) about it, on Medium a [story](https://medium.com/@simone-rigoni01) and on my Blogspot you can find the same [post](https://simonerigoni01.blogspot.com/) in Italian. Let me know if you have any question and if you like the content that I create feel free to [buy me a coffee](https://www.buymeacoffee.com/simonerigoni).
