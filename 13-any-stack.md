# 13 — Healing any stack

The heals healer is written in Elixir. The systems it heals can be written in
anything. Customers run heals as a container or Helm chart next to their own
services; they never write Elixir. Decision: [ADR-0008](adr/0008-any-stack-kubernetes-first.md).

## Where heals plugs in

| Where it plugs in | Signals it sees | Fixes it can apply | When |
|---|---|---|---|
| **Kubernetes** (an operator in the cluster) | Crash loops, out-of-memory kills, failing probes, events, rollout status | Roll back a deployment, restart or scale, isolate a pod with a NetworkPolicy, revert a ConfigMap | Seeing: built (`app/probes/heal_k8s`); acting: Phase 2 |
| **OpenTelemetry / Prometheus** (data you already collect) | Error rates, latency, traces, logs, alerts forwarded from Alertmanager | None directly; this is how it sees any app, whatever the language | Built: Alertmanager webhook, OTLP/HTTP logs and traces (protobuf and JSON, gzip) |
| **Feature flags** (the OpenFeature standard) | Flag changes that happened right before a problem | Turn a flag off: an in-app fix that needs no SDK | Phase 2 |
| **SDKs** (Go, Python, Rust, then TypeScript, Java) | App-specific health checks | App-specific fixes such as quarantining a message, under the same remedy contract | Go, Python and Rust built (heals-dev/sdk-go, sdk-py, sdk-rs); TypeScript and Java in Phase 3 |
| **Deploy and infra tools** (Argo CD, CI, Vault, cloud APIs) | Recent deploys, drift, leaked or expiring credentials | Roll back a release, freeze a pipeline, rotate a secret | Later |
| **Linux host agent** | systemd, Docker, journald | Restart a service, downgrade a package, change firewall rules | Later |
| **BEAM probe** (Elixir and Erlang apps) | Everything above, plus process state, mailboxes, supervisors | Restart one subtree, hot-load the previous module version | Phase 0 (allow-list) onward |

## What changes for non-BEAM apps

- **Depth.** Without an SDK, heals can't read process state inside a Java or Go
  app. Diagnosis uses metrics, logs, traces and cluster state.
- **Granularity.** Fixes are coarser: restart a pod rather than one supervision
  subtree. SDK remedies close part of that gap.
- **Same safety.** Policies, the gate, rollback, verification and evidence work
  the same for every stack.

## The protocol

Language-neutral, defined once in `protocol/` (protobuf), and used by every probe and SDK:

- **Signals out:** CloudEvents-shaped, with the same fields and fingerprint
  rules as `HealCore.Signal`.
- **Treatments in:** signed by the healer, with an expiry, for one remedy the
  app registered. The receiver verifies the signature and freshness, runs
  `validate` then `apply`, and reports the result and undo token.
- **Transport:** gRPC over mTLS. Plain distributed Erlang only in local BEAM development.

## SDKs

| | SDK | Repository | Key exchange |
|---|---|---|---|
| <img src="assets/lang/go.svg" alt="Go" width="48" height="18"> | Go | `heals-dev/sdk-go` | P-384 + ML-KEM-1024 hybrid (CNSA 2.0) |
| <img src="assets/lang/python.svg" alt="Python" width="24" height="24"> | Python 3.15+ | `heals-dev/sdk-py` | P-384 + ML-KEM-1024 hybrid or ML-KEM-1024 (CNSA 2.0) |
| <img src="assets/lang/rust.svg" alt="Rust" width="24" height="24"> | Rust | `heals-dev/sdk-rs` | ML-KEM-1024 (CNSA 2.0) |
| <img src="assets/lang/elixir.svg" alt="Elixir" width="48" height="20"> | Elixir and Erlang (BEAM probe, in `app`) | `heals-dev/app` | P-384 + ML-KEM-1024 hybrid (CNSA 2.0) |

Go and the Go logo are trademarks of Google LLC. Python and the Python logo
are trademarks of the Python Software Foundation. Rust and the Rust logo are
trademarks of the Rust Foundation; the Rust logo is used unmodified under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Elixir and the
Elixir logo are registered trademarks of the Elixir Team. heals is not
affiliated with or endorsed by these projects.


An SDK is small on purpose. It lets an app:

1. Register **health checks** (vitals) that feed the health contract.
2. Register **remedies** with the same contract as `HealCore.Remedy`:
   describe, validate, apply, rollback, with domain, level, reversibility and
   blast radius declared up front.
3. **Dial out** to the healer or an in-cluster relay. The app opens no inbound
   port; treatments arrive over that stream and are verified before anything runs.

Sketch (Go):

```go
probe := heals.New(heals.Config{Patient: "checkout", Healer: "heals-relay:7443"})

probe.Vital("db_pool", func(ctx context.Context) heals.Health {
    return heals.Healthy()
})

probe.Remedy(heals.Remedy{
    Name: "quarantine_message", Domain: heals.App, Level: 2,
    Reversibility: heals.Reversible, BlastRadius: heals.Process,
    Description: "Move the head of the orders queue to the dead-letter queue.",
    Apply:    func(ctx context.Context, p heals.Params) (heals.Undo, error) { return orders.QuarantineHead(ctx) },
    Rollback: func(ctx context.Context, u heals.Undo) error { return orders.Restore(ctx, u) },
})

probe.Start(ctx)
```

Every SDK passes one shared **conformance suite** in `protocol/`: signature
checks, expiry, unknown remedies refused, validate before apply, errors
passed through, rollback semantics.

The Go side of the admission checks already exists as a library,
`protocol/admission` (the same order as `HealProtocol.Admission`, plus reading
the healer's pinned key files). The conformance suite runs every admission
vector through it, so the Go SDK and the Kubernetes operator, which uses it
today, start from checks that agree with the BEAM probe byte for byte.

## Polyglot playground

`examples/polyglot-shop` runs on a local kind cluster with `patient_zero`:

| Service | Language | Injectable faults | Expected heal |
|---|---|---|---|
| `checkout` | Go (SDK) | Bad deploy that panics on one input; slow database | Roll back the rollout; open a circuit |
| `payments` | Python (SDK) | Poison message; slow provider | Quarantine the message; turn the provider flag off |
| `notifications` | TypeScript (no SDK at first) | Memory leak, out-of-memory kills | Restart, then scale; later an SDK remedy |
| `patient_zero` | Elixir (BEAM probe) | Crash loop, slow dependency, mailbox leak | As today |

Each fault is also an eval scenario (`12-evals.md`).

## Repository additions

```
protocol/            protobuf definitions, CloudEvents mapping, conformance suite
probes/heal_k8s/     Kubernetes operator (Go)
sdks/go/  sdks/python/  sdks/typescript/  sdks/java/  sdks/rust/
examples/polyglot-shop/
```
