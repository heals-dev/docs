# 06 — Roadmap

Each phase ends with something we can demo against `patient_zero`.

## Phase 0 — Skeleton (built, on branch `phase-0`)

- Repo layout from [04](04-monorepo-layout.md), CI, formatter, Credo
- `heal_core` signal + remedy behaviour
- `patient_zero` with 2–3 fault switches (crash loop, slow dependency, mailbox leak)
- Dev cluster script

**Demo:** patient_zero runs; faults can be toggled from IEx.

Built: `heal_core` (signal, remedy behaviour, treatment, verdict), `heal_probe`
(remedy allow-list, `restart_child`), `patient_zero` (crash loop, slow
dependency, mailbox leak, `quarantine_message`), `tools/ci.sh`, GitHub CI with
actions pinned by SHA, toolchain pinned in `.tool-versions`. A human plays the
healer: the crash loop heals with `quarantine_message` + `restart_child`.

## Phase 1 — See, on any stack (complete)

- ✅ `apps/healer`: gRPC ProbeLink endpoint, sessions, triage by fingerprint, one process per incident, Postgres
- ✅ Probe protocol v1 in `protocol/` (protobuf), per `14-protocol.md`: schema, Go and Elixir code, signing, admission checks, cross-language vectors
- `apps/healer`: protocol endpoint, ingest, triage, one process per incident, incidents stored
- ✅ BEAM probe collector: crashes, supervisors giving up, telemetry rules → signals, streamed to the healer
- ✅ `probes/heal_k8s` (Go): pods and deployments → crash, OOM, start failure, readiness and stuck-rollout signals; first non-BEAM demo on kind
- ✅ OpenTelemetry (OTLP/HTTP logs and traces) and Alertmanager webhook ingest
- ✅ Read-only introspection on the BEAM probe: `vm`, `top_processes`, `process_info`, `supervision_tree` (`Healer.Introspect`)

**Demo:** a crash loop in patient zero, and a CrashLoopBackOff in a Go service on
kind, each show up as one incident with the right fingerprint.

## Phase 2 — Act: reflexes, runbooks, rollback

First, before the healer sends any treatment:

- ✅ **mTLS** between probes and healer; the patient comes from the probe's certificate; TLS 1.3 with hybrid post-quantum key exchange; ML-DSA-87 treatment signatures (ADR-0010)
- ✅ **Delivery acknowledgements** for signal batches (protocol 1.2)
- ✅ OTLP **protobuf** ingest, with bounded gzip (OTLP/gRPC later, if exporters need it)

Then:

- ✅ **Health contracts v0**: the built-in contract and verdicts (unknown without a probe, degraded after a crash or a supervisor giving up)
- ✅ **Executor with a hash-chained intent log** (SHA-384), intent written before every step, ML-DSA-87-signed steps
- ✅ **Verification**: a settle window, then the verdict over failures since the fix
- ✅ **Rollback** of reversible steps, newest first; `rollback_failed` and `interrupted` freeze the patient
- ✅ **Policy gate**: verdict, offered remedies, frozen, budgets, flapping, autonomy modes, kill switch
- ✅ **Runbooks as data**; probe executor with the eight admission checks. **Demo done:** patient zero heals a crash loop by itself (`tools/dev/heal-demo.sh`)
- ✅ **Health contracts** ([21](21-health-contracts.md)): per-patient rules over vitals and signals (counts, latency percentiles, error rate, growth, absent heartbeat), native evaluator for the verdict and verification, OTLP/HTTP metrics; OPA/Rego as an adapter interface (an OPA adapter later)
- ✅ **Approvals that reach people** ([18](18-approvals-and-heal-modes.md), ADR-0013): exact-steps requests, named approvers with roles, one or two per patient and level, expiry; channels behind one interface: the `heals` CLI, signed webhooks with a signed callback; personal tokens and OIDC sign-in (device flow; Keycloak tested). Chat, email and a FIDO/biometric adapter (human-gate) later. Heal modes: see below and [22](22-trust-and-evidence.md)
- Treatment results redelivered after a reconnect (today a lost result counts as no answer and rolls back)
- Better grouping for generic exception types (Go's `*errors.errorString` would put unrelated errors in one incident)
- ✅ **Kubernetes remedies**: roll back a rollout, scale, restart, each scoped to the patient's label; heal-k8s runs signed steps through the Go admission library (`protocol/admission`). **Demo done:** a bad deploy of checkout rolled back by itself on kind and verified
- ✅ NetworkPolicy isolation (`isolate_workload`, level 3, reversible, opt-in per cluster). Still to come: revert a ConfigMap
- ✅ OpenFeature flag remedy: `set_flag` in heal-k8s, for flagd ConfigMaps (reversible, scoped to the patient); not yet run against a live flagd
- ✅ **SDKs v0: Go, Python and Rust** (remedies, signals, acks, signed treatments, kill switch, dial-out with the heals TLS profile), each in its own repository (`heals-dev/sdk-go`, `sdk-py`, `sdk-rs`; ADR-0011) with the shared conformance vectors. The Go SDK drives the polyglot checkout example (`tools/dev/sdk-demo.sh`: a failing payment gateway healed by `open_circuit`).
- ✅ **Polyglot playground** ([20](20-playground.md)): `examples/polyglot-shop` on kind, one order flow through orders (Elixir), checkout (Go), payments (Python) and notifications (Rust, as no TypeScript SDK yet); faults cascade and heals treats only the root service

**Demo:** a bad deploy of checkout is rolled back and verified with no human;
a poison message in payments is quarantined through the Python SDK.

- **Delegated approvals (next, with approvals)**: two forms of one signed,
  scoped standing approval.
  - *"Act yourself next time"*, offered while approving a request: if the same
    case comes back (same patient and trigger, the same signed steps), heals
    acts without asking, for a time or a number of heals the approver picks,
    within the patient's scope and levels.
  - *Time-boxed grants*: "until Friday, for these patients, reversible fixes up
    to level 3, at most 10 heals". Later they also cover fixes the Phase 3 agents
    propose, still only from each patient's catalogue.

  Guardrails: granting needs the approvals the riskiest covered fix needs;
  forward-only and level 4 only when named, with two signers; a hard end and a
  budget; a failed or flapping fix ends the grant for that patient; revocable at
  once (CLI, webhook, kill switch); no agent can create, widen or extend a grant;
  every heal names its grant in the intent log, and a digest says what was done.

## Release — easy installation

Installing heals should feel like the rest of it: one obvious way to try
it, and a clear, checked path to production. Modelled on how StackStorm
lays out its install docs (one page, a recommended quick start, then one
path per kind of setup, each ending in a check), adapted to a healer that
must be trusted.

| Path | For | Shape |
|---|---|---|
| Try it | A first look on a laptop | One command brings up the polyglot shop on kind with a healer, then breaks something (today: `tools/dev/playground.sh up`) |
| Single host | A small team, one VM | Docker Compose: the healer and Postgres, certificates made on first start |
| Packages | VMs without containers | deb and rpm for current Ubuntu LTS, Debian and RHEL 9 clones, with a systemd unit; a signed tarball for everything else |
| Kubernetes | Clusters | A Helm chart for the healer and heal-k8s, one namespace per patient as in the playground; high availability later |
| Air-gapped | No internet | One signed bundle: images, releases, checksums, SBOM, signatures, verified offline |
| Config management | Fleets | An idempotent Ansible role first; others if design partners ask |
| Probes | Each patient | The BEAM probe from Hex, the SDKs from the Go module proxy, PyPI and crates.io, heal-k8s from the chart |

Every path ends with `heals doctor`: database reachable, certificates and
their names, the intent log key and chain, kill switch state, probes linked,
then a smoke heal against patient_zero. The install page also carries system
requirements, upgrades and uninstall. An install script, if there is one,
checks the release signature before it runs anything.

## Phase 3 — Agents diagnose (L3)

- Jido incident cases, Diagnostician and Planner, local-first models, cost tracking
- Eval suite over every polyglot-shop and patient-zero fault; Legion spike
- **kagent adapter (exploring)**, for Kubernetes users, optional: a `Healer.Agent`
  adapter that asks a [kagent](https://github.com/kagent-dev/kagent) agent for a
  diagnosis over A2A, reusing its Kubernetes and Prometheus tools; its Agent
  Substrate keeps the agent's memory while the pod is suspended, so a rarely used
  diagnosis agent costs nothing while idle. Plus a heals MCP server so kagent
  agents can read incidents and propose fixes. The output is only a proposal
  (`propose/3`, then the gate, signed steps, verification); the agent is read-only
  (tool allow-list, no shell, egress policy); ServiceAccount token auth; a pinned
  kagent version. The default stays Jido inside the healer, local-first.
- **TypeScript and Java SDKs**, right after Go, Python and Rust settle the API
- **Revisit delegated approvals for agents**: decide how grants cover fixes the
  Diagnostician and Planner propose (for example per agent and model, only with
  a minimum eval score, only after a rehearsal), keeping the Phase 2 guardrails

## Phase 4 — Learning down the ladder (built, on branch `phase-4`)

Deterministic; the agents of Phase 3 plug into its seams later. See
[19-learning.md](19-learning.md) and ADR-0012.

- ✅ **Operator proposals**: a human proposes a treatment for an incident no runbook treats (`Healer.Healing.propose/3`); same gate, always waits for approval; the seam for the Planner
- ✅ **Scribe**: an immutable post-incident report when an incident closes (timeline, signals by kind and sender, treatments, decisions, approvals, verdict, outcome, intent log references), as Markdown; `summary` kept for an agent
- ✅ **Promote to runbook**: kept, human-approved treatments become candidates (never from rolled-back treatments or untrusted senders); a human promotes or rejects; learned runbooks in the database, exact trigger and scope, start in `assist`
- ✅ **Records** for every runbook; graduation to `auto` opt-in (`auto_after`), never for level 3+ or forward-only; demotion after rollbacks
- ✅ **Similar-incident lookup**: fingerprint, then kind and source, then text; bounded; advisory in proposals and reports; the `similar_incidents(text)` agent tool
- ✅ `mix healer.learning` and `tools/dev/learning-demo.sh`
- Agent-written summaries and proposals (with Phase 3); runbooks broader than one trigger; L2 runbooks becoming L1 reflexes in the probe

## Phase 5 — Console

- Incidents, timelines, approvals, supervision and cluster views, cost and eval dashboards

## Phase 6 — Surgeon (L4)

- Sandboxed patches with regression tests as pull requests; staged hot-load on the BEAM

## Later

- **Proof before apply (exploring).** Evidence for an approval, built on the
  heal modes in [18](18-approvals-and-heal-modes.md): before a risky fix touches
  production, heals can show it working first. Three levels:
  - **Dry run:** the steps are valid, the gate allows them, the remedy's own
    `validate` passes. Works everywhere.
  - **Canary:** the fix on one replica or a slice of traffic first.
  - **Rehearsal on a copy:** snapshot the patient, bring up a disposable copy,
    apply the fix there, run the health contract for its settle window, and
    attach the signed result to the approval request.

  Opt-in per patient or remedy; the approver quorum can skip it (recorded), and
  it's skipped when downtime matters more (a rollback to known-good stays in
  place). Snapshot adapters only where the stack has them (Kubernetes namespace
  copy, volume snapshots or database branches, Kafka topic mirror, DLQ replay,
  traffic mirroring). Hard rules: the copy has no real egress, ever (no
  payments, emails or writes to real queues; outbound calls stubbed or
  isolated); the evidence records what the copy was and what traffic it saw;
  remedies that change data say so and a rehearsal never replaces a human
  approval for them.
- **The healer as a patient of heals.** Today the healer restarts its own
  crashed processes (OTP supervision), marks a treatment cut short by a restart
  as `interrupted` and freezes that patient, and probes buffer and reconnect
  while it is down. It does not treat its own failures. Planned:
  - A probe in the healer, so its own symptoms (crash loops, a stuck intent
    log, a database it can't reach, probe links dropping) become incidents.
  - Healing from the outside, never by the failing healer acting on itself:
    heal-k8s watches the healer's Deployment, and a second healer, or a minimal
    watchdog mode with a small fixed runbook (restart, roll back a bad release),
    treats it.
  - A failure budget: after N failed heals of itself in a row it stops acting
    and pages a human.
- Linux host agent; deploy-tool, IaC, secrets and supply-chain packs; cross-service correlation
- Pack format (manifest, signature, versioning) before the first pack ships (ADR-0007)
- **Performance, load and stress testing**, and from it the system requirements for releases. Not next, and not started.
  - Depends on: the SDKs (Go, Python, Rust), and complex, production-level sample apps built on them.
  - Then: simulations and load and stress tests against those apps, run on a rented Linux machine, never on a developer's laptop, so the dev environment isn't stressed.
  - While the tests run, CPU and memory are recorded; the data becomes graphs, and the results become a compatibility and system requirements list (OS, RAM, CPU) published with each release.
