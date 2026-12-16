# 06 — Roadmap

Each phase ends with something we can demo against `patient_zero`.

## Build plan (decided 16 Dec 2026)

Where we are: Phase 2 is nearly finished, the release path is out (v0.1.5:
signed images and chart, `heals doctor`, running on the pilot VM), Phase 4 is
built and waits for agents, Phase 3 has not started. The work, in order:

| # | Milestone | Needs | Status |
|---|---|---|---|
| M1 | **Notifications release**: chat webhooks (Slack, Mattermost, Rocket.Chat), freeze and lift notices, `heals freezes` / `heals lift` and the `lift_freeze` role, the chart's `approvalWebhooks` | approvals (done) | Built and green in CI (app `b09d1e4`); released as v0.1.6. The webhook drill on the pilot VM is for another day |
| P2 | **Phase 2 finished**: treatment results sent again after a reconnect (protocol 1.4), grouping of generic exception types, ConfigMap revert, a live flagd run of `set_flag` | | Done (16 Dec) |
| M2 | **Grants** ([22](22-trust-and-evidence.md#grants)): case grant ("act yourself next time") first, then window grant ("until Friday"); a hard end and a budget; ends on a failed or flapping fix; revocable at once (CLI, API, kill switch); CLI and API to create, list and revoke; every covered heal names its grant in the intent log; the digest of what heals did | M1 (the digest and grant notices use the same channels) | Built 16 Dec ([22](22-trust-and-evidence.md#grants), "As built"); daily digest and environments later |
| A | **Propose-only agents**, in parallel with M2 (below) | | Built 16 Dec |
| M3 | **Dry run** heal mode: plan, gate, each remedy's `validate`, record "would have run", apply nothing; also a cheap check on every agent plan | M2 for the record format; useful to A | Built 16 Dec in the healer ([22](22-trust-and-evidence.md)); probe-side validate needs protocol 1.5 |
| M4 | **Canary**: one replica or a feature-flag slice first, verify, then the rest | M3, signals tagged with their replica | Not built: needs a per-replica verdict first ([22](22-trust-and-evidence.md), "Canary (M4)") |
| M5 | **Grants for agent fixes**: a grant may cover agent proposals (`proposers`), per agent and model, only above a minimum eval score, optionally only after a proof | M2, A2, A3 | Built 16 Dec ([22](22-trust-and-evidence.md)): `proposers: agent` with minimum eval scores, checked against the model in force |
| P3 | **The rest of Phase 3**: the TypeScript and Java SDKs; the kagent adapter (exploring) | | SDKs v0 built 16 Dec as local repos `sdk-ts` (Node 22.20+, OpenSSL 3.5 for the TLS profile; 114 tests) and `sdk-java` (JDK 21 with BouncyCastle 1.87 TLS; 83 tests), not yet published (their GitHub repositories don't exist yet); kagent not started |

Track A runs beside M2, one step after the other:

| # | Step | Needs | Status |
|---|---|---|---|
| A1 | `HealAgents.Agent` behaviour (so one agent can be swapped for another); Jido (`jido`, `jido_action`, `jido_signal`); the model connection through `jido_ai` / `req_llm`, local-first ([ADR-0005](adr/0005-local-first-llm.md)); cost tracking | | Built 16 Dec ([25](25-agents.md)) |
| A2 | **Eval suite** ([12](12-evals.md)): scenarios over every polyglot-shop and patient_zero fault, replay of recorded incidents, adversarial cases, in CI | the playground faults (done) | Built 16 Dec; results in [12](12-evals.md#results) |
| A3 | **Diagnostician and Planner in shadow mode**: they read through the introspection API and the Phase 4 tools, and propose only through `propose/3`; every proposal goes through the gate and waits for a person; compared with what people did | A1, A2 | Built 16 Dec: shadow and propose modes, off by default |
| A4 | **Legion trial** for the Diagnostician, against the Jido one on the eval suite (accuracy, tokens, wall time) | A2, A3, introspection | Ran 16 Dec: with qwen2.5:7b, 1 of 10 vs Jido's 10 of 10; Jido stays default |
| A5 | **Agents out of the default build** ([25](25-agents.md#packaging)): first their own app in the repo (`apps/heal_agents`, a `heals-healer-agents` image), then their own repository as a plugin | A1 to A4 | Own app built 16 Dec; own repository next |

Already in place for both tracks: the approvals router, approvers and roles,
expiry; signed steps and the steps hash; the intent log; the policy gate
(verdict, budgets, flapping, frozen, kill switch); the proposal path
(`propose/3`); the Scribe summary and similar-incident lookup; read-only
introspection on the BEAM probe (`Healer.Introspect`). Not yet: introspection
in heal-k8s and the SDKs (only needed when agents diagnose non-BEAM patients).

Rules that hold throughout:

- **Nothing applies because nobody answered.** An approval request past its
  expiry is `expired` and never runs. "Timeout" in delegation means a
  time-limited grant a person signed, never an automatic yes.
- Agents only propose. No agent can approve, or create, widen or extend a grant.
- Rehearsal on a copy stays under Later; it comes after M4.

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
- ✅ **Approvals that reach people** ([18](18-approvals-and-heal-modes.md), ADR-0013): exact-steps requests, named approvers with roles, one or two per patient and level, expiry; channels behind one interface: the `heals` CLI, signed webhooks with a signed callback; personal tokens and OIDC sign-in (device flow; Keycloak tested). Chat notices built (released in M1); email and a FIDO/biometric adapter (human-gate) later. Heal modes: see below and [22](22-trust-and-evidence.md)
- ✅ **Treatment results sent again after a reconnect** (protocol 1.4, [14](14-protocol.md)): kept by the probe until a `ResultAck`, taken by the healer only for the bound session and from the same sender, which then binds the treatment to the new session; in the healer, the BEAM probe, heal-k8s and the Go, Python and Rust SDKs
- ✅ **Grouping for generic exception types**: Go's `*errors.errorString`, Python's `Exception`, Java's `RuntimeException` and the like take the message's shape (numbers, ids, addresses, quoted strings replaced) in the subject, so unrelated errors are separate incidents
- ✅ **Kubernetes remedies**: roll back a rollout, scale, restart, each scoped to the patient's label; heal-k8s runs signed steps through the Go admission library (`protocol/admission`). **Demo done:** a bad deploy of checkout rolled back by itself on kind and verified
- ✅ NetworkPolicy isolation (`isolate_workload`, level 3, reversible, opt-in per cluster)
- ✅ **ConfigMap revert** (`revert_configmap`, level 2, reversible): back to the copy heal-k8s kept once the patient ran stable with it
- ✅ OpenFeature flag remedy: `set_flag` in heal-k8s, for flagd ConfigMaps (reversible, scoped to the patient); run live on 16 Dec against flagd 0.12.9 on k3s: proposed, approved, applied, flagd served the new variant within 18 s, kept
- ✅ **SDKs v0: Go, Python and Rust** (remedies, signals, acks, signed treatments, kill switch, dial-out with the heals TLS profile), each in its own repository (`heals-dev/sdk-go`, `sdk-py`, `sdk-rs`; ADR-0011) with the shared conformance vectors. The Go SDK drives the polyglot checkout example (`tools/dev/sdk-demo.sh`: a failing payment gateway healed by `open_circuit`).
- ✅ **Polyglot playground** ([20](20-playground.md)): `examples/polyglot-shop` on kind, one order flow through orders (Elixir), checkout (Go), payments (Python) and notifications (Rust, as no TypeScript SDK yet); faults cascade and heals treats only the root service

**Demo:** a bad deploy of checkout is rolled back and verified with no human;
a poison message in payments is quarantined through the Python SDK.

- ✅ **Delegated approvals (M2 in the build plan above, built 16 Dec)**: two forms of one signed,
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
  A grant's end is a time a person chose; nothing applies because nobody answered.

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

Track A of the build plan above (A1 to A4), started beside grants; M5 and P3 close it.

- Jido incident cases, Diagnostician and Planner, local-first models, cost tracking
- Eval suite over every polyglot-shop and patient-zero fault; Legion spike
- **kagent adapter (exploring)**, for Kubernetes users, optional: a `HealAgents.Agent`
  adapter that asks a [kagent](https://github.com/kagent-dev/kagent) agent for a
  diagnosis over A2A, reusing its Kubernetes and Prometheus tools; its Agent
  Substrate keeps the agent's memory while the pod is suspended, so a rarely used
  diagnosis agent costs nothing while idle. Plus a heals MCP server so kagent
  agents can read incidents and propose fixes. The output is only a proposal
  (`propose/3`, then the gate, signed steps, verification); the agent is read-only
  (tool allow-list, no shell, egress policy); ServiceAccount token auth; a pinned
  kagent version. The default stays Jido inside the healer, local-first.
- **TypeScript and Java SDKs**, right after Go, Python and Rust settle the API
- **Grants for agent fixes (M5)**: decide how grants cover fixes the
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

- **Proof before apply.** Dry run (M3) and canary (M4) moved into the build plan above; rehearsal on a copy stays here. Evidence for an approval, built on the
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
