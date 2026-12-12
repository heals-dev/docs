# ADR-0004: Apache-2.0 for every part, DCO for contributions

Status: Accepted, 12 Dec 2026. Replaces the earlier proposal (Apache-2.0
probes, AGPL-3.0 plus a commercial licence for the healer).

## Decision

- Every repository is under the Apache License 2.0: the healer and the
  console, heal-k8s, heal_probe and heal_core, the Go, Python and Rust SDKs,
  cookbooks, skills, the docs and the site. Copyright milsiz LLC.
- Contributions come in under the same licence, signed off with the Developer
  Certificate of Origin (`git commit -s`). No CLA.

## Why

- Grants and foundations: NLnet / NGI Zero and other public open source funds
  require an open source licence; CNCF and the Linux Foundation expect
  Apache-2.0 for project code. Apache-2.0 keeps all of them open, including
  heals or heal-k8s as a CNCF project later.
- Adoption: the probes and SDKs are compiled into customers' services and
  heal-k8s runs in their clusters; a permissive licence avoids legal review
  friction, which matters most for the regulated teams heals targets.
- No dual licensing, so no CLA: the DCO is enough, and it's what CNCF uses.

## Consequences

- No commercial licence to sell. Revenue comes from open-core add-ons (SSO and
  RBAC, compliance packs, air-gap bundles, FIPS builds), support and design
  partner contracts.
- Anyone may run heals as a service. For self-hosted software used by
  regulated teams that risk is accepted.
