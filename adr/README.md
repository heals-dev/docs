# Architecture Decision Records

Format: short context → decision → consequences. Status is one of
`Proposed`, `Accepted`, `Superseded by ADR-XXXX`, `Rejected`.

| # | Title | Status |
|---|-------|--------|
| [0001](0001-elixir-otp-runtime.md) | Elixir/OTP as the runtime | Proposed |
| [0002](0002-agent-framework.md) | Jido backbone, Legion diagnosis spike | Proposed |
| [0003](0003-poncho-monorepo.md) | Poncho-style monorepo, not umbrella | Proposed |
| [0004](0004-licensing.md) | Apache-2.0 for every part, DCO for contributions | Accepted |
| [0005](0005-local-first-llm.md) | Local-first, provider-pluggable LLMs | Proposed |
| [0006](0006-policy-engine.md) | Health Contracts: native rules + OPA/Rego | Accepted |
| [0007](0007-probes-packs-and-domain-tags.md) | Probes and packs by target; app, infra, ops as tags | Proposed |
| [0008](0008-any-stack-kubernetes-first.md) | Heal any stack; Kubernetes first, SDKs early | Proposed |
| [0009](0009-heals-name-and-repos.md) | The heals name, the heals-dev org, one repo per part | Proposed |
| [0010](0010-cryptography-profile.md) | Cryptography profile: TLS 1.3, hybrid post-quantum, ML-DSA-87 | Proposed |
| [0011](0011-sdk-repositories.md) | Each SDK in its own, self-contained repository | Accepted |
| [0012](0012-learning-down-the-ladder.md) | Learning down the ladder: human-promoted, exact, deterministic | Accepted |
| [0013](0013-approvals.md) | Approvals that reach people: exact steps, named approvers, one channel interface | Accepted |
| [0014](0014-trust-and-evidence.md) | Trust and evidence as one model: authority, proof, heal mode | Proposed |
| [0015](0015-signed-releases.md) | Nothing is released unless it is signed and verifiable | Accepted |
| [0016](0016-signed-policy.md) | The healing policy is a file, signed by the operator | Accepted |
