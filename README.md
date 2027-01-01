# Setup Runx

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Setup%20Runx-blue?logo=github-actions)](https://github.com/marketplace/actions/setup-runx)
[![Release](https://img.shields.io/github/v/release/aryankahar31/setup-runx)](https://github.com/aryankahar31/setup-runx/releases/tag/v1.0.0)
[![CI](https://github.com/aryankahar31/setup-runx/actions/workflows/ci.yml/badge.svg)](https://github.com/aryankahar31/setup-runx/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Official GitHub Action for [**Runx**](https://github.com/aryankahar31/runx) — *deterministic project runtimes without shell hooks*.

Installs an immutable Runx release binary verified against its published `SHA256SUMS` manifest, caches `~/.runx/runtimes`, and optionally enforces `runx.lock` via `RUNX_LOCKED=1`.

- GitHub Marketplace: [Setup Runx](https://github.com/marketplace/actions/setup-runx)
- Core repository: [`aryankahar31/runx`](https://github.com/aryankahar31/runx)
- Reproducible examples: [`aryankahar31/runx-examples`](https://github.com/aryankahar31/runx-examples)
- Security policy: [`SECURITY.md`](./SECURITY.md)

## Quick Start

```yaml
name: CI
on: [push, pull_request]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    steps:
      - uses: actions/checkout@v4

      - uses: aryankahar31/setup-runx@v1
        with:
          version: '0.7.3'
          locked: true
          cache: true

      - run: runx test
```

> **Security tip:** For maximum supply-chain safety, pin `aryankahar31/setup-runx` to a full 40-character commit SHA (see [Releases](https://github.com/aryankahar31/setup-runx/releases)).

## Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `version` | `latest` | Exact Runx release (`0.7.3` or `v0.7.3`) or `latest`. |
| `locked` | `false` | Export `RUNX_LOCKED=1` so every `runx` command enforces `runx.lock`. |
| `cache` | `true` | Cache `~/.runx/runtimes` using SHA-pinned `actions/cache`. |
| `token` | `${{ github.token }}` | GitHub token used only to query `api.github.com` when `version: latest`. |

## Outputs

| Output | Description |
| :--- | :--- |
| `version` | Resolved Runx release tag (e.g. `v0.7.3`). |
| `binary-path` | Absolute path to the installed `runx` binary. |

## Supported Platforms

- **Linux**: `x64`, `arm64`
- **macOS**: `x64`, `arm64`
- **Windows**: `x64`

## Attribution & License

Derived from the original [`setup-runx`](https://github.com/aryankahar31/runx/tree/main/setup-runx) composite action in `aryankahar31/runx` by Aryan Kahar.

Licensed under the [MIT License](./LICENSE).
