# ADR-0011: Each SDK in its own, self-contained repository

- Status: Accepted
- Date: 2026-12-11

## Context

The SDKs will be published: Go on pkg.go.dev, Python on PyPI, Rust on
crates.io (the name `heals` is free on PyPI and crates.io). A published
package can't depend on the private `app` repository, and Go's `replace`
paths don't work for anyone who downloads the module. ADR-0009 expected the
protocol might move to its own repository when the first SDK needed it.

## Decision

1. One repository per SDK, next to `app`, `docs` and `homepage`:
   `heals-dev/sdk-go`, `heals-dev/sdk-py`, `heals-dev/sdk-rs`. TypeScript and
   Java come later.
2. Each SDK is **self-contained**: its own copy of the protocol definition,
   its own generated code, admission checks, fingerprint and probe link, and
   the shared conformance vectors. Nothing imports `heals-dev/app`.
3. The protocol stays defined in `app/protocol`. `app/tools/sync-sdks.sh`
   copies the definition and the vectors into each SDK repository and
   regenerates; `--check` reports a copy that drifted.
4. The vectors keep the copies honest: every SDK runs the full admission
   order over every vector in its own CI.
5. The SDK repositories use SHA-256 object IDs in git (the older repositories
   are SHA-1).
6. Each SDK repository's CI checks its dependencies: locked installs, checksum
   or lockfile verification, a known-vulnerability scan of everything built
   (govulncheck, pip-audit, cargo audit), a weekly scheduled run, dependency
   review on pull requests once public, and Dependabot.

## Consequences

- An SDK can be released on its own schedule.
- The protocol code exists in several copies (Go in `app` for the healer and
  operator, and once per SDK). A protocol change is one edit in `app` plus a
  sync, and the conformance vectors catch behaviour that drifts.
- The checkout example lives in `sdk-go`; app's dev scripts look for the SDK
  repositories next to `app` (or `HEALS_SDK_GO`).
