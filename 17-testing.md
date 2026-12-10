# 17 — Testing: what we test and how

heals holds the keys to production. It has to be tested the way it will be
attacked and the way it will fail. This page covers the method, what each
suite proves, the CI pipeline, the manual checks we run before a release, and
the gaps we know about. State as of app commit `341f4b4`, 11 Dec 2026. How
the system works: [16-how-it-works.md](16-how-it-works.md).

## Principles

1. **Real wire, real crypto, real database.** Probe tests run over real gRPC
   with a fake or real healer. TLS tests do real handshakes with the
   production profile and real certificates (P-384 and ML-DSA-87). Healer
   tests use a real Postgres (Ecto sandbox). Ingest tests send real OTLP
   protobuf built from the official schema. Mocks are used only where the
   real thing would be a cluster (Kubernetes uses a fake clientset).
2. **Both sides of every rule.** Each guard has a test that it lets the right
   thing through and a test that it stops the wrong one: the right patient
   connects and another patient's certificate is refused; TLS 1.3 with the
   hybrid group connects and TLS 1.2, X25519 or AES-128 doesn't; a normal gzip
   body inflates and a gzip bomb stops at the limit; a loopback database
   connects in plaintext and any other host needs verified TLS.
3. **One protocol, checked in every language.** Conformance vectors
   (`protocol/conformance/vectors.json`) are generated once from the Elixir
   implementation (`generate.exs`) and verified by both Elixir and Go:
   fingerprints, and signed treatment steps with ML-DSA-87, ECDSA P-384 and
   Ed25519 through every admission outcome. A new SDK passes the same file.
4. **Pure cores, thin edges.** The logic that decides is written as pure
   functions so it can be tested exhaustively without a network: the
   `Session` state machine, `Signals.from_log_event/2`, `Admission.admit/2`,
   Kubernetes `detect`, the OTLP and Alertmanager mappings. The edges (link,
   server, informers) get fewer, end-to-end tests.
5. **A flaky test is a bug.** Every intermittent failure so far had a real
   cause, and was fixed at the cause, never retried away:
   - `top_processes` sorted on one memory reading and reported a second one,
     so order and numbers could disagree. Fixed in the code: it reports the
     value it ranked by.
   - A test asserted the VM-wide atom count didn't change; other async tests
     load modules and create atoms. Fixed in the test: it checks that the
     exact names sent never became atoms.
   - A TLS test's server socket belonged to a `Task` and closed when the task
     ended, before the client read the peer certificate. Seen only on CI.
     Fixed in the test: the socket is handed to the test process.
6. **Nothing merges with warnings.** Compiler warnings, formatter diffs and
   strict lint findings fail the build, in tests too.

## What each suite proves

### heal_core — 34 tests, 100% coverage

| File | Proves |
|---|---|
| `signal_test.exs`, `signal_edge_test.exs` | Signal validation names the bad field; ids are unique; the fingerprint identifies the problem, not the occurrence; atoms and strings fingerprint the same, so every language agrees; the documented rule |
| `remedy_test.exs`, `remedy_descriptor_test.exs` | Descriptors: levels, domains (app, infra, ops), reversibility, blast radius in range; undeclared keys dropped so the policy gate sees only declared metadata |
| `treatment_and_verdict_test.exs`, `treatment_edge_test.exs` | Treatment shape; the healer never acts on `healthy` or `unknown`; only `violated` requires forensics first |

### heal_probe — 61 tests, 95% coverage

| File | Proves |
|---|---|
| `collection_test.exs` | Real crashes become `crash`, a supervisor giving up becomes `supervisor_gave_up`; SASL settings and the console filter are restored when the probe stops |
| `collector_test.exs` | Batches oldest first; a full buffer drops the oldest and reports the count; timer flushes; log-event mapping (temporary children stopped on purpose aren't crashes, malformed reports ignored); telemetry rules send scalars only |
| `link_test.exs` | Against a fake healer over real gRPC: Hello with remedies, Welcome, batches, heartbeats; buffering while the healer is down; refusal backs off; reconnect after the healer dies; answering queries; **delivery acks**: ids, resend unchanged after reconnect, retry at heartbeat, bounded pending, an old healer gets no ids |
| `link_queries_test.exs` | Query workers: at most four at once, deadlines kill and forget, late answers dropped, a failed send reconnects |
| `queries_test.exs` | `vm`, `top_processes` (sorting, limits, validation), `process_info` without state, `supervision_tree` depth; unknown names never create atoms |
| `remedies_test.exs`, `remedies_isolation_test.exs` | The allow-list: only registered remedies run, params validated before apply, duplicates refused at start, a raising or slow remedy can't break the list, the list can't change after start |
| `remedy/restart_child_test.exs` | Restart with a fresh process, forward-only, refuses unknown targets, failure leaves the child down and says so |
| `otp_floor_test.exs` | A vulnerable OTP only warns |

### heal_protocol — 37 tests, 98% coverage

| File | Proves |
|---|---|
| `conformance_test.exs` | The shared vectors: fingerprints and every admission outcome, in the documented order |
| `convert_test.exs` | Signals and descriptors round-trip the wire; unknown types and missing times refused, not guessed; envelopes verify only with the pinned key and algorithm, untampered; Ed25519 only when allowed; version compatibility by major; the TLS profile values |
| `tls_test.exs` | Mutual TLS with ML-DSA-87 certificates on both sides and the hybrid group; a peer that only allows ECDSA can't verify an ML-DSA certificate |
| `runtime_test.exs` | The OTP floor per release line, including below-floor and unsupported lines |

### healer — 85 tests, 96% coverage

| File | Proves |
|---|---|
| `session_test.exs` | The state machine: Hello first, version and patient checks, duplicate Hello, foreign and malformed signals, batch limits, triage failures don't end the session; **acks** once stored, redelivery counted once, permanent rejections without retry, temporary failure asks for retry |
| `probe_link_test.exs` | End to end over real gRPC; a real `HealProbe` against the real endpoint: its batch is acknowledged only once stored |
| `mtls_test.exs` | Identity from SPIFFE SANs (patient, multi-patient, unknown, fail closed); plaintext only on loopback; client certificates required; another patient's or another CA's certificate gets no session; multi-patient permissions; the TLS profile refuses TLS 1.2, weak curves and AES-128 and accepts hybrid-only clients |
| `triage_test.exs` | One incident per fingerprint; redelivery stored once; severity only up; resume after the process dies; quiet close; retry when the process just crashed; give up when unreachable; many first signals make one incident; startup sweep of stale incidents |
| `introspect_test.exs` | Queries to a connected probe; refusals, unsupported queries, no probe, timeouts; answers for a patient that wasn't asked are dropped |
| `ingest/router_test.exs`, `ingest/parsers_test.exs` | Alertmanager and OTLP JSON mappings and edge cases; token required; malformed JSON is a bare 400; partial failures reported |
| `ingest/otlp_proto_test.exs` | OTLP protobuf logs and traces open incidents and get the OTLP response; protobuf and JSON give the same signals; gzip for both; a 17 MB gzip bomb stops at 16 MB; bad bodies and encodings refused; `partial_success` |
| `ingest/transport_test.exs` | Ingest plaintext only on loopback; with TLS, only TLS 1.3 with the heals profile |
| `repo_test.exs` | Database plaintext only on loopback; any other host needs a CA and gets verified TLS 1.3 |
| `otp_floor_test.exs` | The healer refuses a vulnerable OTP unless overridden |

### patient zero — 28 tests, 99% coverage

The demo patient doubles as the first eval scenarios. Tests prove each fault
does what it says and each expected heal works: a poison order makes OTP give
up and `quarantine_message` + `restart_child` heal it (and quarantine rolls
back); a slow payment gateway makes charges time out and recover; a slow
event sink grows its mailbox and drains.

### Go

| Package | Tests | Proves |
|---|---|---|
| `protocol/conformance` | 2 | Go verifies the same vectors: fingerprints; ML-DSA-87 (`crypto/mldsa`), ECDSA P-384 and Ed25519 signatures |
| `heal_k8s/internal/detect` | 12 | Restart = crash, OOM kill, first sighting ignores past restarts but reports a current crash loop, start failures once on entry, readiness lost, unlabelled pods ignored, replicas share a source, stuck rollouts |
| `heal_k8s/internal/signal` | 3 | Symptom to wire; unknown severity and unrepresentable data refused |
| `heal_k8s/internal/watch` | 1 | Informers (fake clientset) turn object changes into symptoms |
| `heal_k8s/internal/link` | 17 | Hello/Welcome/batches/heartbeats, bounded buffer, reconnect, refusal backoff, one link per patient; TLS profile and hybrid PQ negotiated with P-384 and ML-DSA-87 certificates, no client certificate refused; delivery acks (ids, resend, retry, bound, old healer) |
| `heal_k8s/cmd/heal-k8s` | 2 | TLS flags all or nothing (no silent plaintext); the profile is loaded |

All Go tests run with the race detector.

## CI

`.github/workflows/ci.yml` runs `tools/ci.sh` for each project; locally
`tools/ci.sh` runs the same steps.

**Elixir** (each project): `mix deps.get --check-locked`, `mix hex.audit`
(retired packages), `mix deps.audit` (mix_audit, GitHub advisory database),
`mix format --check-formatted`, `mix compile --warnings-as-errors --force`,
`mix credo --strict`, `mix test --warnings-as-errors --cover` with a **95%
coverage floor**.

The Elixir jobs run inside a pinned image, `tools/ci-container.sh`:
`elixir:1.20.5-otp-28` by digest (`sha256:f24f6348…`): Debian 13, Erlang/OTP
28.5.0.10, OpenSSL 3.5.10. The GitHub runner's OpenSSL 3.0 has no ML-KEM or
ML-DSA, so post-quantum TLS and ML-DSA signatures can't be tested there. The
container shares the runner's network so Postgres stays on localhost (the
healer refuses plaintext to any other host). `HEALS_CI_NETWORK` and
`HEALS_DB_PORT` let the same script run locally against the dev database.

**Go** (each module): `gofmt`, `go vet`, `go test -race`, then
`govulncheck -mode=binary` on every binary and test binary the module builds.
Binary mode because govulncheck's source mode can't load Go 1.27 code yet.

**Supply chain of CI itself:** every action is pinned to a full commit SHA.

**Coverage exclusions:** generated code only (`Heals.V1.*` from the probe
protocol, `Opentelemetry.Proto.*` from the vendored OTLP schema) and test
support modules. Generated code is also excluded from formatting.

## Before a release: live checks

Things that need real infrastructure are run by hand and recorded in the
changelog. Done so far:

| Check | Result |
|---|---|
| Patient zero against a running healer | Crash loop, supervisor give-up and payment-timeout telemetry each become one incident with the right fingerprint |
| Kubernetes (kind) | A crash-looping and an OOM-killed Go service become incidents, one per workload |
| Ingest demo | Alertmanager and OTLP payloads become incidents |
| Introspection | `top_processes` finds patient zero's growing event-sink mailbox |
| mTLS with a P-384 dev CA | The right patient connects; another patient is refused; plaintext is refused |
| TLS handshakes with OpenSSL | TLS 1.2, X25519/P-256 and AES-128 refused; hybrid-only accepted; Go negotiates `SecP384r1MLKEM1024` |
| ML-DSA-87 PKI end to end | OpenSSL, the Go operator and a BEAM probe connect to the healer with ML-DSA-87 certificates on both sides; the operator's certificate claiming a patient it isn't allowed gets `not_authorized`. Found: Go reads only seed-only ML-DSA keys |
| Postgres with TLS 1.3 only | The healer connects with TLS 1.3, AES-256-GCM, P-384 |
| Official OpenTelemetry Go exporter | Protobuf with gzip, error span becomes an incident with hex trace id |

## Known gaps

- **Unacknowledged batches live in memory.** Delivery survives dropped
  connections and healer restarts, not a probe restart. Durable spooling is
  planned.
- **OTLP/gRPC isn't served**, only OTLP/HTTP.
- **Generic exception types group too much.** Go's `*errors.errorString`
  puts unrelated errors of one service into one incident.
- **Treatment results aren't acknowledged yet**; that comes with the executor
  (Phase 2), along with tests for treatments end to end.
- **Kubernetes tests use a fake clientset**; the real-cluster check is manual.
- **No load or soak tests yet**, and no fuzzing of the protobuf decoders;
  both are planned before the healer runs anywhere shared.
