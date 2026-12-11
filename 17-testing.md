# 17 — Testing: what we test and how

heals holds the keys to production. It has to be tested the way it will be
attacked and the way it will fail. This page covers the method, what each
suite proves, the CI pipeline, the manual checks we run before a release, and
the gaps we know about. State as of app commit `395e4fe`, 11 Dec 2026. How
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
   - `top_processes` returned fewer than its limit when a ranked process
     ended before it was described. Fixed in the code: processes are described
     in rank order and the next one fills the place of one that ended.
6. **Nothing merges with warnings.** Compiler warnings, formatter diffs and
   strict lint findings fail the build, in tests too.

## What each suite proves

### heal_core — 34 tests, 100% coverage

| File | Proves |
|---|---|
| `signal_test.exs`, `signal_edge_test.exs` | Signal validation names the bad field; ids are unique; the fingerprint identifies the problem, not the occurrence; atoms and strings fingerprint the same, so every language agrees; the documented rule |
| `remedy_test.exs`, `remedy_descriptor_test.exs` | Descriptors: levels, domains (app, infra, ops), reversibility, blast radius in range; undeclared keys dropped so the policy gate sees only declared metadata |
| `treatment_and_verdict_test.exs`, `treatment_edge_test.exs` | Treatment shape; the healer never acts on `healthy` or `unknown`; only `violated` requires forensics first |

### heal_probe — 74 tests, 95% coverage

| File | Proves |
|---|---|
| `collection_test.exs` | Real crashes become `crash`, a supervisor giving up becomes `supervisor_gave_up`; SASL settings and the console filter are restored when the probe stops |
| `collector_test.exs` | Batches oldest first; a full buffer drops the oldest and reports the count; timer flushes; log-event mapping (temporary children stopped on purpose aren't crashes, malformed reports ignored); telemetry rules send scalars only |
| `link_test.exs` | Against a fake healer over real gRPC: Hello with remedies, Welcome, batches, heartbeats; buffering while the healer is down; refusal backs off; reconnect after the healer dies; answering queries; **delivery acks**: ids, resend unchanged after reconnect, retry at heartbeat, bounded pending, an old healer gets no ids; **treatments**: a signed step from the healer runs and its result goes back, an unregistered remedy is refused, a result finished while disconnected is logged |
| `executor_test.exs` (12) | Signed treatment steps: an admitted step runs and its `undo_ref` rolls it back once; every admission check refuses in order and nothing runs (bad signature, patient, expired, unknown remedy, invalid params, replay, kill switch); the rate limit; a raising remedy fails and the probe carries on; a hanging remedy stops at its deadline; forward-only steps can't be undone; a rollback must name its remedy; garbage envelopes and odd actions refused; a failing undo reported; keys from files, a bad key file stops the probe; no pinned keys, nothing runs |
| `link_queries_test.exs` | Query workers: at most four at once, deadlines kill and forget, late answers dropped, a failed send reconnects |
| `queries_test.exs` | `vm`, `top_processes` (sorting, limits, validation), `process_info` without state, `supervision_tree` depth; unknown names never create atoms |
| `remedies_test.exs`, `remedies_isolation_test.exs` | The allow-list: only registered remedies run, params validated before apply, duplicates refused at start, a raising or slow remedy can't break the list, the list can't change after start |
| `remedy/restart_child_test.exs` | Restart with a fresh process, forward-only, refuses unknown targets, failure leaves the child down and says so |
| `otp_floor_test.exs` | A vulnerable OTP only warns |

### heal_protocol — 39 tests, 97% coverage

| File | Proves |
|---|---|
| `conformance_test.exs` | The shared vectors: fingerprints and every admission outcome, in the documented order |
| `convert_test.exs` | Signals and descriptors round-trip the wire; unknown types and missing times refused, not guessed; envelopes verify only with the pinned key and algorithm, untampered; Ed25519 only when allowed; version compatibility by major; the TLS profile values |
| `tls_test.exs` | Mutual TLS with ML-DSA-87 certificates on both sides and the hybrid group; a peer that only allows ECDSA can't verify an ML-DSA certificate |
| `runtime_test.exs` | The OTP floor per release line, including below-floor and unsupported lines |
| `keys_test.exs` | A generated key file (private at mode 0600) signs what the pinned public file verifies; bad files are errors, not keys |

### healer — 369 tests, 96.2% coverage (as of app commit `2dbe643`, branch `oidc`; the table lists the main suites)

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
| `healing/units_test.exs` (7) | The policy gate's guards in order and the whole autonomy table, the kill switch dropping to observe; runbook matching and param filling; the intent-log chain, and an edited entry breaking `verify/0` at that entry; verdicts unknown/degraded/healthy and `since` |
| `healing/healing_test.exs` (6) | End to end over real gRPC with a real `HealProbe` and a pinned ML-DSA-87 key: a degraded patient is treated, verified healthy and kept; a relapse during the settle window rolls back every reversible step; a step the probe refuses rolls back the steps before it; level 3 waits for approval and runs once approved; no connected probe means `verdict_unknown` and nothing runs; a failing undo freezes the patient and the next proposal is denied `frozen` |
| `learning/ladder_test.exs` (2) | Learning end to end over real gRPC with a real `HealProbe`: an incident no runbook treats; an operator's proposal waits for approval (`operator_proposed`), is approved and kept, and becomes a candidate with the exact trigger and scope; nothing becomes a runbook without a named human; after promotion the next identical incident is proposed by the learned runbook and still waits for approval (`learned_assist`) with advice from the first; its run goes to the runbook's record, not a new candidate; both reports are written; the intent log verifies. A treatment rolled back in its settle window never becomes a candidate |
| `learning/learning_test.exs` (42) | **Candidates**: only kept (never rolled back, frozen, denied, unapproved or a runbook's own run); never when any sender of the incident is outside the treatment's senders, nor from signals alone, an overflow incident or steps not all applied; evidence and pending candidates capped; a promoted trigger takes no more. **Promotion**: `by` required and never `heals`; exact scope copied; config names never taken; rejected stays rejected; retired never matches; names keep only safe characters. **Learned runbooks**: exact match, config first, the cache (TTL, invalidation, a database that can't be read); demotion after 2 of 5; graduation off by default, after n kept in a row when on, never at level 3, forward-only or before the last change; config runbooks' records. **Gate**: `tighten` only ever turns auto into approve. **Operator proposals**: every input checked, a raising one doesn't take the healer down. **Scribe**: written once; update, delete and a second summary refused by the database; outcomes; a peer's backticks, newlines and pipes stay in one code span. **Similar**: tiers and scores, outcomes, advice wording, bounded by limit, window, scan and text size. **Server**: startup sweep, a bad event, disabled. **CLI and Mix task** |
| `approvals/approvals_test.exs` (23) | **Rules**: one approver for reversible level 3, two for forward-only and level 4, per patient glob, clamped; the steps hash covers id, patient, executor, level, steps and params in any key order. Refusals: wrong role, deny-only can't approve, unknown approver, no `by`, deny without a reason, self-approval, the same person twice, a stale hash. A changed treatment or a changed or retired runbook voids the request; an expired one never runs (on answer or by sweep); bounds per patient and in total deny with `approval_queue_full`; orphan treatments get a request; the gate's recheck at the last approval leaves earlier approvals in place. Intent log order (`approval` before `approved` before `apply_intent`) and `verify/0`; a pending request blocks re-proposals for its incident; the kill switch is logged first; a raising answer doesn't take the healer down |
| `approvals/approvers_test.exs` (9) | Globs and roles; role parsing refuses junk and scoped `kill_switch`; save validates, is bounded (1000) and audited; tokens: format, only a PBKDF2 hash stored (redacted in inspect), wrong secret, unknown credential, rotation revokes, revoke and disable take effect, no token in the intent log; pluggable identity methods (one that doesn't say its method is not taken); `mix healer.approvers` |
| `approvals/oidc_test.exs` (27) | Against a local fake OpenID provider (`Healer.FakeIdP`: keys it makes, discovery, a JWKS it rotates, the device flow, over http or https with a test CA). **JWT**: RS256, RS384, PS256, ES256, ES384, ES512 and EdDSA verify; another key, a changed payload or signature fail; `none`, `HS256/384/512` (also an HMAC keyed with the public JWK) and `crit`/`jku`/`jwk`/`x5u`/`x5c` headers refused; malformed and oversized tokens; keys must fit (`kty`, `crv`, `alg`, `use`, `key_ops`, sizes, RSA under 2048 bits refused); ECDSA signatures of the wrong size or zero. **Claims**: wrong `aud`, `azp`, unknown or missing `iss`, expired (skew honoured), `nbf` and `iat` in the future, too old, missing or non-numeric times, bad `sub`, an access token where an ID token is expected and the reverse, nonce. **Keys**: an unpublished `kid`, no `kid` with one or two fitting keys, a `kid` of the wrong kind, a forged signature; **kid rotation** picked up with one fetch, made-up `kid`s don't refetch within the interval; TTL refetch, stale keys while the provider is down, then refused; discovery naming another issuer; JWKS over `max_keys`; https with the pinned CA, another CA refused, http JWKS for an https issuer refused; not JSON, not an object, too large, slow, 404. **Mapping**: **unknown subject refused**, revoked link, disabled approver; a new personal token keeps the link; email off by default, then only `email_verified: true` in an allowed domain; **group roles off by default**, then added for that request only, never stored, never making an approver; links unique, checked and audited; `mix healer.approvers oidc`. **Config**: every bad provider stops the healer. **API**: the **device flow** against the fake provider, then the ID token on `whoami` and `approve` next to a personal token; the intent log's `approval` entries name the issuer and subject, or the token's credential, and hold no token; refused OIDC tokens count as failed attempts; rate limit per identity |
| `approvals/router_test.exs` (15) | The API: no token, wrong token, throttled failures (a valid token still passes), revoked token; whoami; list and show only patients the approver has a role for (`404` otherwise, nor answerable); approve needs and checks the hash; deny needs a reason; partial approvals, expired (`410`), policy refusals (`409`); body cap and JSON; rate limits per token and per address; the kill switch role; API and IEx share the rules; plaintext only on loopback |
| `approvals/webhook_test.exs` (17) | Config refusals (short or equal secrets, http off loopback, bad ids, patients, CA file, duplicates; JSON file). Deliveries to a real local receiver: signature verified as documented, no secrets in the body, update events, only the webhook's patients, retries with the same delivery id then giving up, bounded queue, unreachable and https errors. Callbacks: a relayed approval counts; refused for a wrong secret, malformed or missing signature, unknown webhook, old or future timestamp, malformed fields, unknown approver, approver who didn't opt in, wrong role, patient outside the webhook's scope, stale steps, deny without a reason, a **replayed nonce**, a webhook with no callback secret, nonce table full; relays alone can't complete a two-person request; per-webhook rate limit |
| `healing/edges_test.exs` (5) | A step no probe can take times out and rolls back; an executor crash leaves the treatment `interrupted`; treatments left mid-flight are interrupted at startup; approving something not waiting; no signing key, no signing |

### heals CLI — 21 tests, 97% coverage

`apps/heals_cli/test/login_test.exs` (6): `heals login` against a fake
provider: the device flow (code shown, polling at the interval, slower after
`slow_down`), the session saved 0600 in a 0700 folder with no temporary file
left and no token printed; API calls send its ID token, a personal token
wins; refresh when it expires within a minute (rotated or kept refresh
token), refused refreshes, no refresh token; `access_denied`,
`expired_token`, the code running out, provider errors with control
characters stripped; discovery naming another issuer, no device or token
endpoint, an ID token from another issuer or client, expired, or with
another nonce; `--send access_token`; `logout`; TLS to the provider (system
or pinned CA, TLS 1.3, plain http only to loopback).

`apps/heals_cli/test/cli_test.exs`: usage and exit codes; the token from a
file (warning when others can read it) or the environment, never a flag;
list, show, approve (sends the hash it printed; `--steps-hash` refuses a
changed request), deny (needs a reason), whoami, kill switch; ids escaped
into one path segment; every refusal explained; https needs a CA file and
offers only TLS 1.3 with ML-KEM groups, SNI off for IP hosts; plain http only
to loopback; a real request over loopback.

### patient zero — 28 tests, 99% coverage

The demo patient doubles as the first eval scenarios. Tests prove each fault
does what it says and each expected heal works: a poison order makes OTP give
up and `quarantine_message` + `restart_child` heal it (and quarantine rolls
back); a slow payment gateway makes charges time out and recover; a slow
event sink grows its mailbox and drains.

### Go

| Package | Tests | Proves |
|---|---|---|
| `protocol/conformance` | 3 | Go verifies the same vectors: fingerprints; ML-DSA-87 (`crypto/mldsa`), ECDSA P-384 and Ed25519 signatures; and `TestAdmissionOrder` runs every admission vector, with its full context, through `protocol/admission` and gets the same decision as Elixir |
| `heal_k8s/internal/detect` | 12 | Restart = crash, OOM kill, first sighting ignores past restarts but reports a current crash loop, start failures once on entry, readiness lost, unlabelled pods ignored, replicas share a source, stuck rollouts |
| `heal_k8s/internal/signal` | 3 | Symptom to wire; unknown severity and unrepresentable data refused |
| `heal_k8s/internal/watch` | 1 | Informers (fake clientset) turn object changes into symptoms |
| `heal_k8s/internal/remedy` | 27 | Against a client-go fake clientset: the catalogue and its descriptors; `rollback_rollout` returns to the previous revision (without copying the ReplicaSet hash label) and its undo restores the template; no previous revision is an error; `scale` bounds (0–50, whole numbers) and undo; `restart_rollout` sets its annotation and can't be undone; and **a treatment for `checkout` never reaches `payments`**, for every remedy, plus malformed workloads refused. `isolate_workload`: level 3; refused without `--networkpolicy-enforced`; a deployment or a pod gets exactly one policy with the right selector, DNS only, owner and labels; rollback deletes only it (not a same-named replacement, not a policy heals didn't make) and a second one fails; a pod label that can't be set leaves no policy; another patient's or namespace's target, host network, no patient label on the template refused; a second isolation refused, policy list bounded; apply rechecks the UID; allow rules, caps (8 rules, 8 ports, 8 labels) and CIDR width; `--isolation-keep-egress` parsing. `TestIsolateOnKind` runs only with `HEALS_KIND_KUBECONFIG` (below) |
| `heal_k8s/internal/treat` | 18 | Signed ML-DSA-87 steps: apply, then undo once (a second undo is refused); every refusal (forged signature, other patient, expired, unknown remedy, invalid params, replay, kill switch) runs nothing; per-patient rate limit; apply failure, deadline and failed undo reported as `FAILED`; without pinned keys nothing runs; `isolate_workload` on a fake cluster: another patient's pod refused and its nonce spent, apply, undo once |
| `heal_k8s/internal/link` | 19 | Hello/Welcome/batches/heartbeats, bounded buffer, reconnect, refusal backoff, one link per patient; TLS profile and hybrid PQ negotiated with P-384 and ML-DSA-87 certificates, no client certificate refused; delivery acks (ids, resend, retry, bound, old healer); remedies announced in Hello, a treatment from the healer runs and its result goes back on the stream; without an executor treatments are refused |
| `heal_k8s/cmd/heal-k8s` | 3 | TLS flags all or nothing (no silent plaintext); the profile is loaded; `--healer-key` files read (none means watch only, a missing file is an error) |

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
It earns its place: on 11 Dec 2026 it flagged new standard-library and
`golang.org/x/net` advisories (GO-2026-7038/7039/7051/7052, HTTP/2 and
`mime/multipart`) the day they appeared; the modules moved to the Go 1.27.5
toolchain and `x/net` 0.64.0.

**Supply chain of CI itself:** every action is pinned to a full commit SHA.

**Coverage exclusions:** generated code only (`Heals.V1.*` from the probe
protocol, `Opentelemetry.Proto.*` from the vendored OTLP schema) and test
support modules (`Healer.DataCase`, `Healer.TestPKI`, `Healer.TestRemedies`,
`Healer.LearningFixtures`, `Healer.ApprovalFixtures`). Generated code is also excluded from formatting.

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
| TLS handshakes with OpenSSL | TLS 1.2, X25519/P-256 and AES-128 refused; hybrid-only and ML-KEM-1024-only accepted; Go negotiates `SecP384r1MLKEM1024`; the Rust and Python SDKs complete a handshake with a server offering only `mlkem1024` |
| ML-DSA-87 PKI end to end | OpenSSL, the Go operator and a BEAM probe connect to the healer with ML-DSA-87 certificates on both sides; the operator's certificate claiming a patient it isn't allowed gets `not_authorized`. Found: Go reads only seed-only ML-DSA keys |
| Postgres with TLS 1.3 only | The healer connects with TLS 1.3, AES-256-GCM, P-384 |
| Official OpenTelemetry Go exporter | Protobuf with gzip, error span becomes an incident with hex trace id |
| **heal-k8s acts** (kind) | `checkout` deployed a crashing revision (`FAULT=crash`, revision 2). The healer proposed runbook `checkout/crash_loop_after_deploy`; `rollback_rollout` was applied 33 ms later (the Kubernetes update took 6 ms); the healthy pod was back within 8 s; kept after the 10 s grace and 30 s settle window. The cluster was deleted afterwards |
| **heal-k8s isolates** (kind 0.30, kindnet) | `HEALS_KIND_KUBECONFIG=<kubeconfig> go test -run TestIsolateOnKind -v ./internal/remedy` in `probes/heal_k8s`: for `deployment/checkout` and then one of its pods, traffic to and from checkout stopped while DNS still resolved and the other workload kept its own traffic; after rollback both directions worked again, no policy was left, a second rollback failed. `deploy/rbac.yaml` checked with `kubectl auth can-i`: networkpolicies create, delete, list only in the patient namespace, never update or patch. The cluster was deleted afterwards |
| **Learning down the ladder** (`tools/dev/learning-demo.sh`) | An operator's approved, kept fix became a candidate, a human promoted it, and the next identical incident was proposed by the learned runbook, waited for approval and was kept; report and similar incidents printed by `mix healer.learning` (below) |
| **Approvals** (`tools/dev/approvals-demo.sh`) | A level 3 reversible treatment listed by `heals approvals` and approved by one person with `heals approve` over TLS; a forward-only one approved by carol through the signed webhook callback and by alice through the CLI, bob (deny only) refused; both kept; the intent log verified (below) |
| **The first heal** (`tools/dev/heal-demo.sh`) | Patient zero's crash loop, healed end to end on running processes: proposed (runbook `patient_zero/orders_gave_up`, level 2, auto in `assist`), then `quarantine_message` and `restart_child` signed with ML-DSA-87 and applied in 25 ms; the orders subtree stayed up; kept after the 30 s settle window; the intent log chain verified |

### Learning down the ladder, live

`tools/dev/learning-demo.sh` (app commit `7148f0c`), run on 11 Dec 2026
against a real healer (its own database, `heals_learning_demo`, in the dev
Postgres; healer started and stopped by the script; settle window shortened
to 3 s and quiet period to 4 s for the demo). A demo patient's price cache
goes stale and its probe reports crashes; no runbook treats it:

```
15:01:56  incident f3eb048c-… open: crash cache/prices "stale entries"
15:01:58  treatments proposed by heals: 0
15:01:58  == 2. alice proposes reset_cache, and approves it
15:01:58  proposed eb80754d-…: decision approve (proposed by alice (operator_proposed))
15:02:02  treatment eb80754d-…: kept
15:02:02  == 3. heals records a runbook candidate; bob promotes it
9395c4ca-…  pending  `learning_demo` `crash` `cache/prices` `stale entries`
    steps: `reset_cache {}`; executor `patient`; senders `patient`; level 2; reversible true; kept 1x; evidence 1 incident(s)
Promoted: learned/learning_demo/crash/8f5462729592 (assist), by bob.
15:02:02  == 4. the cache goes stale again: the learned runbook proposes, and waits for approval
15:02:02  incident f3a3f28f-…: runbook learned/learning_demo/crash/8f5462729592
15:02:02  decision approve (Learned from 1 kept treatment(s); promoted by bob. (learned_assist))
15:02:02  advice: a similar incident (f3eb048c, same fingerprint) was healed and kept last time
15:02:06  treatment 1a4977f1-…: kept
```

Then, from a separate OS process, `mix healer.learning report` printed the
second incident's report (outcome kept; timeline from first signal through
proposed, approved by alice, applied, verifying, kept, closed; one signal from
`loopback:learning_demo`; the treatment by runbook
`learned/learning_demo/crash/8f5462729592`, decision approve
`learned_assist`, verification healthy, the advice; intent log seq 9–14 with
hashes; the first incident as similar, fingerprint, score 1.0, kept), and:

```
$ mix healer.learning similar f3a3f28f-…
f3eb048c-…  fingerprint 1.0  kept  `learning_demo` `crash` `cache/prices` `stale entries`  first seen 2026-12-11T15:01:55.977769Z
$ mix healer.learning runbooks
learned/learning_demo/crash/8f5462729592  [learned, database, assist]  runs 1: kept 1, rolled back 0, failed 0, success 100%; last: kept
```

For the second incident the step was applied 14 ms after alice's approval.
The script stopped the healer it started; no process was left running.

### Approvals, live

`tools/dev/approvals-demo.sh` (app commit `ed77a2f`), run on 12 Dec 2026
against a real healer in its own database (`heals_approvals_demo`), with the
approvals API on `https://localhost:7490` (dev P-384 certificates), the
`heals` CLI escript, and `tools/dev/approvals_receiver.py` as the webhook
receiver on 127.0.0.1:7491. Approvers from `mix healer.approvers`: alice
(`approvals_demo=approve`), bob (`*=deny`), carol (`approvals_demo=approve`,
relays `oncall`); each token printed once into a file with mode 0600. Settle
window shortened to 3 s.

```
21:36:28  receiver: listening on 127.0.0.1:7491, relaying as carol
21:36:29  probe linked: approvals_demo, remedies failover_db (L3, reversible), purge_queue (L3, forward-only)
21:36:29  == 1. the primary database fails: a level 3 reversible treatment waits for one approver
21:36:30  receiver: verified dev.heals.approval.requested (delivery 47a865ba): request b2af23ef approvals_demo failover_db reversible, state pending, approvals 0/1
21:36:30  treatment 087b60df-ae7c-4b58-aa72-39a507fa962d: awaiting_approval (The primary database is down: fail over to the replica. (needs_approval))

alice$ heals approvals
  b2af23ef-c93c-4ede-a71c-7b029d8cf605  approvals_demo  level 3 reversible  failover_db  approvals 0/1  expires 2026-12-11T22:06:30.031222Z

21:36:31  receiver: verified dev.heals.approval.updated (delivery fcbc6916): request b2af23ef approvals_demo failover_db reversible, state approved, approvals 1/1

alice$ heals approve b2af23ef-c93c-4ede-a71c-7b029d8cf605 --reason "replica is healthy, failing over"
  Approving:
    step 1       failover_db {}  (reversible, level 3, blast radius application)
    steps hash 9527604e94c01302d67d69165e911f820948e491a7354e9b3df88e9bb2832a38b8ed82c1614be5a6205d7a3b890081ea
  Approved: the treatment starts now.

21:36:34  treatment 087b60df-ae7c-4b58-aa72-39a507fa962d: kept; database ok
21:36:34  == 2. the orders queue is poisoned: a forward-only treatment needs two distinct approvers
21:36:35  receiver: verified dev.heals.approval.requested (delivery 4f6e8807): request d2a52cba approvals_demo purge_queue forward-only, state pending, approvals 0/2
21:36:35  receiver: relayed carol's approval of d2a52cba-3201-48de-9986-a99804ece74c: 200 {"state":"pending","remaining":1}
21:36:35  receiver: verified dev.heals.approval.updated (delivery 00562950): request d2a52cba approvals_demo purge_queue forward-only, state pending, approvals 1/2
21:36:35  treatment 5aaf2774-ee01-4593-bba5-108ad33edbed: awaiting_approval (The orders queue is poisoned: purge it. (needs_approval))
21:36:35  the webhook receiver gets the signed request and relays carol's approval

alice$ heals show d2a52cba-3201-48de-9986-a99804ece74c
  Request d2a52cba-3201-48de-9986-a99804ece74c  (pending)
    patient      approvals_demo
    incident     9ec8acd0-d433-4daa-881e-719f3d7b92a0: crash queue/orders 
                 1 signal(s), first 2026-12-11T21:36:34.973557Z, last 2026-12-11T21:36:34.973557Z
    verdict      degraded (last failure 2026-12-11T21:36:34.973557Z)
    proposed by  runbook approvals_demo/queue_purge 
    gate         approve: The orders queue is poisoned: purge it. (needs_approval)
    level        3, forward-only
    step 1       purge_queue {}  (forward_only, level 3, blast radius application)
    steps hash   84b6861ff4ad9b1a55b5161b869c9e8fa83ef1d503ed0bdaddf8a1a6a26beeedf9ba244a4645d7e373dfa2ddb4d3bf54
    approvals    1 of 2
    approved by carol via webhook:oncall at 2026-12-11T21:36:35.162452Z: approved by carol in the on-call tool
    expires      2026-12-11T22:06:35.114872Z
    advice       -
    timeline     15 proposed, 16 approval_requested, 17 approval

21:36:35  bob may only deny; he tries to approve

bob$ heals approve d2a52cba-3201-48de-9986-a99804ece74c
  refused (403): you don't have the role for this

21:36:36  receiver: verified dev.heals.approval.updated (delivery 85722b56): request d2a52cba approvals_demo purge_queue forward-only, state approved, approvals 2/2

alice$ heals approve d2a52cba-3201-48de-9986-a99804ece74c --reason "poison message confirmed"
  Approving:
    step 1       purge_queue {}  (forward_only, level 3, blast radius application)
    steps hash 84b6861ff4ad9b1a55b5161b869c9e8fa83ef1d503ed0bdaddf8a1a6a26beeedf9ba244a4645d7e373dfa2ddb4d3bf54
  Approved: the treatment starts now.

21:36:40  treatment 5aaf2774-ee01-4593-bba5-108ad33edbed: kept; queue ok
21:36:40  intent log for 5aaf2774-ee01-4593-bba5-108ad33edbed: proposed approval_requested approval approval approved apply_intent applied verifying kept
21:36:40  intent log verifies: :ok
```

The script stopped the healer and the receiver it started and removed its
temporary secrets; no process was left running.

### OIDC sign-in, live

`tools/dev/oidc-demo.sh` (app commit `2dbe643`, branch `oidc`), run on 12 Dec
2026 against **Keycloak 26.8.2 in Docker**
(`quay.io/keycloak/keycloak:26.8.2@sha256:b12c63c2...`), published on
`127.0.0.1:7492` only, https with the dev P-384 certificate, a throwaway
realm imported at start: a public client `heals-cli` with the device grant
and a group-membership mapper (`groups` claim), users alice, bob (group
`oncall`) and mallory with random passwords made for the run, a random
bootstrap admin. Keycloak signed with RS256. The healer runs in its own
database (`heals_oidc_demo`), approvals API on `https://localhost:7490`,
OIDC on for the realm with Keycloak's CA pinned, `map_by` subject then
verified email (`example.com`), and `HEALS_OIDC_GROUP_ROLES=oncall:oidc_demo=approve`.
Approvers: alice (`oidc_demo=approve`, linked to her Keycloak subject) and
`bob@example.com` (stored role `*=deny` only); mallory is no approver. The
script signs each person in at Keycloak's device page and grants consent as
a browser would. Settle window shortened to 3 s.

```
starting Keycloak (quay.io/keycloak/keycloak:26.8.2@sha256:b12c63c23040beff917078db3d32acfefae21383dc96362cd4b47dd7a9e3ec43) on 127.0.0.1:7492
provider up: https://localhost:7492/realms/heals

== approvers (mix healer.approvers)
Saved: alice (oidc_demo=approve).
Linked: alice signs in as 6f1c9a52-0d0e-4a1b-9c55-a11ce0000001 at https://localhost:7492/realms/heals.
Saved: bob@example.com (*=deny).
alice  "Alice"  enabled  roles: oidc_demo=approve  relays:   active tokens: 0  oidc: https://localhost:7492/realms/heals|6f1c9a52-0d0e-4a1b-9c55-a11ce0000001
bob@example.com  "Bob"  enabled  roles: *=deny  relays:   active tokens: 0

alice$ heals login --issuer https://localhost:7492/realms/heals --client-id heals-cli --idp-ca $certs/ca.crt
  To sign in, open https://localhost:7492/realms/heals/device?user_code=ODZE-WKTG
  and enter the code: ODZE-WKTG
  Waiting...
  (in a browser, alice opens the page, signs in at the provider and grants access)
  provider: Device Login Successful
  Signed in to https://localhost:7492/realms/heals as alice@example.com. Session saved in .../sessions/alice.json (mode 0600).

bob$ heals login ...           (the same: Device Login Successful, bob@example.com)
mallory$ heals login ...       (the same: Device Login Successful, mallory@example.com)

session files:
  -rw-------@  alice.json
  -rw-------@  bob.json
  -rw-------@  mallory.json
22:11:29  probe linked: oidc_demo, remedy failover_db (L3, reversible)
22:11:29  == the primary database fails: a level 3 reversible treatment waits for one approver
22:11:29  treatment 7a382cb3-d061-4ea0-9252-92b3707bec93: awaiting_approval (The primary database is down: fail over to the replica. (needs_approval))
22:11:29  mallory signed in at the provider too, but she is no approver

mallory$ heals whoami
  refused (401): the token was not accepted (wrong, revoked or expired; or your OIDC identity is not linked to an approver)

22:11:30  alice: linked by her subject at the provider

alice$ heals whoami
  alice (Alice)
    roles: oidc_demo=approve
    signed in: oidc 6f1c9a52-0d0e-4a1b-9c55-a11ce0000001 at https://localhost:7492/realms/heals
    kill switch: off

22:11:30  bob: mapped by his verified email; stored role *=deny, the group oncall adds oidc_demo=approve

bob$ heals whoami
  bob@example.com (Bob)
    roles: *=deny oidc_demo=approve
    signed in: oidc 6f1c9a52-0d0e-4a1b-9c55-b0b000000002 at https://localhost:7492/realms/heals
    kill switch: off

bob$ heals approvals
  270f699e-2031-4086-bab5-5ff4a387d30f  oidc_demo  level 3 reversible  failover_db  approvals 0/1  expires 2026-12-11T22:41:29.563919Z

bob$ heals approve 270f699e-2031-4086-bab5-5ff4a387d30f --reason "replica is healthy, failing over"
  Approving:
    step 1       failover_db {}  (reversible, level 3, blast radius application)
    steps hash 3cd2bfc059ea24800c53f8fbcaf5811909961997f7cbc82cf0e0e5d1305cfa2349ff9d6a33d397f96c434a386111a1a4
  Approved: the treatment starts now.

22:11:35  treatment 7a382cb3-d061-4ea0-9252-92b3707bec93: kept; database ok
22:11:35  intent log `approval`: by bob@example.com, channel api, auth {"credential":"email:bob@example.com","issuer":"https://localhost:7492/realms/heals","method":"oidc","subject":"6f1c9a52-0d0e-4a1b-9c55-b0b000000002","via":"email"}
22:11:35  intent log verifies: :ok

healer log: 01:11:30.115 [info] approvals: OIDC token refused: :unknown_subject
```

No token appeared in any output. The script removed the Keycloak container
(it has no volumes), stopped the healer and every `heals login` it started,
and deleted the realm file, passwords and sessions; no process or container
was left. The same script with `HEALS_DEMO_IDP=dev` (the tiny provider
`tools/dev/oidc_idp.exs`, ES256, no Docker) gave the same outcome the same
day: mallory refused, alice by subject, bob by email approving with the
`oncall` role.

### The Go SDK, live

`tools/dev/sdk-demo.sh`: checkout with its payment gateway down reports each
failure through the Go SDK. The healer matched `checkout/payment_gateway_down`,
and `open_circuit` was applied 16 ms after the proposal, checked and run by the
SDK. Every order succeeded from then on, and the treatment was kept after the
10 s grace and 30 s settle window.

## Known gaps

- **Unacknowledged batches live in memory.** Delivery survives dropped
  connections and healer restarts, not a probe restart. Durable spooling is
  planned.
- **OTLP/gRPC isn't served**, only OTLP/HTTP.
- **Generic exception types group too much.** Go's `*errors.errorString`
  puts unrelated errors of one service into one incident.
- **A treatment result sent while the link is down is lost.** The healer
  treats the step as unanswered and rolls back; redelivering results is
  planned. Probe-side undo data is in memory, so a probe restart loses it.
- **Health contracts are the built-in v0 only** (crash or give-up in the
  window); configurable contracts (OPA/Rego) and latency/error-rate vitals
  are planned.
- **Kubernetes tests use a fake clientset**; the real-cluster checks (signals,
  the rollback heal, isolation) are manual, on kind. A fake clientset doesn't
  enforce delete preconditions or NetworkPolicy; the kind run does.
- **Learning is tested at small scale.** Similar-incident lookup and the
  Scribe are bounded by design (window, scan, limits, timeouts), but not yet
  measured against a large incident history.
- **Approvals at scale.** Requests, nonces and webhook queues are bounded,
  but not measured under load; old requests are kept (no retention job yet).
- **No load or soak tests yet**, and no fuzzing of the protobuf decoders;
  both are planned before the healer runs anywhere shared.
