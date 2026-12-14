# ADR-0015: Nothing is released unless it is signed and verifiable

Status: Accepted, 13 Dec 2026.

## Context

heals is the most privileged system in the places it runs: it acts on
production. An image someone can swap, or can't trace to its source, would
undo every other control. Signing and provenance are standard (Sigstore,
SLSA), and verifying them is cheap for users.

## Decision

A release artifact gets a name people pull (a version tag, `latest`) only
after it is signed, its SBOM and build provenance are attached and signed,
and all of that verifies. In the release workflow, in this order:

1. Build, and push by digest only: no human tag yet.
2. Sign keyless with cosign from GitHub Actions (OIDC identity of the release
   workflow, recorded in Rekor), and attach a signed SBOM and SLSA provenance.
3. Verify, in the same job, against that digest: `cosign verify` and
   `cosign verify-attestation`, pinned to the release workflow's identity and
   the GitHub OIDC issuer.
4. Only then add the version tag (and `latest`) to that same digest, without
   rebuilding.

Any failure stops the release, so no tag ever points at an unsigned or
unverifiable image. Images go to Docker Hub as `milsiz/heals-healer` and
`milsiz/heals-k8s` (public); GHCR may mirror them. Air-gapped bundles are
signed keyless the same way (decided 14 Dec, replacing a key-based plan)
and verified on the connected side before they are carried in.

## Consequences

- Users can check any image with one `cosign verify` command, without an
  account.
- A broken signing step blocks a release; that is intended.
- The same rule applies to later artifacts (Helm chart, packages, the
  offline bundle): signed and verified before they're named.
