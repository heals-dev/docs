# 08 — Licensing and distribution

Draft, and not legal advice. Get a lawyer to look at it before the first public release.

## Goals

- Open source from day one: real, OSI-approved licences, not "source available".
- A sustainable business from self-hosted licences and support.
- Fully usable in air-gapped environments, including licensing and updates.

## Decided: Apache-2.0 for every part

Decided 12 Dec 2026 (ADR-0004). Every repository is under the Apache License
2.0, copyright milsiz LLC: the healer and the console, heal-k8s, heal_probe and
heal_core, the SDKs, cookbooks, skills, the docs and the site. It keeps public
open source funds (NLnet / NGI Zero and others) and a CNCF path open, and
avoids legal friction for the code customers embed or run in their clusters.

## Paid add-ons (candidates)

Open core: the add-ons are separate, commercial products; the core stays Apache-2.0.


- SSO (SAML/OIDC), fine-grained RBAC, multi-tenant/multi-patient fleets
- Compliance packs: control mappings and evidence exports for frameworks such
  as ISO 27001, SOC 2, NIS2, DORA
- FIPS-validated crypto builds, hardened/STIG-style images
- Air-gap bundles: offline installer, offline update bundles, mirrored vuln feeds
- Signed premium remedy/runbook packs (e.g. cloud, Kubernetes, database)
- HA/cluster mode for the healer, long-term evidence retention
- Support, SLAs, indemnity

## Contributions

- Contributions are signed off with the **DCO** (`git commit -s`); no CLA,
  since nothing is dual-licensed. Each repository has a `CONTRIBUTING.md`.
- `SECURITY.md` with a disclosure process from day one. It's a security
  product, so this has to be there.

## Signed releases

Nothing is released unless it is signed and verifiable (ADR-0015): images are
pushed by digest, signed keyless with Sigstore, given a signed SBOM and SLSA
provenance, verified in the same job, and only then tagged. Docker Hub:
`milsiz/heals-healer`, `milsiz/heals-k8s`.

## Air-gapped distribution

- **Licence**: an offline, signed licence file (e.g. Ed25519 signature over
  customer, edition, expiry and limits). Verified locally. No activation
  server, no phone-home, no telemetry by default.
- **Artifacts**: OCI images + Mix releases + a single offline bundle (tarball
  with images, checksums, SBOM, signatures).
- **Supply chain**: reproducible builds where possible, Sigstore/cosign
  signatures (with an offline verify path), SBOM (CycloneDX/SPDX), SLSA
  provenance, dependency pinning, `mix hex.audit` / `mix deps.audit` in CI.
- **Models**: local LLMs. Ship model manifests with checksums and let
  customers bring weights through their own transfer process. Cloud LLMs are an
  optional provider, never required.
- **Updates**: signed update bundles, including remedy packs and vuln data,
  imported by hand across the air gap.
