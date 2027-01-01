# Security Policy

## Supply-Chain Guarantees

`aryankahar31/setup-runx` is designed with defense-in-depth for CI/CD runners:

1. **No mutable branch downloads**: Never executes `curl | sh` from a mutable branch. Downloads immutable release archives and `SHA256SUMS` directly from `https://github.com/aryankahar31/runx/releases/download/<tag>/`.
2. **Fail-closed SHA-256 verification**: Every downloaded binary archive is verified against the release `SHA256SUMS` manifest before extraction. Missing checksum tools or digest mismatches abort immediately.
3. **Strict input validation**: `version` is validated against `^(latest|v?[0-9]+\.[0-9]+\.[0-9]+)$`; `locked` and `cache` are validated against `^(true|false)$`. All inputs are passed through environment variables to prevent shell injection.
4. **Pinned third-party dependencies**: `actions/cache` is pinned to an immutable commit SHA.
5. **Safe cache restoration**: Cache keys include OS, architecture, and `hashFiles('**/runx.lock')`. When `locked: true`, broad restore keys are omitted so stale caches cannot satisfy locked builds.
6. **Least-privilege tokens**: `token` is used only when resolving `version: latest` against `api.github.com` and is never logged or forwarded to third-party hosts.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories on [`aryankahar31/setup-runx`](https://github.com/aryankahar31/setup-runx/security/advisories) or [`aryankahar31/runx`](https://github.com/aryankahar31/runx/security/advisories). Do not open public issues for unpatched security vulnerabilities.
