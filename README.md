# actions-workflows

[![ci](https://github.com/jpoplar3000/actions-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/jpoplar3000/actions-workflows/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/jpoplar3000/actions-workflows)](https://github.com/jpoplar3000/actions-workflows/releases)

Reusable GitHub Actions workflows for building, testing, securing and deploying
containerized Go services to Kubernetes. Application repos call these instead of
copying pipeline YAML, so every service gets the same checks and a fix lands
everywhere at once.

Used by [go-service](https://github.com/jpoplar3000/go-service).

## Workflows

| Workflow | What it does |
|---|---|
| [`go-ci.yml`](.github/workflows/go-ci.yml) | `golangci-lint`, `go test -race` with coverage, `govulncheck` |
| [`container.yml`](.github/workflows/container.yml) | Build, Trivy scan (fails on fixable HIGH/CRITICAL), then optionally push a multi-arch image to GHCR with SBOM + provenance and sign it with cosign (keyless) |
| [`helm-kind-test.yml`](.github/workflows/helm-kind-test.yml) | Build the image, install the chart into an ephemeral kind cluster, run `helm test` |
| [`gitops-promote.yml`](.github/workflows/gitops-promote.yml) | GitOps promotion: open a PR in the GitOps repo that pins the chart to the release tag and the image to its digest. Merging it deploys through Argo CD, so CI never holds cluster credentials. Authenticates as a GitHub App with a short-lived, repo-scoped token |

## Pipeline

```mermaid
flowchart LR
  PR[Pull request] --> CI[go-ci]
  PR --> SCAN["container<br/>(build + scan)"]
  PR --> E2E[helm-kind-test]
  M[Merge to main] --> RP[release-please]
  RP -->|release PR merged| PUB["container<br/>(push + sign)"]
  PUB --> PROM["gitops-promote<br/>(PR to platform-infra)"]
  PROM -->|merged| ARGO[Argo CD sync]
```

## Usage

```yaml
jobs:
  ci:
    uses: jpoplar3000/actions-workflows/.github/workflows/go-ci.yml@v1

  image:
    uses: jpoplar3000/actions-workflows/.github/workflows/container.yml@v1
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      push: true
      version: 1.2.3

  promote:
    needs: image
    uses: jpoplar3000/actions-workflows/.github/workflows/gitops-promote.yml@v1
    with:
      app: my-service
      revision: v1.2.3
      digest: ${{ needs.image.outputs.digest }}
      gitops-repo: jpoplar3000/platform-infra
      app-client-id: ${{ vars.GITOPS_APP_CLIENT_ID }}
    secrets:
      app-private-key: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}
```

See each workflow's `inputs` for the full set of options.

## Security practices

- Every third-party action is pinned to a full commit SHA (version kept as a comment); Dependabot keeps the pins current.
- Workflows default to `contents: read` and request extra permissions per job only.
- Inputs are passed to shell steps through `env`, never interpolated into scripts.
- `actions/checkout` runs with `persist-credentials: false`.
- Deploys are pull-based: no workflow holds cloud or cluster credentials.
- CI runs [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://github.com/zizmorcore/zizmor) on every change.

## Versioning

Releases are cut by [release-please](https://github.com/googleapis/release-please)
from [Conventional Commits](https://www.conventionalcommits.org). Each release
creates an immutable `vX.Y.Z` tag and moves the floating `vX` major tag.
Pin to `@v1` for non-breaking updates or to a full SHA for strict reproducibility.
