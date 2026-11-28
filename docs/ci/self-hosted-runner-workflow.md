# Self-hosted runner: CI workflow plan (draft)

> Status: **planning only**. This document and the `.github/workflows/*.yml`
> files in this PR are designs for review. Nothing is wired to a live runner
> yet; all workflows use `workflow_dispatch` so they cannot run accidentally.

## Goal

Run the LibreELEC Steam build on a self-hosted GitHub Actions runner provisioned
on TrueNAS (see the companion repository `R4nt4npl4n/truenas-ci-runner`), because
the GitHub-hosted `ubuntu-latest` runners have only ~14 GB of guaranteed disk —
too small for a full LibreELEC build plus toolchain, `sources/`, and ccache.

This document is the contract between the runner and the workflows. The runner's
`AGENTS.md` is the contract for provisioning the machine itself.

## Runner and label contract

The workflows in this repository target a runner registered with these labels
(kept stable; changing them breaks `runs-on`):

```
self-hosted, linux, x64, libreelec
```

Runner requirements (from `truenas-ci-runner/AGENTS.md`): Linux x64 (Debian or
Ubuntu), 4+ vCPU, 8+ GB RAM, 100+ GB SSD, non-root user, ephemeral per job.

## Strategy

1. **Self-hosted runner** with a persistent volume for `sources/` and ccache.
2. **GHCR builder image** with the `scripts/checkdeps` host packages + ccache,
   published by digest and rebuilt when `scripts/checkdeps`, `config/`,
   `tools/`, or the toolchain version changes.
3. **Pre-built 32-bit Steam runtime** published by digest; the build pulls it
   rather than rebuilding.
4. **Caching**: persistent runner volume is primary; GitHub `actions/cache`
   (10 GB / 7-day default) is a fallback only — it is too small for a full
   LibreELEC cache.

## Caching specifics

LibreELEC resolves these paths at build time:

- `sources/` — `SOURCES=${SOURCES_DIR:-$ROOT/sources}` (`config/path`).
- ccache — `CCACHE_DIR=$BUILD/.ccache`, local `LOCAL_CCACHE_DIR=$BUILD/.ccache-local`.

To make the cache paths stable and cacheable, the workflows export fixed paths:

```sh
export SOURCES_DIR="$GITHUB_WORKSPACE/sources"
export CCACHE_DIR="$GITHUB_WORKSPACE/.ccache"
export LOCAL_CCACHE_DIR="$GITHUB_WORKSPACE/.ccache-local"
```

Because `BUILD` embeds the LibreELEC version suffix (e.g.
`build.LibreELEC-Generic.x86_64-<ver>-devel`), overriding `CCACHE_DIR` avoids
keying caches on an unstable build-directory name.

Recommended split:

- **ccache first** (biggest rebuild win, bounded by `CCACHE_CACHE_SIZE=10G`).
- **`sources/` selectively** (toolchain tarballs and large source archives);
  cache the whole tree only where persistence is unavailable.
- **`actions/cache`**: `restore` in PR jobs, `save` on the default branch; fork
  PRs must never write caches consumed by the default branch.

## Workflows (draft)

| File | Purpose | Notes |
| --- | --- | --- |
| `build-image.yml` | Full `make image` for `Generic` x86_64 | Longest job; needs 100+ GB and ccache |
| `build-addon.yml` | `scripts/create_addon steam` | Reuses toolchain/ccache from image build |
| `build-runtime.yml` | Build & publish 32-bit Steam runtime | Publishes pinned digest to GHCR; runs separately, low frequency |

All begin as `workflow_dispatch`-only. Enabling `push`/`pull_request` triggers is
deferred until the runner is registered and gated to trusted branches.

## Security model

The source repository is a public fork; a fork PR can run arbitrary code on the
runner. Therefore:

- Runner is **ephemeral** and disposable per job.
- Workflows trigger only from **trusted branches**; outside contributors require
  approval.
- No long-lived secrets are readable from the build environment.
- Never commit Steam binaries, credentials, or tokens (mirrors the repo
  `AGENTS.md`).

## Open decisions (resolve in implementation session)

- KVM VM vs. Docker App on TrueNAS SCALE (VM recommended).
- IaC tooling for the runner (Ansible / Docker Compose / Terraform / shell).
- Exact `actions/cache` key scheme and whether to enable `push`/PR triggers.
- Whether image and addon share one workflow/job-chain or stay separate.
- GHCR owner/namespace and retention for builder and runtime images.
