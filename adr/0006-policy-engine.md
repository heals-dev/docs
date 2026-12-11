# ADR-0006: Deterministic Health Contracts with native rules + OPA/Rego

- Status: Accepted (native rules built; OPA/Rego through an adapter, not yet shipped)
- Date: 2026-12-10, accepted 2026-12-12

## Context

The healer needs an authoritative definition of "known-good" per patient, and
rules for what it may do. Details in [10-known-good-and-policies.md](../10-known-good-and-policies.md).

## Decision

- Each patient has a **Health Contract**: declared state + invariants + vitals.
  Learned behaviour baselines are advisory only.
- Contracts are evaluated by a **deterministic engine**, never by an LLM.
- Native Elixir rules for vitals and BEAM checks. **OPA/Rego** for
  security/infra policies, run as a sidecar or as WebAssembly in-process (spike needed).
- Passing evaluations produce signed **Known-Good Snapshots**. The latest is the LKG.
- The healer may restore to a baseline on its own. Baseline and policy changes are
  human-approved, signed updates only.

## What was built (2026-12-12)

The reference is [21-health-contracts.md](../21-health-contracts.md).

- **Contracts are data**, per patient glob, in config and an optional JSON
  file, validated when the healer starts: a bad contract stops it with the
  contract, rule and field. The built-in rule (a crash or a supervisor
  giving up) stays in every contract unless it opts out.
- **The native engine** (`Healer.Healing.Contract.Eval`) is a set of pure
  functions from a rule and the readings in its window to a verdict and its
  evidence: counts of signal kinds, vital aggregations (last to p99, delta,
  counter increase), error rates, absence. Windows, readings, senders, rule
  counts and the evaluation time are bounded; past the deadline the verdict
  is `unknown`. Readings come from probe and SDK `vital` signals and from
  OTLP/HTTP metrics, within protocol 1.3.
- **Both decisions use it**: the policy gate's verdict and the settle-window
  verification, which counts only the runbook's senders and executor and
  needs the breached rule seen healthy again. Breaches become incidents from
  a principal only the healer has (`healer:contract`), and a runbook for a
  breach matches only while its own senders breach the rule. `unknown` never
  acts.
- **OPA/Rego is an adapter, not embedded.** `Healer.Healing.Contract.Adapter`
  is the behaviour an external engine implements; its rules are config only,
  get the same bounded readings, and anything but a clean answer in time is
  `unknown`. No adapter ships yet.

Why not OPA now: a sidecar adds a service and a network hop to every
verdict, against "no network, no extra service by default"; WebAssembly
in-process needs a native runtime (a NIF) inside the process that holds the
signing keys. The rules contracts need first (latency, error rates, queue
depth, heartbeats, crash counts) are simple, and native rules are faster,
easier to bound and easier to audit. OPA stays the plan for security and
infrastructure policies, behind the adapter, once a policy needs it.

Not built yet: Known-Good Snapshots, contracts changed at runtime through
signed, human-approved updates, and the OPA adapter.

## Consequences

- Clear, auditable answer to "why did the healer act?": each rule's evidence
  (value, threshold, samples, window) is in the intent log with the verdict.
- Reuses the existing Rego ecosystem, at the cost of a second language and
  runtime, when the adapter lands; until then there is one engine.
- Contracts must be written or reviewed by humans. Onboarding needs good
  auto-proposal tooling so this isn't a chore.
