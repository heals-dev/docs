# heals: design docs

**heals** is a platform for building applications that detect,
diagnose and repair their own faults, with AI agents as part of the healing loop
and the BEAM (Elixir/OTP) as the runtime.

This repository is `heals-dev/docs`. The code is in `heals-dev/app` and the
website in `heals-dev/homepage`; locally all three sit side by side in one
workspace folder (ADR-0009).

| Doc | What it covers |
|-----|----------------|
| [00-vision.md](00-vision.md) | What "self-healing" means here, goals, non-goals |
| [01-brainstorm.md](01-brainstorm.md) | Raw ideas, the healing ladder, failure scenarios, open questions |
| [02-architecture.md](02-architecture.md) | Components, control loop, supervision trees, data flow |
| [03-agent-frameworks.md](03-agent-frameworks.md) | Jido vs Legion vs plain OTP, and the recommendation |
| [04-monorepo-layout.md](04-monorepo-layout.md) | How the repo is organised |
| [05-safety-and-guardrails.md](05-safety-and-guardrails.md) | How we keep an agent from making things worse |
| [06-roadmap.md](06-roadmap.md) | Phased plan, milestone by milestone |
| [07-positioning.md](07-positioning.md) | What "healing" means, who it's for, how we pitch it |
| [08-licensing-and-distribution.md](08-licensing-and-distribution.md) | Open source licences, commercial edition, air-gapped delivery |
| [09-security-model.md](09-security-model.md) | AppSec / InfraSec / supply chain / OpSec healing, and securing the healer itself |
| [10-known-good-and-policies.md](10-known-good-and-policies.md) | Heal vs harden, what "known-good" is, state and action policies, the evaluation engine |
| [11-rollback.md](11-rollback.md) | Rollback: intent log, granularities, state machine, what can be undone |
| [12-evals.md](12-evals.md) | Measuring heals and agent response quality: metrics, methods, gates |
| [13-any-stack.md](13-any-stack.md) | Healing apps in any language: Kubernetes, OpenTelemetry, flags, SDKs, polyglot playground |
| [14-protocol.md](14-protocol.md) | The language-neutral probe protocol (1.3: delivery acknowledgements, steps bound to one session) |
| [15-cryptography.md](15-cryptography.md) | Crypto inventory and profile: TLS 1.3, ML-KEM-1024 on every probe and SDK, ML-DSA-87 (NSA PP-26-4956) |
| [16-how-it-works.md](16-how-it-works.md) | How the built system works end to end: signals, probes in Elixir and Go, HTTP ingest, the probe link, identity, triage, introspection, healing (runbooks, policy gate, signed treatments, verification, rollback, intent log), configuration |
| [17-testing.md](17-testing.md) | What we test and how: principles, every suite, CI, live checks before a release, known gaps |
| [18-security-audits.md](18-security-audits.md) | Every security audit run: what it found and how each finding was fixed |
| [adr/0011-sdk-repositories.md](adr/0011-sdk-repositories.md) | Each SDK in its own, self-contained repository; protocol synced from app |
| [19-learning.md](19-learning.md) | Learning down the ladder (Phase 4): the Scribe's reports, runbook candidates promoted by a human, learned runbooks, similar incidents |
| [adr/0012-learning-down-the-ladder.md](adr/0012-learning-down-the-ladder.md) | Learning is deterministic, human-promoted and exact; graduation opt-in |
| [18-approvals-and-heal-modes.md](18-approvals-and-heal-modes.md) | Approvals that reach people (built: CLI, signed webhooks, OIDC), heal modes, proof before apply and delegated approvals (planned) |
| [adr/0013-approvals.md](adr/0013-approvals.md) | Approvals: exact steps, named approvers, one channel interface |
| [20-playground.md](20-playground.md) | The polyglot playground: a shop in Go, Python, Rust and Elixir on kind; faults cascade, heals treats the root cause |
| [21-health-contracts.md](21-health-contracts.md) | Health contracts: per-service rules for "good" (latency, error rate, vitals, heartbeats), the operator reference |
| [22-trust-and-evidence.md](22-trust-and-evidence.md) | Design: who decides, on what evidence, where a fix is applied; grants, dry run, canary, rehearsal |
| [23-security-response.md](23-security-response.md) | Design: response rather than detection; detectors heals listens to; the resilience lab |
| [adr/0014-trust-and-evidence.md](adr/0014-trust-and-evidence.md) | Trust and evidence as one model (proposed) |
| [24-installation.md](24-installation.md) | Design: install paths (try it, Compose, Helm, air-gapped; packages and Ansible later), `heals init`, verifying images, `heals doctor`, agents using the same tools |
| [25-agents.md](25-agents.md) | Agents that diagnose and propose (Phase 3): Jido, local models, evals, the Legion trial |
| [adr/0015-signed-releases.md](adr/0015-signed-releases.md) | Nothing is released unless it is signed and verifiable |
| [adr/0016-signed-policy.md](adr/0016-signed-policy.md) | The healing policy is a file, signed by the operator |
| [adr/](adr/) | Architecture Decision Records |
| [atlas/index.html](atlas/index.html) | **Project atlas**: the visual one-page overview, published as an artifact. Update it when docs change. |

Status: **draft / brainstorming**. Everything here is open to change; decisions
become final only when they land as an ADR with status `Accepted`.
