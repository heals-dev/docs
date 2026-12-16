# 16 — How heals works, end to end

This walks through what is **built today** (app commit `395e4fe`, protocol
1.2), from the moment something goes wrong in a patient to the incident row
in the healer's database, the questions the healer can ask back, and the
signed, verified fix it applies. Paths are
in `heals-dev/app`. Where something is planned rather than built, it says so.

The design behind it: [02-architecture.md](02-architecture.md). The wire
contract: [14-protocol.md](14-protocol.md). The cryptography:
[15-cryptography.md](15-cryptography.md). How all of it is tested:
[17-testing.md](17-testing.md).

## The picture

```
 patient app (BEAM)              Kubernetes                  any app with OTel / Prometheus
 ┌──────────────────────┐        ┌──────────────────────┐    ┌────────────────────────────┐
 │ HealProbe            │        │ heal-k8s (Go)        │    │ OTel SDK exporter          │
 │  LoggerHandler ─┐    │        │  watch (informers)   │    │ Alertmanager webhook       │
 │  TelemetryRules ┤    │        │  detect (pure diff)  │    └─────────────┬──────────────┘
 │        Collector◄┘   │        │  link.Manager:       │                  │ HTTP(S) :7480
 │        Link ─────────┼──┐     │   one Link/patient ──┼──┐               │ OTLP protobuf/JSON, gzip
 │  Queries ◄───────────┼┐ │     └──────────────────────┘  │               │
 └──────────────────────┘│ │  gRPC ProbeLink, mTLS :7443   │               │
                         │ └──────────────┬────────────────┘               │
                         │                ▼                                ▼
                         │    ┌────────────────────────────────────────────────────┐
                         │    │ healer                                             │
                         └────┤  ProbeLink.Server ─► Session (one per stream)      │
                    Query     │      identity from cert ─► Triage ◄── Ingest.Router│
                              │                             │                      │
                              │      IncidentRegistry ─► Incident.Case (1/incident)│
                              │                             │                      │
                              │                        Postgres (incidents,        │
                              │                         signal_events)             │
                              └────────────────────────────────────────────────────┘
```

Every arrow into the healer carries **signals**. Every signal goes through the
same triage, whatever its source or language.

## 1. The signal

`libs/heal_core/lib/heal_core/signal.ex` (`HealCore.Signal`), and on the wire
`heals.v1.Signal`.

| Field | Meaning |
|---|---|
| `id` | 128 random bits, hex. A redelivery carries the same id. |
| `patient` | The app being healed: a name, not a host. |
| `kind` | `crash`, `supervisor_gave_up`, `telemetry`, `log`, `vital`, `drift`, `security` |
| `source` | What reported or failed: a child id, `deployment/checkout`, an alert name, a service |
| `subject` | Optional: which part (`container/app`, a supervisor, an exception type) |
| `severity` | `debug` < `info` < `warning` < `error` < `critical` |
| `at`, `data` | When, and a small map of scalar facts |

The **fingerprint** says *what kind of problem* this is, not which occurrence:

```
fingerprint = first 16 hex chars of sha256(patient ␟ kind ␟ source ␟ subject)
              (␟ is the byte 0x1F; a missing subject is the empty string)
```

It is computed the same way in Elixir (`Signal.fingerprint/1`) and Go
(`protocol/fingerprint/fingerprint.go`), and the conformance vectors pin it.
Two crashes of the same worker share a fingerprint, so they become one
incident.

## 2. Where signals come from

### 2a. BEAM probe (Elixir, in-process)

`libs/heal_probe`. A patient adds one child to its supervision tree:

```elixir
{HealProbe,
 patient: "payments",
 healer: "healer.internal:7443",
 tls: [certfile: "...", keyfile: "...", cacertfile: "..."],
 remedies: [HealProbe.Remedy.RestartChild],
 telemetry: [%{event: [:payments, :charge], when: &match?(%{result: :timeout}, &2), severity: :warning}]}
```

`HealProbe.Supervisor` starts, in order: the remedy allow-list
(`Remedies`), then, if a patient is given, the `Collector`, the `Link` (if a
healer is given) and `Hooks`. On start it checks the Erlang/OTP version
(`HealProtocol.Runtime`) and logs a warning if the release lacks a published
security fix; it never stops the app.

**Crashes and give-ups.** `Hooks` installs `HealProbe.LoggerHandler`, an
Erlang `:logger` handler. Elixir normally drops OTP's SASL reports (the one
that says a supervisor gave up), so the handler turns them on and adds a
filter that hides them from the console again: the app's logs look exactly as
before. `HealProbe.Signals.from_log_event/2` maps:

| OTP report | Signal |
|---|---|
| `{:supervisor, :child_terminated}` | `crash`; source = child id, subject = supervisor |
| `{:supervisor, :shutdown}` with `:reached_max_restart_intensity` | `supervisor_gave_up`, critical; source = supervisor |

A temporary child (a Task, say) that was killed or shut down on purpose is
not a crash. Only a short form of the reason leaves the app: crash reports
also carry process state and the last message, and those are never read.

**Vitals.** With `vitals:`, `HealProbe.Vitals` sends one `vital` reading
per vital every `vitals_ms` (5 s) for the health contract (8b): telemetry
events summarised (count, errors, mean, a histogram), polled numbers, or a
process's mailbox length. Counting is lock-free (ETS counters); only numbers
leave the app. An event's measurement beyond 1e15 (milliseconds for times)
is dropped, so it can't crash the reporter and lose the interval's readings.

**Telemetry.** `HealProbe.TelemetryRules` attaches one handler per rule. The
rule's `when/2` decides whether an event is a symptom; matching events become
`telemetry` signals with only scalar measurements and metadata.

**Buffering.** `HealProbe.Collector` holds signals in a bounded queue
(`max_buffer` 1000 signals and `max_buffer_bytes` 4 MiB, `batch_size` 100,
`flush_ms` 500). One fingerprint (one crash, one telemetry rule) may add at
most `fingerprint_limit` 10 signals per `fingerprint_window_ms` 1 s; the
rest are dropped and counted. When full it drops the oldest signal of the
fingerprint with the most buffered (the oldest of all when none has more
than one) and counts it, so one repeated failure can't push out the
patient's others; the count goes out as `SignalBatch.dropped`. A batch the
link can't take stays in the buffer.

**The link.** `HealProbe.Link` dials out (the app opens no port), sends
`Hello`, waits for `Welcome`, then sends batches and heartbeats. A separate
reader process forwards the healer's replies. On any failure it reconnects
with exponential backoff and jitter (0.5 s to 30 s); a `Refusal` backs off to
the maximum, and the backoff starts again at 0.5 s only after a session that
lasted 60 s. Before the `Welcome` it takes only a `Welcome` or a `Refusal`;
anything else ends the connection. Its unacknowledged batches hold at most
`max_pending_bytes` 8 MiB, the oldest dropped and counted. With `tls:` it
uses mutual TLS with the heals profile.

**Delivery (protocol 1.2).** If `Welcome.protocol_version` is set, the healer
acknowledges batches. Then each batch gets a `batch_id` and stays in
`pending` until its `BatchAck`:

```
probe                                    healer
  │ SignalBatch{batch_id: 7, signals}  ─►  │ store each signal (Triage)
  │                                       │
  │ ◄─  BatchAck{batch_id: 7, accepted, rejected, retry: false}
  │ drop 7 from pending
  ...  stream dies before the ack  ...
  │ (reconnect) Hello ─►  ◄─ Welcome
  │ SignalBatch{batch_id: 8, same signals}  ─►  stored once (signal id)
```

Pending is bounded (`max_pending`, 64). Past it the oldest batch is given up
and its signals are counted as dropped. `retry: true` means a signal failed
for a reason that may pass; the batch goes again at the next heartbeat.
`HealProbe.Link.status/0` reports `status`, `session_id`, `acks` and
`pending`. Pending batches live in memory: a restart of the app loses them.

### 2b. Kubernetes operator (Go)

`probes/heal_k8s`, binary `heal-k8s`. It watches labelled workloads and,
when the healer sends a signed treatment, acts on them through a closed set of
Kubernetes remedies (8i).

- **Opt-in by label.** Only objects labelled `heals.dev/patient: <name>` count
  (`internal/detect`). Pods are filtered by the label on the server side;
  deployments may carry it only on their pod template, so they are filtered
  in `detect`.
- **Watch.** `internal/watch` runs informers for pods and deployments and
  passes every old/new pair to `detect`.
- **Detect** is pure: it compares the object before and after a change.

| Change | Signal |
|---|---|
| A container's restart count went up | `crash`, subject `container/<name>` (`container/<name>@<pod-template-hash>` once it counts for the Deployment), reason from the last termination (`OOMKilled` adds `oom: true`, exit code) |
| First sight of a container in `CrashLoopBackOff` | `crash` (past restarts are never replayed) |
| Entering `ImagePullBackOff`, `ErrImagePull`, `CreateContainerConfigError`, `InvalidImageName` | `vital`, error, once on entry |
| A running pod loses readiness | `vital`, subject `readiness`, warning |
| A rollout hits `ProgressDeadlineExceeded` (again every 30 s while it lasts) | `vital`, source `deployment/<name>`, subject `rollout` |

The source is the pod's stable owner (`deployment/checkout`, not the pod), so
every replica's problem shares one fingerprint. `internal/signal` turns a
symptom into a wire signal (namespace and reason travel in `data`). Each
patient may send 20 symptoms a second, bursts of 100 (with more than ten
configured patients 200/n a second and bursts of 1000/n, so all of them
together fit the healer's 200 a second for the operator's certificate); the
rest are dropped and counted (`rate_limited`), so one patient's pods can't
crowd the others out of the operator's budget at the healer. Finding a pod's owner costs an API lookup
from a budget of 1 a second (bursts of 10) for each patient, under a total
that holds every configured patient's share, so flooding patients leave the
others theirs.

- **Links.** The protocol gives each stream exactly one patient, so
  `internal/link.Manager` opens one `Link` per patient on its first symptom.
  Each link has its own bounded buffer (1000), flush (500 ms), backoff,
  heartbeat and the same 1.2 delivery rules as the BEAM probe
  (`MaxPending` 64).
- **Watch scope.** The operator lists and watches pods and deployments only
  in the namespaces `--patients` names (one informer pair per namespace; a
  `--namespace` narrows it to one of them, and any other value stops it at
  start), and caches only the fields detection reads, bounded: a digest of
  each container's image, command and args, at most 32 labels (past that the
  patient label only), the controller reference only, at most 64
  containers; a pod the patient mapping refuses is a stub, and owner
  lookups keep the same slim fields, expired answers dropped on every insert.
  The pod cache holds at most `--max-pods` pods (default 1000) per patient
  and namespace, and per namespace for pods of unconfigured patients, and
  at most that times the number of shares in all; a pod past its share is
  never cached (its watch events are dropped before the informer), the
  first refusal of each share is logged, and a cached pod keeps its place
  until deleted. Pods are listed and watched without watch-list streaming,
  so every relist passes the cap. Its watch role is
  bound with a RoleBinding in each patient namespace, so a tenant in
  another namespace can't fill its memory.
- **Identity.** The operator's certificate names it
  (`spiffe://heals.dev/probe/k8s`) and the healer decides which patients it
  may speak for.
- **Flags.** `--healer`, `--kubeconfig`, `--namespace`, `--tls-cert`,
  `--tls-key`, `--tls-ca`, `--tls-server-name`, `--healer-key`,
  `--kill-switch`, `--networkpolicy-enforced`, `--networkpolicy-check`,
  `--networkpolicy-check-timeout`, `--isolation-keep-egress`,
  `-v`. The three TLS files go together: a partial set is a
  startup error, never a silent plaintext link. `--healer-key` takes
  comma-separated public key files of the healer to pin; without them the
  operator only watches and refuses every treatment. `--kill-switch` refuses
  every treatment while signals keep flowing.

### 2c. HTTP ingest (no probe at all)

`apps/healer/lib/healer/ingest/`. For apps that already export telemetry or
alerts. Default `127.0.0.1:7480`.

| Route | Accepts | Becomes |
|---|---|---|
| `POST /ingest/alertmanager` | Alertmanager webhook v4 (JSON) | One signal per **firing** alert labelled `heals_patient`; source = `alertname`; `heals_subject`, `heals_kind` optional; id = alert fingerprint + start time, so re-sends are stored once |
| `POST /v1/logs` | OTLP/HTTP, protobuf or JSON | Log records with severity ERROR or above → `log` (FATAL → critical) |
| `POST /v1/traces` | OTLP/HTTP, protobuf or JSON | Spans with status ERROR → `telemetry`; subject = exception type, else span name |
| `POST /v1/metrics` | OTLP/HTTP, protobuf or JSON | Each gauge, sum or histogram data point → a `vital` reading named after the metric, for health contracts (8b); exponential histograms and summaries skipped |
| `GET /healthz` | | `ok` |

For OTLP the patient is the resource attribute `heals.patient`, else
`service.name`. That name comes from the sender: a collector or
Alertmanager shared by several patients' apps must set it (or the
`heals_patient` label) itself from a source it trusts, and each patient
should have its own token, scoped to it. An Alertmanager notification is
split by each alert's `heals_patient` (`Ingest.Alertmanager.split/2`), so a
shared Alertmanager needs no `group_by`: each alert is checked (32 levels,
50,000 values) and decoded on its own, an alert for a patient the token may
not name is refused, and the alerts kept share 50,000 values by patient
(`Healer.FairShare`). One patient's alert past a bound, of the wrong type, or
past its fair share is left out alone and logged (past a share within that
patient's log budget). Only the 4 MB body limit stays whole: bound alert
sizes at the source, or group by `heals_patient`, if one patient's alerts
can be huge. The content type is checked before the body is read, and a
refusal before the body is in closes the connection. Bodies and messages are cut to 200 characters; attributes are
not copied, since they often carry request data.

**Protobuf and JSON share one set of rules.** `Ingest.OTLPProto` decodes
protobuf with messages generated from the vendored opentelemetry-proto
v1.12.0 (`protocol/third_party/opentelemetry-proto`), converts it to the OTLP
JSON shape (camelCase, enum numbers, 64-bit times as strings, ids as hex),
and hands it to `Ingest.OTLP`. Protobuf requests get the OTLP export
response, with `partial_success` when signals could not be stored; JSON
requests get `{"accepted", "rejected", "skipped"}`. A protobuf resource,
scope or record that nests too deep, holds over 10,000 elements of its own,
or holds a field the decoder would refuse (a known field of the wrong wire
type, a bad field number, a packed run cut short, an enum value negative as
a 32-bit integer) is cut out of the bytes
before decoding and counted as rejected, and the rest of the export is kept:
one app's record can't make the healer refuse the signals of other patients
sharing a collector. OTLP JSON over a bound is refused whole, so it is taken
only from a token for one patient (or tokenless loopback ingest); any other
sender gets `415` and exports protobuf. A resource that names `heals.patient`
or `service.name` more than once is skipped and counted. A refused or trimmed export is logged with its sender, within
the sender's log budget.

**Body limits** (`Ingest.Body`): 4 MB on the wire; with
`Content-Encoding: gzip` inflating stops at 16 MB (a gzip bomb gets 413), and
a truncated stream is refused. Other encodings get 415. OTLP/gRPC (port 4317)
isn't served. These bounds hold for the whole body, before any share by
patient: a collector shared by several patients bounds its batches below
them, or batches per patient. A body refused for its size is logged with
its sender.

**Access.** Without TLS, ingest only starts on loopback
(`Ingest.Transport`). With `HEALS_INGEST_TLS_CERT/KEY` it serves HTTPS with
the heals TLS profile. With `HEALS_INGEST_TOKEN` every request but
`/healthz` needs `Authorization: Bearer <token>` (compared in constant time).

Each token is one sender for triage's caps and runbooks' `senders:`. The
short form is `ingest:token`. An entry of `tokens:` (`%{token: ..., patients:
[...], id: "shop-collector"}`) is `ingest:<id>`, or without `id:`
`ingest:` and the first 12 hex digits of the token's SHA-256; token values
and ids are unique, or the healer doesn't start. Earlier releases named entries `ingest:token-1`, `ingest:token-2`
and so on by position: a runbook whose `senders:` names one of those needs
`id: "token-N"` on that entry. A field of the wrong type in an OTLP or
Alertmanager body gets `400`.

A request carries at most 500 signals that its token may send, counted after
that filter and shared evenly between the request's patients. A token allowed
for several patients also has a bucket for each patient
(`patient_signals_per_second` 50, burst 500) below its own, so one app behind
a shared collector can't take the others' share. A signal whose patient isn't a
name triage stores (1 to 255 bytes of UTF-8, no NUL) is rejected before any
bucket is charged for it. Every rate-limit key (`Ingest.Throttle`) is copied
out of the request, and a part over 255 bytes is kept as its SHA-256, so no
key holds on to a body or grows with one.

An OTLP protobuf export over the item or element total shares the total
first between its patients, read on the wire (names the token may not
report for, and resources that name none or repeat it, share one part),
then between each patient's resources: small resources keep all their
records, and the largest give up the records past their share, counted as
rejected in the partial-success answer. An app can't shrink the others'
share by splitting its data into many resources. One patient past the
totals, however far, is levelled to its share the same way, so it can't get
the others' records refused; past as many patients as the smaller total, the
rest are measured as one group, so invented names can't grow the healer's
memory. A resource, scope or record holding a string that
isn't UTF-8 is left out the same way; the rest of the export is decoded.

**Connections.** Ingest and the approvals API accept connections through
`Healer.HTTP.Listener`, which counts them per remote address (an IPv6 /64)
before TLS and closes one past `max_connections_per_address` (128 ingest,
32 API). An IPv6 client is also counted by its /56 and /48
(`max_connections_per_ipv6_prefix`: 256 and 512 ingest, 64 and 128 API),
and the listener's total is 32 addresses' shares. `Healer.HTTP.Watchdog` closes a connection whose request, headers
and body, isn't in within `request_timeout_ms` (60 s ingest, 30 s API) of
the connection or of the previous answer; a connection serves at most
`max_requests_per_connection` (100); HTTP/2 isn't served. An answer sent
before the body was read closes the connection (`Healer.HTTP.Close`), so a
refused body is never read.

**Behind a proxy.** With `trusted_proxies` set (CIDRs, empty by default;
`HEALS_APPROVALS_TRUSTED_PROXIES`, `HEALS_INGEST_TRUSTED_PROXIES`), a
request from a trusted proxy counts under its client's address
(`Healer.HTTP.Forwarded`): the rightmost address in `forwarded_header`
(`x-forwarded-for` or `forwarded`) that is no trusted proxy; the header of
any other peer is never read. That address keys every per-address limit,
and while the request is handled it holds one of the client's
`max_connections_per_address` (past them, `429` before the body is read).
The proxy's own connections are held only to `max_connections_per_proxy`
(unset by default) and `max_connections`. So one client behind the proxy
can't hold the others' share. Without `trusted_proxies`, or behind a tunnel
that writes no forwarding header, every client shares the proxy's address,
and the proxy must limit connections per client and buffer each request.

## 3. The probe link (gRPC)

`protocol/heals/v1/probe.proto`, package `heals.v1`, protocol **1.3**. One
bidirectional stream per probe: `ProbeLink.Connect(stream ProbeMessage)
returns (stream HealerMessage)`.

| Probe → healer | Healer → probe |
|---|---|
| `Hello` (patient, probe kind and version, protocol version, remedies, queries, a fresh 16-byte nonce) | `Welcome` (session id, max batch, heartbeat seconds, protocol version) |
| `SignalBatch` (signals, dropped, batch id) | `BatchAck` (batch id, accepted, rejected, retry) |
| `Heartbeat` | `Heartbeat` |
| `QueryResult` | `Query` (read-only question) |
| `TreatmentResult` (section 8) | `TreatmentRequest` with a `SignedEnvelope` (section 8) |
| | `Refusal` (reason, detail) |

The healer's side is `Healer.ProbeLink.Server`, which drives
`Healer.ProbeLink.Session`, a pure state machine: `handle(message, session)`
returns the replies and whether to keep the stream open.

The session id is the probe's nonce in hex, a dot, then 16 random bytes of the
healer's in hex. A probe drops a Welcome whose id doesn't start with its own
nonce, and every signed step names its session, so a step is good on one
connection only. Every link bounds what it takes: 64 KiB per message from the healer,
64 KiB per signal, 1 MiB per batch, 10 s to connect and 10 s for the Welcome;
the healer also limits each session to 200 signals a second (burst 1000).
The BEAM probe refuses a healer message at its length prefix when it
declares more than 64 KiB (also one already buffered when it starts
watching the stream), closes a stream whose message stays incomplete for
more than 5 s, and closes one that sends more than 8 interim headers,
trailers or errors. The Go link ends a session past 1200 healer
messages a minute, and heal-k8s logs at most 10 refusals a minute per
patient.

```
awaiting_hello ──Hello ok──► ready ──SignalBatch──► store, maybe BatchAck
      │                        │──Heartbeat──► Heartbeat
      │                        │──QueryResult──► to the waiting caller
      └──anything else──► Refusal, close      └──second Hello──► Refusal, close
```

Hello is refused for: a different major protocol version
(`unsupported_protocol_version`), no patient, a remedy descriptor that
doesn't validate, or a patient the certificate doesn't allow
(`not_authorized`). In a batch: signals over the advertised maximum (500) are
cut and counted; a signal naming another patient is dropped; one bad signal
never stops the rest or the session.

## 4. Identity: who may report for whom

`Healer.ProbeLink.Identity`. With TLS on, the healer requires a client
certificate signed by its CA (`verify_peer`, `fail_if_no_peer_cert`), and
reads a SPIFFE URI from its subject alternative names:

| Certificate URI | Identity | May report for |
|---|---|---|
| `spiffe://heals.dev/patient/payments` | one patient | `payments` only |
| `spiffe://heals.dev/probe/k8s` | a multi-patient probe | what `HEALS_MULTI_PATIENT_PROBES` says (`k8s:*`, or `k8s:checkout,payments`); default nothing |
| another trust domain, other URI, no SAN | unknown | no one |

Under TLS, a stream whose certificate can't be read is `unknown` (fail
closed). Without TLS (loopback only) the patient in `Hello` is trusted; that
mode exists for local development.

## 5. Triage and incidents

`Healer.Triage.ingest/1` is the one door for every signal (probe or HTTP):

1. Key = `{patient, fingerprint}`.
2. Look up the incident process in `Healer.IncidentRegistry`; if there is
   none, start `Healer.Incident.Case` under `Healer.IncidentSupervisor`.
   Concurrent first signals still make exactly one incident.
3. Call `Case.record/2` (timeout 5 s). If the process died between lookup and
   call, look again, up to 3 times; then `incident_unavailable`.

`Healer.Incident.Case` is **one process per open incident**, the only writer
for its row, so updates never race. It:

- resumes the open incident from Postgres on start, and arms its quiet
  timer either way. With none open, it creates the incident together with
  the first signal it admits, in one transaction;
- stores each signal in `signal_events` with
  `on_conflict: :nothing` on `(patient, sender, signal_id)`: a redelivered
  signal is ignored, which is what makes probe resends safe. A redelivery
  that arrives after its incident closed opens no new incident: its answer
  is the incident that holds it, and the process ends. So no incident has
  zero signals;
- raises severity only upward and moves `last_seen_at` only forward;
- closes itself after `quiet_after_ms` (5 min) with no new signals; a close
  the database refuses is tried twice more, then the process ends and the
  row stays open until its next signal or the next start. Incident
  processes aren't restarted, so failing ones can't stop the supervisor;
- emits `[:healer, :incident, :opened | :updated | :closed]` telemetry.

On startup a task closes incidents that went quiet while the healer was down
(`Incidents.close_stale/1`).

Before any of this, `Triage.normalize/1` rejects a signal whose time isn't a
date-time or is before 1970, or whose kind or severity isn't one of the
protocol's (`{:invalid_signal, field}`), so no signal can make an incident's
insert fail under the open lock; times are stored in UTC. Caps: 100 open
incidents a patient, 500 a sender, 5000 in all, past which signals go to an
overflow incident. A sender's 500 are shared fairly between its patients
(`Healer.FairShare`): at the cap, a patient holding less than the cap
divided by the number of the sender's patients with open incidents still
opens one, the largest holders overflow first, and twice the cap bounds the
sender in all.

Tables (`priv/repo/migrations`): `incidents` (unique on patient +
fingerprint for open incidents; status, counts, first/last seen) and
`signal_events` (unique on patient + sender + signal id).

## 6. Asking back: introspection

`Healer.Introspect.query(patient, name, args)` sends a `Query` down the
probe's stream and waits for the `QueryResult` (default 5 s).
`Healer.Introspect.probes/0` lists connected probes and what they offer. A
BEAM probe answers (`HealProbe.Queries`):

| Query | Answers |
|---|---|
| `vm` | OTP release, uptime, process/port/atom counts and limits, memory |
| `top_processes` (`by`: memory, message_queue_len, reductions; `limit` ≤ 50) | the top processes, with the value they were ranked by |
| `process_info` (`name`) | counters for one registered process |
| `supervision_tree` (`supervisor`, `depth` ≤ 4) | children, nested: at most 100 a supervisor and 1000 in all, ids cut to 200 bytes, about 128 KiB in all, `"truncated": true` when some were left out; a supervisor of more than 1000 children is answered with its counts only; one such query at a time |

Never returned: process state, messages, the process dictionary. Names are
matched against existing atoms only. At most 4 queries run at once, 2 s each,
in separate processes. The healer only accepts an answer on a session of the
patient it asked.

## 7. Cryptography in practice

`libs/heal_protocol/lib/heal_protocol/tls.ex` is the one TLS profile, used by
the probe link, BEAM probes, HTTP ingest and the database connection, and
mirrored in Go (`probes/heal_k8s/internal/link/tls.go`):

- TLS 1.3 only; cipher suite `TLS_AES_256_GCM_SHA384` only.
- Key exchange `secp384r1mlkem1024` (P-384 + ML-KEM-1024 hybrid) first, then
  `mlkem1024` (what the Rust SDK uses), then `secp384r1` for clients without
  ML-KEM. Every heals probe and SDK offers only ML-KEM-1024 groups.
- Certificate signatures: ML-DSA-87 first, then ECDSA P-384/SHA-384, RSA-PSS
  SHA-384. Go needs seed-only ML-DSA private keys.

**Plaintext only on loopback**, everywhere: the probe link, HTTP ingest, and
Postgres (`Healer.Repo` requires `HEALS_DB_CA` and verified TLS for any other
host). The healer refuses to start otherwise. A plaintext probe link and
tokenless ingest also need their opt-in (`HEALS_INSECURE_LOOPBACK=1`,
`HEALS_INGEST_INSECURE_LOOPBACK=1`) in dev; only the tests have them on by
default, and `tools/dev/healer.sh` sets what it uses.

**Treatment signatures** (protocol built, executor planned):
`HealProtocol.Envelope` signs and verifies `TreatmentStep`s with ML-DSA-87
(default), ECDSA P-384 (interim) or Ed25519 (refused unless allowed). A probe
pins each healer key with its algorithm, and an envelope must name the same
one. `HealProtocol.Admission` runs the checks in a fixed order, first failure
wins: `bad_signature`, `patient_mismatch`, `expired` (30 s skew), `replay`,
`unknown_remedy`, `kill_switch`, `rate_limited`, `invalid_params`.

**OTP floor.** `HealProtocol.Runtime` knows the oldest patch per release line
with every published security fix (28.5.0.10, 27.3.4.21, 29.2). The healer
refuses to start below it (`HEALS_ALLOW_VULNERABLE_OTP=1` overrides); probes
warn.

## 8. Healing: from incident to verified fix

Built in app commits `6f3c84e` (the loop, BEAM) and `395e4fe` (Kubernetes). The whole loop is deterministic: runbooks,
a policy gate and signed steps. No model is involved.

```
incident opened/updated ──telemetry──► Healer.Healing
                                         │ busy? (treatment running for the patient,
                                         │        unless the patient's own app runs it
                                         │        and this executor is another;
                                         │        per executor: this incident waiting for
                                         │        people or within the cooldown)
                                         ▼
                                  Runbooks.match ── none ──► nothing
                                         │ plan (steps)
                                         ▼
                                  Policy.decide ──► treatment row + "proposed" in intent log
                                         │
              deny ◄─────────────────────┼──────────► approve / suggest ── approval ───┐
                                         │                     request: people answer  │
                                         │ auto                                        │
                                         ▼                                             │
                                  Healing.Executor ◄───────────────────────────────────┘
                                         │ per step: intent → sign → send → await
                                         ▼
                                  probe: HealProbe.Executor (8 checks) → remedy → TreatmentResult
                                         │
                                         ▼
                  grace + settle window → Health.verdict(since: applied_at + grace)
                                   healthy ─► kept        otherwise ─► rollback
                                   (a containment step, isolate_workload: kept as contained)
```

### 8a. Remedies

`HealCore.Remedy` is the behaviour: `describe/0` returns name, level 0–4,
domain (app/infra/ops), reversibility and blast radius. The other callbacks
are `validate/1`, `apply/1` (returns undo data) and `rollback/1`.
`HealProbe.Remedies` is the allow-list, fixed when the probe starts; nothing
outside it can run. Built remedies:

- `HealProbe.Remedy.RestartChild`: forward-only, level 1.
- Patient zero's `QuarantineMessage`: reversible, level 2.

Params from the healer arrive as JSON: string keys, and numbers as floats
(`2` arrives as `2.0`). A remedy turns names into atoms only with
`String.to_existing_atom/1`, so a treatment can never create an atom.

### 8b. Health verdict and contracts (`Healer.Healing.Health`)

The verdict comes from the patient's **health contract**
(`Healer.Healing.Contracts`; reference: [21-health-contracts.md](21-health-contracts.md)).
Without one of its own, a patient has the built-in contract, version 0:

| Condition | Verdict |
|---|---|
| No probe connected for the patient | `:unknown` (never act) |
| A `crash` or `supervisor_gave_up` signal in the window (60 s) | `:degraded` |
| A rollout heal-k8s reports stuck (`vital` about `rollout`) in the window | `:degraded` |
| Otherwise | `:healthy` |

**Contracts are data**: per patient glob, in `config :healer, :contracts`
and optionally a JSON file (`HEALS_CONTRACTS_FILE`), checked when the healer
starts (a bad contract stops it, naming the contract, rule and field). Each
contract is a list of named rules, and keeps the built-in rules (`failures`;
`stuck_rollout`, a rollout heal-k8s reports stuck) unless it says
`builtin: false`:

```elixir
%{patient: "patient_zero",
  rules: [
    %{name: "charge_latency", vital: "payments.charge", agg: :p95, above: 250, window_ms: 30_000},
    %{name: "charge_errors", error_rate: "payments.charge", above: 0.5, window_ms: 30_000}
  ]}
```

Rules: `count:` of signal kinds (optionally by source, subject, severity),
`vital:` aggregated (`last`, `min`, `max`, `avg`, `sum`, `count`, `delta`,
`increase`, `p50` to `p99`), `growth:` (a vital's delta, for a mailbox),
`error_rate:` (errors over events, or two counters), `absent:` (no reading
in the window), and `adapter:` (an external engine such as OPA, config
only). Each compares with a number (`above`, `at_least`, `below`,
`at_most`) over its window (1 s to 15 min).

**The engine** (`Healer.Healing.Contract.Eval`) is pure and deterministic:
a rule and the readings in its window give `:healthy`, `:degraded` or
`:unknown` and the evidence (value, threshold, samples, window). The
patient is `:degraded` if any rule is, else `:unknown` if any rule is, else
`:healthy`. Readings are `vital` signals (source = the vital's name; data
`value`, `count`, `errors`, a histogram in `bounds` and `buckets`,
`cumulative` and `series`), read only as numbers within ±10^15, from the
BEAM probe's `vitals:` (2a), an SDK, or OTLP metrics (2c). Bounded: the
newest 1 000 readings a rule, 256 senders, 5 s for the whole evaluation
(past it `:unknown`), 32 rules a contract.

Each window goes by when a signal **occurred** (`occurred_at`), not when it
arrived. So a crash from just before a fix that lands in the next batch
doesn't count against the fix. `since:` narrows every window but an
`absent:` rule's, which is how a treatment is verified. The healer's own
breach signals never count.

**Breaches become incidents.** `Healer.Healing.Contract.Watch` evaluates
the contract of each connected patient that has rules of its own every 5 s.
A `degraded` rule raises a signal of kind `vital`, source
`contract/<rule>`, the rule's severity and evidence, from the principal
`healer:contract`, which no certificate or token can have; again every 30 s
while it lasts. A runbook with `contract: "<rule>"` treats it (8c).

### 8c. Runbooks (`Healer.Healing.Runbooks`)

Data in `config :healer, :runbooks`. Each runbook has:

- a name, a patient (or `:any`), and a signal kind;
- an optional source and subject;
- a reason;
- steps (remedy plus params);
- `executor:` which probe may run its treatment, judged by the probe's
  certificate, never by what its Hello claims: `:patient` (default, the
  patient's own in-app or SDK probe), `:probe` (a multi-patient probe such as
  heal-k8s), or one exact principal such as `"probe:k8s"`;
- `senders:` whose signals can trigger it (`:patient`, `:probe`, `:ingest` or
  exact principals); the default is the executor's kind. A runbook matches only
  if the incident has a recent signal from an allowed sender.

Before a proposal is recorded, the healer reads a learned runbook again: one
retired while its incident was evaluated proposes nothing, and one demoted
to `assist` proposes with its new state.

A plaintext loopback probe (dev only) has no certificate, so it counts as
either kind for its own patient.

**A contract breach** (8b) is treated by a runbook with `contract:
"<rule>"` instead of a kind, source and subject. It matches only an
incident with the healer's own breach signal, and only while the rule is
breached counting the runbook's `senders` alone, so a principal the
runbook leaves out can't trigger it by feeding the rule. Patient zero's
`patient_zero/slow_payments` runs `open_circuit` when `charge_latency` is
breached.

Params may use `{{patient}}`, `{{kind}}`, `{{source}}` and `{{subject}}`,
filled in one pass over the runbook's own text, so a value that contains a
placeholder is inserted as it is. A filled step with more than 4 KiB of
params proposes nothing. The first match wins.

**Namespaces.** heal-k8s sends a symptom's namespace in its data, and the
incident's identity leaves it out. A runbook sees the namespace of the
newest signal of the incident from one of its senders, chosen among their
signals only, however many signals other senders add: `namespace: "<ns>"`
matches only that one, params may use `{{namespace}}`, and a step with a
fixed `"namespace"` param matches only an incident from that namespace. A
crash in one namespace of a patient can't start a remedy on the same-named
workload in another. A contract breach has no namespace, so a `contract:`
runbook with `namespace:` or a `"namespace"` step param stops the healer at
start. One in the database is refused when stored (a promotion fails with
`:contract_namespace`, and a constraint refuses such a row unless retired);
one stored before stops the healer at start, naming it, until it is
retired with `mix healer.learning retire <name>`. An incident with no signal from one of the runbook's
senders doesn't match it, and the match and the plan use one lookup of the
namespace. Crashes of one workload in two namespaces still share
one incident and its cooldown. Patient zero's runbook: when
`PatientZero.Orders.Supervisor` gives up, run `quarantine_message`, then
`restart_child` of that supervisor under `PatientZero.Supervisor`.

The checkout runbook (`checkout/crash_loop_after_deploy`): when
`deployment/checkout` crash-loops, run `rollback_rollout` with
`workload: "{{source}}"`, returning the deployment to its last revision known to work.
It is scoped to the `checkout` patient, so BEAM crashes elsewhere don't
produce proposals for a remedy their probes don't offer, and it is
`executor: :probe`, so only heal-k8s's signals trigger it and only heal-k8s
runs it, even if the app's own probe declares a remedy of the same name.

### 8d. Policy gate (`Healer.Healing.Policy`, pure)

Checked in order; the first that applies decides:

1. Healer kill switch on → the patient is treated as `observe`.
2. No signing key → deny `no_signing_key`.
3. Verdict not `:degraded` → deny `verdict_<verdict>`. The verdict counts
   only the readings of the runbook's senders and its executor, as
   verification does, so a sender the runbook leaves out can't make the
   patient look degraded, nor healthy.
4. A step names a remedy no connected probe offers → deny.
5. Patient frozen for this executor (`rollback_failed` or `interrupted`) →
   deny `frozen`.
6. Too many treatments of the patient by this executor in 10 min (3) →
   `budget`. The same fingerprint treated again (2) → `flapping`. The
   freeze, this budget, the flapping budget, the incident's cooldown and the
   proposal cap count one executor's treatments (`patient`, `probe`, or one
   probe's principal), so a patient's own app can't use them up for
   heal-k8s.
7. Autonomy, by the treatment's level (its highest step) and whether every
   step can be undone. Levels and reversibility come from the probe's own
   descriptors, never from the runbook.

| Mode | L0–L1 | L2 | L3 reversible | L3 irreversible | L4 |
|---|---|---|---|---|---|
| observe | auto | suggest | suggest | suggest | deny |
| assist (default) | auto | auto | approve | approve | approve |
| autopilot | auto | auto | auto | approve | approve |

Each decision is stored with the treatment in the `treatments` table, and as
`proposed` in the intent log. `auto` starts an executor at once. `approve` and
`suggest` open an approval request and wait for people (8j).

### 8e. Executor (`Healer.Healing.Executor`, one process per treatment)

```
approved ─► applying ─► verifying ─┬─► kept
               │                    └─► rolling_back ─┬─► rolled_back
               └─ step failed ───────────►            └─► rollback_failed (freeze)
crash or healer restart mid-flight ─► interrupted (freeze)
```

For each step, in order:

1. Write `apply_intent` to the intent log, with the step and whether it can
   be undone, **before** sending anything.
2. Build a `TreatmentStep`: 16-byte random nonce, expiry equal to the step
   deadline (15 s). Sign it with the healer's ML-DSA-87 key
   (`Healer.Healing.Signer`).
3. Send it as a `TreatmentRequest` on the stream of a connected probe of the
   patient that offers the remedy. With no such probe, log `not_sent` and let
   the deadline expire.
4. Wait for the `TreatmentResult`. The session hands it over only if it comes
   from that patient's probe (`Healer.TreatmentRegistry`).
   - `APPLIED`: record the `undo_ref` and go on.
   - `REJECTED`, `FAILED` or no answer: roll back.

After the last step comes a short grace (`grace_ms`, 10 s), then the settle
window (30 s). The verdict is the contract's, over signals after the grace
from the runbook's senders and executor only:
`Health.evaluate(since: applied_at + grace, senders: ...)`. For a contract
breach the breached rule must also have readings in that window
(`require:`): it has to be seen healthy, not just quiet. Every rule's
evidence goes into the intent log with `kept` or `not_healthy`. The grace is there because a
change takes a moment to take effect: a rollout replaces pods over a few
seconds, and the old crashing pod can still report one more crash, which must
not count as a relapse. `:healthy` keeps the treatment, anything else rolls it
back, except a treatment with a containment step (`containment_remedies`,
default `isolate_workload`). Containment cuts off a workload that may be
compromised; that workload, or its siblings, crashing is no reason to let it
out. Such a treatment is kept, with a `contained` entry holding the verdict,
and a person lifts it (for heal-k8s, by deleting its `heals-isolate-<id>`
NetworkPolicy).

**Rollback** undoes the applied steps newest first, sending `ACTION_ROLLBACK`
with each step's `undo_ref` (step index 1000 + i). Forward-only steps can't be
undone; they are logged as `cannot_undo` and skipped. A containment step is never
undone: it is logged as `containment_kept`, the other steps are undone, and
the treatment ends `kept` ("containment kept; only a person lifts it"). This
holds when a later step is refused or fails, when the kill switch comes on
between steps, and when the isolation is answered late. If any undo fails, the
treatment ends `rollback_failed` and the patient is **frozen**: the gate allows
nothing more until a human looks.

An executor that crashes ends its treatment `interrupted`. At startup the
healer marks any treatment a previous run left mid-flight (`approved`,
`applying`, `verifying`, `rolling_back`) as `interrupted` too. Both freeze the
patient, because nobody knows what state the probe is in.

### 8f. Probe executor (`HealProbe.Executor`)

Every `TreatmentRequest` runs `HealProtocol.Admission` in its fixed order. The
first failure answers `REJECTED` with that reason, and nothing runs:

1. bad signature (against the pinned keys, algorithm must match);
2. another patient;
3. expired (30 s skew);
4. replayed nonce;
5. remedy not registered here;
6. local kill switch on (`HealProbe.kill_switch/1`);
7. over the local rate limit (`:max_treatments_per_minute`, default 6);
8. the remedy's own validation. For a rollback, the `undo_ref` must name a step
   this probe applied with the same remedy.

A step refused before its signature was checked (more steps in flight than
the link allows, or the bad-signature cutoff) can't spend its nonce, so the
probe remembers its payload for the session and refuses it as `replay` if it
comes again (at most 1000 a session; past that the session ends).

Then the step runs, in its own process with a deadline (`:run_timeout_ms`,
default 10 s). The remedy validates its params once more there, and right
after that last validation, before `apply`, the probe reads its kill switch
and whether the step's session is still live again: either one stops the
step (`kill_switch`, `replay`) with nothing applied. A remedy that raises,
exits or dies before that point is a `FAILED` result; once it is being
applied (a call of its own timing out included), its step gets no answer,
since it may have changed something. Only an `{:error, reason}` the remedy
returns itself is `FAILED` there. One still running
at the deadline is stopped and its step gets no answer, since what it changed
is unknown: the healer times the step out and ends the treatment
`interrupted`. A remedy that returns `{:error, {:partial, reason}}` (it
changed something and couldn't finish) is left unanswered the same way. The probe carries on either way.

`HealProbe.Remedy.RestartChild` touches only a supervisor of the patient's
own OTP application, never one of OTP's or a library's, never the probe's
own tree or a child whose subtree holds it, and never a `:temporary` child.
It refuses a supervisor whose children have no ids (DynamicSupervisor,
Task.Supervisor, `:simple_one_for_one`) and the child `:undefined` before it
asks the supervisor anything (`{:dynamic_children, sup}`): such a
supervisor would crash on the question, taking its children with it.
With `config :heal_probe, HealProbe.Remedy.RestartChild, supervisors: [...]`
only those. Its stop and start run in a process the deadline doesn't kill,
so a child whose shutdown outlasts it is still started again. A start that
fails is tried once more; a child still down after that is a partial
change, so the treatment ends `interrupted` and the patient is frozen. The executor
and the link restart together: an executor restarted with an empty nonce
store makes the link open a new session, and a step issued for the old one
is refused.

An applied step's undo data stays in the probe, behind a random 32-hex-character
`undo_ref`. The healer only ever sees the ref. Each `undo_ref` can be used once.

Nonces are remembered until the step's expiry plus the skew. Steps run one at
a time. The link forwards each request to the executor in a separate process,
so reading from the healer never blocks. If the link is down when a step
finishes, the result is logged, not sent.

**Pinned keys:** `healer_keys: [paths]` are public key files
(`HealProtocol.Keys`). Without them, every treatment is refused as
`bad_signature`. A key file that can't be read stops the probe from starting.

### 8g. Intent log (`Healer.Healing.IntentLog`)

The `intent_log` table is append-only, with one writer process. Each entry is
`seq, treatment_id, event, data, at, prev_hash, hash`, where
`hash = SHA-384(prev_hash ‖ canonical JSON of [seq, treatment, event, data with sorted keys, at])`
and the first `prev_hash` is 48 zero bytes. `verify/0` re-walks the chain and
names the first entry that doesn't hold, so an edit, removal or reordering
shows. At start the kill switch is restored from the newest `kill_switch`
entry only if the chain from it to the head holds (every HMAC, link and
sequence number), and the whole chain when there is no such entry or an
anchor is set (`HEALS_INTENT_LOG_ANCHOR=<seq>:<hash>`, which the chain must
reach). Otherwise the switch stays on. Entries cut off the end are found
only with the anchor.

The events are:

- planning: `proposed`, `approved`;
- approvals (8j): `approval_requested`, `approval`, `approval_denied`,
  `approval_expired`, `approval_void`; and, with no treatment,
  `approver_saved`, `approver_token_issued`, `approver_tokens_revoked`,
  `approver_disabled`, `kill_switch`;
- each step: `apply_intent`, `applied`, `step_failed`, `not_sent`;
- verifying: `verifying`, `kept`, `not_healthy`;
- rolling back: `rollback_intent`, `undone`, `undo_failed`, `cannot_undo`,
  `containment_kept`, `rolled_back`, `rollback_failed`, `interrupted`.

### 8h. Keys (`HealProtocol.Keys`)

Small JSON files:

- **Private** (mode 0600, healer only): `key_id`, `algorithm`, `public`,
  `private`.
- **Public** (what probes pin): `key_id`, `algorithm`, `public`.

ML-DSA-87 by default. In dev the healer creates
`tools/dev/keys/healer.key.json` and `healer.pub.json` on first start (the
folder is git-ignored); patient zero pins the public file when it exists.

Try it: `tools/dev/healer.sh`, then `tools/dev/heal-demo.sh`.

### 8i. Kubernetes: heal-k8s acts

The operator announces its remedies in each patient's `Hello`, and the healer
treats them like any other probe's: same runbooks, same gate, same signed
steps.

| Remedy | Level | Reversibility | What it does |
|---|---|---|---|
| `rollback_rollout` | 2 | reversible | Returns a deployment to its last revision known to work: the newest earlier ReplicaSet heal-k8s marked `heals.dev/known-good` (its pods all ran Ready for 5 minutes). It skips revisions that never ran stable, refuses when there is none, and refuses when the revision running now is itself marked: a revision that ran stable and fails now fails for another reason than the deploy (a dependency, load, data). The undo puts back the template it replaced. Needs a previous revision, rolled out within `rollout_within_minutes` (default 60): a revision run longer is not the deploy's fault. A rollout counts from when its ReplicaSet was made; a template deployed again takes up its old ReplicaSet, so that rollout counts from when it completed (the Progressing condition names it) or, while it hasn't, from its oldest pod. Refused on a paused deployment, one its controller hasn't synced, or one whose template isn't its current ReplicaSet's, so a change not rolled out yet is never overwritten. Refused on a deployment, or a pod template, labelled `heals.dev/no-rollback: "true"`: mark a security fix this way, so a crash a client can provoke never brings back the vulnerable revision without a person. The rollback and its undo refuse a template without the `heals.dev/patient` label the current pods carry, or newly on the host network, so they can't take an isolated deployment's pods out of its isolation policy. |
| `scale` | 2 | reversible | Sets `replicas` (a whole number, 0 to 50). The undo restores the previous count. |
| `restart_rollout` | 1 | forward-only | Restarts every pod, like `kubectl rollout restart` (annotation `heals.dev/restartedAt`). |
| `isolate_workload` | 3 | reversible | Cuts a deployment's or a pod's traffic with a NetworkPolicy, keeping DNS and allowed peers. The undo deletes exactly that policy. Waits for approval in `assist`. |

All are domain `infra`, blast radius `application`
(`probes/heal_k8s/internal/remedy`).

**Isolation.** `isolate_workload` takes `workload` (`deployment/<name>` or
`pod/<name>`), optional `namespace`, `dns` (default true) and `allow_ingress`
/ `allow_egress` rules.

- It makes one NetworkPolicy, `heals-isolate-<id>`, in the patient's
  namespace, governing ingress and egress. It selects a deployment's pods by
  its selector plus `heals.dev/patient=<patient>` (the pod template must
  carry it), or one pod by the label `heals.dev/isolation=<id>`, which it adds.
  Host-network pods are refused: a policy doesn't apply to them. For a
  deployment it also lists every pod the deployment's own selector matches
  (older revisions of an unfinished rollout too) and refuses while one that
  hasn't finished uses the host network or lacks the patient label: the
  policy couldn't reach it, and the workload would be reported isolated
  while it isn't.
- Before it acts it lists the namespace's NetworkPolicies (at most 500) and
  refuses the isolation, naming them, if one selects the target's pods (for
  a deployment, its pod template's labels and those of every pod its
  selector matches, at most 500) and has an allow rule. A policy that only denies stays in force:
  in a direction it closes, the isolation adds no allow rule (no DNS, kept
  egress or params rule), since rules add up and would open it again.
- Everything is denied except DNS to kube-dns, each `--isolation-keep-egress`
  entry (`cidr:port[/protocol]`, such as the healer for the patient's own
  probe) and the params' rules. A rule is one peer (`cidr`, or `namespace`
  and/or `pods`) with up to 8 ports; up to 8 rules a direction. A rule
  without a peer, an empty pod selector, a CIDR wider than /8 (IPv4) or /16
  (IPv6), a non-canonical CIDR and unknown fields are refused.
- The policy is labelled `app.kubernetes.io/managed-by=heal-k8s` and the
  patient, annotated with the workload and id, and owned by the workload. A
  workload already isolated is refused (at most 100 of heal-k8s's policies
  are listed per namespace and patient; more is refused). Apply reads the
  target again and checks its UID; a pod is labelled with a JSON Patch that
  tests its UID and patient label, and if that fails the policy is deleted.
- A new NetworkPolicy may leave connections established before it open,
  depending on the network plugin; heal-k8s neither ends nor checks them.
  The applied result's detail says so, unless the operator runs with
  `--networkpolicy-ends-established` (its plugin ends them, checked on the
  cluster): then the detail says new and established connections are cut.
  The healer keeps an applied
  step's detail (at most 1 KiB) in the treatment, the intent log and the
  incident report. Restart or delete the pods to end such connections.
- The undo deletes the policy only if its UID and id match, with UID and
  resourceVersion preconditions, then removes the pod's label if it still
  holds the id. It never changes or deletes another policy. Undo data is a
  few names and ids.
- A NetworkPolicy does nothing without a network plugin that enforces it, and
  the API accepts one either way. heal-k8s can't tell, so it refuses every
  isolation unless started with `--networkpolicy-enforced`.
- The plugin enforces a policy after the API stores it, and on a pod
  labelled for it only once it has taken the label in. Cilium gives the pod
  a new identity first: 19 s on an idle k3s, over 30 s on a busy one, while
  the pod kept calling out. With `--networkpolicy-check=cilium` an isolation
  waits until each pod it selects has a ready CiliumEndpoint whose identity
  carries the policy's labels, and only then reports applied. One not
  enforced within `--networkpolicy-check-timeout` (90 s) is undone and the
  step fails. The step's deadline grows with the wait (`remedy.Timed`), and
  the healer waits `containment_step_timeout_ms` (180 s) for containment
  steps. Without the flag, applied means the policy and label exist.
- RBAC (`probes/heal_k8s/deploy/rbac.yaml`): `list`, `get`, `create`,
  `delete` on networkpolicies and `get`, `list`, `patch` on pods, bound with a
  RoleBinding in each patient namespace only; with `--networkpolicy-check=cilium`,
  `get` on ciliumendpoints (cilium.io) too. RBAC can't limit delete to
  heal-k8s's own policies; the UID and id checks do.

**Patient scoping.** Params name the target as `workload: "deployment/<name>"`
(the signal's source) and optionally `namespace`. A remedy only acts on a
deployment labelled `heals.dev/patient=<the step's patient>`; without
`namespace` the name must be unique among that patient's deployments. A
treatment for `checkout` can never reach `payments`.

**Executor** (`internal/treat`). One executor serves every patient's link:

1. Admission with `protocol/admission`: the Go mirror of
   `HealProtocol.Admission`, same order, same conformance vectors (bad
   signature, patient, expiry with 30 s skew, replay, registered remedy, kill
   switch, rate limit, validation). For a rollback, the `undo_ref` must name a
   step this executor applied, for the same patient and remedy.
2. The remedy runs with a deadline (30 s by default; Kubernetes calls can be
   slow). A failure is a `FAILED` result. A step that overruns the deadline,
   or whose Kubernetes call times out or loses its connection, gets no
   answer: its outcome is unknown, and the healer ends the treatment
   `interrupted`.
3. Undo data stays in the operator behind a random `undo_ref`, usable once.
   Nonces are kept a minute past expiry plus skew, so a prune by another
   patient's step can't drop one a step still being admitted needs. The rate limit is per patient
   (6 a minute).

**On the link.** A `TreatmentRequest` is handed to the executor in its own
goroutine; the result goes back through the link's main loop, because a gRPC
stream must not be written from two goroutines.

Seen on a kind cluster: `checkout` deployed a crashing revision; 33 ms after
the healer proposed it, `rollback_rollout` was applied (the Kubernetes update
itself took 6 ms); the healthy pod was back within 8 s, and the treatment was
kept after the 10 s grace and 30 s settle window.

### 8j. Approvals (`Healer.Approvals`)

Built on branch `approvals` ([18](18-approvals-and-heal-modes.md), ADR
[0013](adr/0013-approvals.md)).

```
gate: approve | suggest ──► treatment awaiting_approval | suggested
                                 │
                     Approvals.open: request (steps hash, required, expiry) ── approval_requested
                                 │                                  │
                                 │                 Channel.notify ──┴──► webhook: signed POST (queue, retries)
                                 ▼
  answers: API + heals CLI (token/OIDC) │ webhook callback (signed, relayed) │ IEx (approve/2, deny/2)
                                 │  Channel.verify: who, how proven
                                 ▼
             Healing.decide (one process) ── Approvals.check:
               pending? in time? same plan? role? exact hash? not the proposer?
               not twice? deny has a reason? enough direct approvers?
                                 │
        deny ── approval_denied ─┤── approve, more needed ── approval
                                 │── approve, last one ── rebind + Policy.recheck
                                 │                         ── approval, approved ── executor
        sweep (5 s): expired ── approval_expired │ plan changed ── approval_void
```

- **Request.** One per waiting treatment, in `approval_requests`, with a
  frozen view (incident, verdict, steps with level and blast radius, gate
  decision, proposer, advice), `steps_hash`, `required`, `expires_at`.
  Bounded: 20 pending per patient and executor, 1000 in all (past that:
  `denied approval_queue_full`), so a patient's own app can't fill the room
  that the operator probe's treatments of it need. A waiting treatment without one (older rows) gets
  one from the sweep.
- **Steps hash.** SHA-384 of the canonical JSON of `["heals-approval-v1",
  treatment id, patient, executor, level, [[remedy, params, reversibility],
  ...]]`, map keys sorted.
- **Required and expiry.** By reversibility and level (default 1 reversible,
  2 forward-only, 2 level 4; 30 min), per patient glob.
- **Approvers.** `approvers` (id, name, roles `glob=role`, relays) and
  `approver_credentials` (personal tokens as PBKDF2-HMAC-SHA-384 hashes;
  OIDC links as `<issuer>|<sub>`). `mix healer.approvers`.
- **Sign-in.** The API's bearer is a personal token or an OIDC ID token
  (`Healer.Approvals.OIDC`): signature by the issuer's JWKS key
  (`OIDC.Keys`: discovery, TLS 1.3, cached, refetched on a new `kid` at most
  once a minute), `iss`, `aud`/`azp`, `exp`/`nbf`/`iat` within 60 s, at most
  1 hour old, then the linked approver (or a verified email, if configured);
  roles from groups only if configured. The sign-in ends when the token
  does (the earlier of `exp` and `iat` + 1 hour, plus the skew), and the
  healer checks that again after the body is read. `heals login` gets the token with
  the device flow and keeps it in a 0600 file. The intent log's `approval`
  entries record `auth` (token credential, or OIDC issuer and subject).
- **Decisions.** `approval_decisions`: approver, approve or deny, reason,
  channel (`api`, `iex`, `webhook:<id>`), relayed, time; one per approver and
  request. A final approval that the gate's recheck refuses leaves the
  request pending; its `approval_refused` entry is written once per request,
  approver and reason, however often the approver sends it.
- **End states.** The treatment becomes `approved` and runs, or `denied`,
  `expired`, `void` and never runs. Its incident gets no new proposal while
  the request is pending, nor within the cooldown after it ended.
- **Sweep.** Every `sweep_ms` (5 s) the healer process expires due requests,
  voids those whose runbook now gives another plan, opens missing requests
  and prunes old callback nonces.
- **Kill switch.** `Healing.kill_switch/2` (IEx, or `POST /v1/kill-switch`
  for the `kill_switch` role): logged first, until the next restart.

## 9. Learning down the ladder

Built on branch `phase-4` (Phase 4). Deterministic: no model. Details,
commands and the security rules: [19-learning.md](19-learning.md).

```
incident, no runbook ──► Healing.propose(incident, steps, by:) ──► gate ──► approve ──► kept
                                                                                        │
            treatment finished ──telemetry──► Learning.Server ──► Candidates.record ◄───┘
                                                    │                  │ kept, approved by a human,
                                                    │                  │ not a runbook's own run,
                                                    │                  │ every sender trusted
                                                    │                  ▼
                                                    │          candidate ── promote(by:) ──► learned runbook (assist)
                                                    │                                        │
            incident closed ──telemetry─────────────┤                Runbooks.all/0: config first, then database
                                                    ▼                                        │
                                             Scribe.write ──► incident_reports   next identical incident ──► proposed,
                                                                (immutable)      gate, then approve (learned_assist)
```

- **Operator proposals.** `Healer.Healing.propose/3` lets a human propose a
  treatment for an open incident no runbook treats. It goes through the gate
  like a runbook's and never runs on its own (`operator_proposed`).
  Someone other than the proposer approves it (8j). Treatments now carry `origin`
  (`runbook` | `operator`), `proposed_by` and `advice`.
- **Scribe.** When an incident closes (and nothing of it is in flight) a
  report is written once: incident, signal counts by kind and sender, each
  treatment's decision, steps, approvals, verdict, outcome and intent log
  entries (seq and hash), and similar incidents. The database refuses
  changes except setting `summary` once (for an agent later).
  `Healer.Learning.report/1` renders it as Markdown.
- **Candidates.** Only from a kept treatment a human approved, that no
  runbook proposed, whose incident's every sender is one of its senders.
  One per exact trigger, steps and scope; evidence capped.
- **Learned runbooks.** Only a human promotes (`Healer.Learning.promote/2`,
  `by:` required, written to the intent log). Stored in `runbooks`, matched
  after the config runbooks, exactly (patient, kind, source, subject), with
  the treatment's executor and senders. They start in `assist`:
  `Policy.tighten/2` turns the gate's `auto` into `approve`
  (`learned_assist`). Graduation to `auto` is opt-in (`auto_after`), never
  for level 3+ or forward-only; two non-kept runs of the last five demote.
- **Similar incidents.** `Healer.Learning.similar/2`: same fingerprint, then
  same kind and source, then token similarity, bounded. Each proposal records
  advice from it ("a similar incident ... was rolled back last time"); the
  gate never reads it.
- **Operator surface.** `mix healer.learning candidates | promote | reject |
  retire | runbooks | report | similar`. The intent log takes a Postgres
  advisory lock per append, so the Mix task can write next to a running
  healer.

## 10. Configuration

Healer environment (`apps/healer/config/runtime.exs`):

| Variable | Effect |
|---|---|
| `DATABASE_URL` | Production database |
| `HEALS_DB_CA` | CA for the database; required for any non-loopback host. The check reads `DATABASE_URL` as Ecto does, query included (`?ssl=`, `?hostname=`), and covers every host Postgrex may connect to. With no host configured it checks `PGHOST` (else `localhost`) and pins it; a Unix socket counts as local |
| `HEALS_INTENT_LOG_KEY` | Key of the intent log's HMAC chain, at least 32 bytes; required in production and dev (the dev scripts make `tools/dev/keys/intent_log.key`); the tests' published key stops the healer outside the tests. A dev database written with the old fixed dev key no longer verifies: its kill switch stays on until it is dropped |
| `HEALS_DENY_IDS`, `HEALS_DENY_SERIALS` | Revoked probe certificates; a `spiffe://` entry that names no identity this healer accepts (another trust domain, or a path other than `/patient/<name>` or `/probe/<id>`) stops the healer |
| `HEALS_INTENT_LOG_ANCHOR` | `<seq>:<hash>` of a head kept outside Postgres; checked at every start, and the kill switch stays on when the chain doesn't reach it |
| `HEALS_TLS_CERT`, `HEALS_TLS_KEY`, `HEALS_TLS_CA` | Mutual TLS on the probe link |
| `HEALS_PROBE_LINK_IP`, `HEALS_PROBE_LINK_PORT` | Probe link address (default 127.0.0.1:7443) |
| `HEALS_MULTI_PATIENT_PROBES` | `k8s:*` or `k8s:a,b;other:*` |
| `HEALS_INGEST_TLS_CERT`, `HEALS_INGEST_TLS_KEY` | HTTPS for ingest |
| `HEALS_INGEST_IP`, `HEALS_INGEST_PORT` | Ingest address (default 127.0.0.1:7480) |
| `HEALS_INGEST_TOKEN` | Bearer token for ingest |
| `HEALS_DB_PASSWORD` | Dev/test database password (default: `tools/dev/keys/postgres.password`, made by the dev scripts) |
| `HEALS_CONTRACTS_FILE` | Health contracts as JSON, after the config ones ([21](21-health-contracts.md)) |
| `HEALS_ALLOW_VULNERABLE_OTP=1` | Run on an OTP below the floor (logged) |
| `HEALS_DB_PORT` | Dev/test database port (default 5433) |
| `HEALS_SIGNING_KEY` | Private treatment signing key file; without it the healer sees but can't act |
| `HEALS_AUTONOMY` | `observe`, `assist` (default) or `autopilot` |
| `HEALS_KILL_SWITCH=1` | Every patient drops to `observe` |
| `HEALS_APPROVALS_TLS_CERT`, `HEALS_APPROVALS_TLS_KEY` | HTTPS for the approvals API (default: the ingest certificate) |
| `HEALS_APPROVALS_IP`, `HEALS_APPROVALS_PORT` | Approvals API address (default 127.0.0.1:7490) |
| `HEALS_APPROVAL_WEBHOOKS_FILE` | Approval webhooks, a JSON list (mode 0600) |
| `HEALS_APPROVAL_EXPIRY_MS` | How long a request stays open (default 30 min) |
| `HEALS_GRANT_MAX_DAYS`, `HEALS_GRANT_MAX_HEALS` | The furthest end and the largest budget a grant may have (default 30 days and 100 heals; at most 365 and 10000) |
| `HEALS_OIDC_ISSUER`, `HEALS_OIDC_CLIENT_ID` | One OIDC provider for approvers; setting the issuer turns OIDC sign-in on next to personal tokens |
| `HEALS_OIDC_CA` | Pin the provider's CA (default: the system's CAs) |
| `HEALS_OIDC_MAP_BY`, `HEALS_OIDC_EMAIL_DOMAINS` | `subject` (default) or `subject,email`; email mapping needs the domains |
| `HEALS_OIDC_TOKEN_TYPES`, `HEALS_OIDC_AUDIENCE` | `id_token` (default) or `access_token` (RFC 9068), and the access tokens' audience |
| `HEALS_OIDC_GROUP_ROLES`, `HEALS_OIDC_GROUPS_CLAIM` | Roles from groups (`group:glob=role,...;...`, off unless set) and the claim that lists them (default `groups`) |

Fixed in `config/config.exs`: quiet period 5 min, max batch 500 (announced
at most the sender's burst), record
timeout 5 s, heartbeat 15 s, trust domain `heals.dev`.

Healing (`config :healer, :healing`): verdict window 60 s, grace 10 s
(`grace_ms`), settle window 30 s,
step deadline 15 s, cooldown 60 s per incident and executor, budgets 3 per
patient and 2 per fingerprint in 10 min (both per executor), a proposal cap
of 20 per patient and executor in 10 min shared fairly between the senders
whose signals proposed them (`treatments.principal`), and of
`proposals_per_principal` 100 per sender across its patients in the same
window, shared fairly between those patients (the healer's contract sender
exempt),
`containment_remedies` (`isolate_workload`), per-patient `modes`, and
`enabled` (off in tests unless a test turns it on). Runbooks: `config :healer, :runbooks`.

Health contracts (`config :healer, :contracts`, and `:contracts_file`);
evaluation (`:contract_eval`): `max_samples` 1 000, `timeout_ms` 5 s; the
watch (`:contract_watch`): `interval_ms` 5 s (off in tests), `repeat_ms`
30 s, `max_patients` 1 000.

Learning (`config :healer, :learning`): `enabled`, `auto_after` (`nil`:
learned runbooks never graduate), `demote_window` 5 and `demote_after` 2,
`cache_ms` 5 s for database runbooks, `max_pending_per_patient` 20, and
`similar` bounds (30 days, scan 500, minimum similarity 0.3, 2 s timeout),
`untreated_reports_per_hour` 100 for each patient and
`untreated_reports_per_hour_total` 1000 for all together, and
`untreated_reports_per_hour_per_sender` 50 for one of the incident's
senders, taken first: an incident that had no treatment gets a report only
within all three. A report an operator asks
for is outside them, and on start every treated incident's missing report is
written before any untreated one's.

Retention (`config :healer, :retention`): signals at most `max_age_days` 30;
at most `max_rows_per_patient` 100,000 a patient, and past that the senders
with the most rows give theirs up first, oldest first; at most
`max_rows_per_sender` 1,000,000 a sender for all its patients. A closed
incident no treatment refers to is deleted `max_age_days` after it closed,
and past `max_closed_incidents_per_patient` 10,000 for its patient or
`max_closed_incidents` 1,000,000 in all: the senders that opened the most
(`incidents.opener`; older incidents count as one sender) give theirs up
first, oldest first, and an incident that also holds another sender's
signals isn't deleted on its opener's account (indexes on `incidents
(opener, first_seen_at)` and `(patient, opener, first_seen_at)` serve it).
Each bound is pruned in its own step, so one that fails is logged with its
name and the others still run; pruning queries may take `query_timeout_ms`
5 min, and an index on `(sender, received_at, id)` serves the per-sender
bound.

Probe link (`config :healer, :probe_link`): `max_connections` 16,384 in all
(divided among Ranch's 20 connection supervisors), `max_connections_per_peer`
1,100, counted for a connection as soon as its TLS handshake completes
(it proved its key then), and one past the share is closed then;
`handshake_timeout_ms` 3 s for a TLS handshake, and at most
`max_handshakes_per_address` 128 unfinished at once from one address (an
IPv6 prefix of `handshake_ipv6_prefix` 64 bits), `max_handshakes_per_ipv6_prefix`
`[{56, 256}, {48, 512}]` for wider IPv6 prefixes, and `max_handshakes` in
all (default an eighth of `max_connections`, 2,048): one more ends the
oldest unfinished handshake under the bound it passed; a denied certificate fails the handshake, and the connections it
has close once a stream on them finds it denied or expired; only HTTP/2
POST with content-type `application/grpc` or `application/grpc+proto` and
no `grpc-encoding`, and a `grpc-timeout`, if any, of 1 to 8 digits and a
unit that fits a timer, is served (`ProbeLink.Gate`), anything else is
refused without a log line; every stream takes a token of the sender's
stream-open rate at the gate, and one past the rate is answered
`RESOURCE_EXHAUSTED` (`too_many_streams`) and its connection closed;
`max_streams_per_connection` 16 streams at once on a connection; a probe's
treatment result is handed to the executor rebuilt from its known fields
(detail at most 1 KiB, undo ref 256 bytes) once per step, and a query's
caller gets its first answer only;
`max_sessions_per_sender` 1000 for a multi-patient probe and
`max_sessions_per_patient` 128 for any other certificate; a message at most
1.25 MiB (`:grpc` `max_message_length`), and one that stops arriving
halfway is closed after `message_timeout_ms` 5 s (`deadline_exceeded`);
of one certificate's streams at most `max_incomplete_per_peer` 16 may be
inside a message at once, counted from a message's length prefix, and a
stream past it is refused (`too_many_incomplete`); new TLS handshakes take a
token per address and per listener before they start; the TLS
listeners (probe link and ingest) set OTP's `log_level` to `:error`, so a
failed handshake writes no line;
replies queued
for a probe that doesn't read at most `max_stream_buffer_bytes` 256 KiB and
`max_connection_buffer_bytes` 1 MiB, and a send waits at most
`send_timeout_ms` 10 s before its stream ends; `signals_per_second` 200
(burst 1000) per sender and, for a multi-patient probe,
`patient_signals_per_second` 50 (burst 250) per patient. A batch with
signals over a rate is acknowledged with `retry`. The `Welcome`'s
`max_batch_size` is at most the sender's burst (for a multi-patient probe,
the patient burst), so a batch sent again whole always fits.

Ingest and approvals API listeners: `max_connections` 4,096 and 1,024,
`max_connections_per_ipv6_prefix` `[{56, 256}, {48, 512}]` and
`[{56, 64}, {48, 128}]`,
`read_timeout_ms` 15 s, `max_connections_per_address` 128 and 32,
`request_timeout_ms` 60 s and 30 s, `max_requests_per_connection` 100,
`trusted_proxies` `[]`, `forwarded_header` `"x-forwarded-for"`,
`max_connections_per_proxy` unset.

Approvals (`config :healer, :approvals`): `expiry_ms` 30 min, `required`
(`reversible: 1, forward_only: 2, level_4: 2`), per-patient-glob `patients`,
`max_pending_per_patient` 20 (per patient and executor, and a person's
proposals have their own; shared fairly between the senders charged),
`max_pending_per_principal` 200 (charged to a
sender the runbook allows whose signals are in the incident and that still
has room, the opener first, as the proposal cap is; a contract breach to the probe
that will act; shared fairly between its patients) and `max_pending_total` 1000, `sweep_ms` 5 s,
`token_iterations` 210,000, `channels`, `identities`, `webhooks`,
`webhooks_file`, `webhook_delivery` (queue 1000, 250 a webhook, 25 a
patient within a webhook (`max_queue_per_patient`, shared fairly between
executors, a person's proposals apart), 50 a sender within a
webhook (`max_queue_per_principal`, the sender the request is charged to,
shared fairly between its patients),
4 at once, 8 attempts,
1–60 s backoff, 10 s timeout; a newer event about a request replaces one
still waiting), `callback_skew_s` 300, and `oidc`:
`providers` (each `issuer`, `client_id`, `audience`, `token_types`, `algs`,
`map_by`, `email_domains`, `ca_file`, `groups_claim`, `group_roles`),
`skew_s` 60, `max_age_s` 3600, `jwks_ttl_ms` 1 h, `jwks_min_refresh_ms`
1 min, `jwks_max_stale_ms` 24 h, `max_keys` 32, `http_timeout_ms` 5 s,
`max_body` 64 KiB. The API
(`:approvals_api`): `ip`, `port`, `tls`, `rate_limit` (per address 10/s burst
30, per token 5/s burst 20).

## 11. Built and planned

| Built (Phase 0–1, start of 2) | Planned |
|---|---|
| Signals from OTP reports, telemetry, Kubernetes, Alertmanager, OTLP logs, traces and metrics (protobuf/JSON); health contracts with native rules over signals and vitals ([21](21-health-contracts.md)) | An OPA/Rego contract adapter; contracts changed at runtime |
| Kubernetes remedies: rollback, scale, restart, NetworkPolicy isolation, OpenFeature flag (flagd, run live against flagd 0.12), ConfigMap revert to a known-good version, scoped to the patient's label | |
| Go admission library (`protocol/admission`), conformance-checked | Heal modes ([18](18-approvals-and-heal-modes.md)) |
| Probe protocol 1.4: delivery acknowledgements, steps bound to one session, treatment results sent again after a reconnect | |
| mTLS, SPIFFE identity, TLS 1.3 + hybrid PQ everywhere, ML-DSA-87 certificates | |
| Triage, one process per incident, dedupe, resume, quiet close | Approvals in a console, chat and email |
| Read-only introspection; Go, Python, Rust SDKs | Agents (Phase 3) |
| Healing: runbooks, policy gate, signed steps, settle-window verification, rollback, freeze, hash-chained intent log | Durable spooling of unacknowledged batches |
| Probe executor with the 8 admission checks, undo refs, kill switch, rate limit | |
| Learning (Phase 4): operator proposals, Scribe reports, candidates promoted by a human, learned runbooks with records, similar incidents | Agent-written summaries and proposals (Phase 3) |
| Approvals: requests bound to exact steps, expiry, named approvers with roles and personal tokens, two people for forward-only and level 4, the approvals API, the `heals` CLI, signed webhooks and callbacks; OIDC sign-in (`heals login`, device flow) | FIDO/biometric approval (exploration) |

Known limits: unacknowledged batches and probe-side undo data are in memory
only (a probe restart loses them), and so are kept treatment results; OTLP/gRPC
isn't served. A generic exception type (Go's `*errors.errorString`) is told
apart by its message's shape, so two messages that differ only in wording
that isn't a number, id or quoted string still make two incidents. See [06-roadmap.md](06-roadmap.md).
