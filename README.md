# homeplane-build

Reusable GitHub Actions workflows for homeplane provider repos. A provider
keeps only thin caller workflows; lint/test/build/publish logic lives here
and is fixed fleet-wide in one place.

## Workflows

### `provider-ci.yml`

Lint (golangci-lint), generate-check (`make generate` must be committed),
test, build, an RBAC check, and — on pushes to `main` and `v*` tags — the
dual-arch xpkg publish to `ghcr.io/homeplaneio`.

| Input | Default | Purpose |
|---|---|---|
| `project-name` | repository name | xpkg name, e.g. `provider-shelly` |
| `golangci-lint-version` | `2.15.0` | keep in sync with the Makefile |
| `crossplane-cli-version` | `v2.5.0` | keep in sync with the Makefile |

The `rbac` job diffs `examples/install/rbac.yaml` against the canonical
template in homeplane-runtime (`rbac/provider-rbac.yaml.tmpl`). If the
runtime's DRA code ever needs another verb, the template PR turns the
fleet red until providers regenerate their copy.

### `provider-tag.yml`

Manual release tagging (`workflow_dispatch` with `version` + `message`).

### `provider-backport.yml`

Backport PRs, two trigger modes: `mode: merge` (label a PR
`backport release-x.y` before merging) and `mode: command` (`/backport`
comment).

## Usage

`.github/workflows/ci.yml` in a provider repo:

```yaml
name: CI

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request: {}
  workflow_dispatch: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: homeplaneio/homeplane-build/.github/workflows/provider-ci.yml@v1
    permissions:
      contents: read
      packages: write
```

`tag.yml`:

```yaml
name: Tag

on:
  workflow_dispatch:
    inputs:
      version: {description: 'Release version (e.g. v0.1.0)', required: true}
      message: {description: 'Tag message', required: true}

jobs:
  tag:
    uses: homeplaneio/homeplane-build/.github/workflows/provider-tag.yml@v1
    permissions:
      contents: write
    with:
      version: ${{ inputs.version }}
      message: ${{ inputs.message }}
```

`backport.yml` / `commands.yml` call `provider-backport.yml` with
`mode: merge` / `mode: command`.

## Versioning

The fleet pins `@v1`; provider-openmeteo tracks `@main` as the canary.
Breaking workflow changes: land on `main`, let the canary prove them, then
move the `v1` tag.
