# 14 — The probe protocol (v1 draft)

One protocol between the healer and every probe or SDK, whatever its
language. Defined in protobuf under `protocol/heals/v1/`, carried over gRPC with
mTLS. Decision: [ADR-0008](adr/0008-any-stack-kubernetes-first.md).

## Shape

The probe **dials out** and opens one bidirectional stream. Apps never open an
inbound port.

```
service ProbeLink {
  rpc Connect(stream ProbeMessage) returns (stream HealerMessage);
}
```

```
probe ──Hello──────────────► healer        identity, protocol version, remedies, vitals
probe ◄─Welcome───────────── healer        session, limits (batch size, heartbeat)
probe ──SignalBatch────────► healer        symptoms, continuously
probe ◄─Query─────────────── healer        read-only question, if the probe offers it
probe ──QueryResult────────► healer
probe ◄─TreatmentRequest──── healer        signed: apply or roll back one remedy
probe ──TreatmentResult────► healer        applied, rejected, failed or rolled back
probe ◄►Heartbeat──────────► healer        every 15 s; silence makes verdicts unknown
```

## Messages

**Hello** (probe → healer, first message)
- `patient`, `probe_kind` (`beam`, `k8s`, `sdk-go`, `sdk-python`, …), `probe_version`
- `protocol_version` (`1.x`; minor versions only add fields)
- `remedies`: one `RemedyDescriptor` per registered remedy
- `vitals`: names of the health checks the probe runs
- `queries`: the read-only queries it answers (may be empty)

**RemedyDescriptor**: the `HealCore.Remedy` contract in protobuf
- `name`, `domain` (APP, INFRA, OPS), `level` (0–4), `reversibility`
  (REVERSIBLE, COMPENSATABLE, FORWARD_ONLY), `blast_radius` (PROCESS, SUBTREE,
  APPLICATION, NODE, EXTERNAL), `description`
- `params_schema`: JSON Schema for the params, so the healer can validate a
  plan before sending it

**Signal**: CloudEvents 1.0 attributes plus heals extensions
- `id`, `source`, `type` (`heals.signal.crash`, `heals.signal.supervisor_gave_up`,
  `heals.signal.telemetry`, `heals.signal.log`, `heals.signal.vital`,
  `heals.signal.drift`, `heals.signal.security`), `subject`, `time`
- extensions: `patient`, `severity`, `fingerprint`
- `data`: a JSON object (`google.protobuf.Struct`)
- The probe sends a fingerprint; the healer recomputes it and uses its own.
- **Fingerprint rule:** the first 16 hex characters of SHA-256 over
  `patient`, `kind`, `source` and `subject` as strings, joined by the unit
  separator `0x1F`; a missing subject is the empty string. Elixir atoms use
  their string form (`"Elixir.PatientZero.Worker"`).
- `patient`, `source` and `subject` may not contain the byte `0x1F`: a signal
  with one is invalid. Two different problems could otherwise join into the
  same input (source `a␟b` with subject `c`, and source `a` with subject
  `b␟c`) and share a fingerprint. The BEAM probe replaces control characters in a
  child id or supervisor name (U+FFFD) before it makes a signal, and counts
  a signal it can't make as dropped.

**TreatmentRequest**: a `SignedEnvelope` around a `TreatmentStep`
- envelope: `payload` (the serialized step), `key_id`, `signature`, `algorithm`
  (`ml-dsa-87` default, `ecdsa-p384-sha384`; `ed25519` only if a probe allows it;
  must match the pinned key's algorithm; added in 1.1)
- step: `treatment_id`, `step_index`, `patient`, `action` (APPLY or ROLLBACK),
  `remedy`, `params`, `undo_ref` (for rollback), `issued_at`, `expires_at`, `nonce`

**TreatmentResult**
- `treatment_id`, `step_index`, `outcome` (APPLIED, ROLLED_BACK, REJECTED, FAILED)
- `undo_ref`: an opaque handle; the probe keeps the real undo data locally
- `reason` when rejected or failed (below), `detail`, `duration_ms`

Both are used end to end since app commit `6f3c84e`: the healer's executor
sends one signed step at a time and waits for its result (15 s deadline);
rollbacks are steps with `ACTION_ROLLBACK`, the `undo_ref` from the applied
step, and `step_index` 1000 + the original index. The healer accepts a result
only from a session of the treatment's patient. Since 1.4 a result lost to a
dropped connection is sent again after the reconnect (below); before 1.4 it
counted as no answer.

A probe that doesn't know a step's outcome sends no result at all: the step
overran its deadline, or (heal-k8s) its Kubernetes call timed out or lost its
connection, so it may have taken effect. FAILED would make the healer roll
back and record the treatment as rolled back while the change stayed. With
no answer the healer records the step as `unknown`: a late APPLIED from the
bound session within `late_result_ms` (60 s) is undone, and otherwise the
treatment ends `interrupted` and the patient is frozen, for that executor,
until a person looks. How it fits
together: [16-how-it-works.md](16-how-it-works.md), section 8.

## What a probe checks before running anything

In this order. Any failure returns REJECTED with the reason and runs nothing.

| Check | Reason on failure |
|---|---|
| Signature valid, from a pinned healer key, with that key's algorithm | `BAD_SIGNATURE` |
| `patient` is this probe's patient | `PATIENT_MISMATCH` |
| Not past `expires_at` (clock skew allowed: 30 s) | `EXPIRED` |
| `nonce` not seen before its expiry | `REPLAY` |
| Remedy registered locally | `UNKNOWN_REMEDY` |
| Local kill switch off | `KILL_SWITCH` |
| Local rate and blast-radius limits | `RATE_LIMITED` |
| Remedy's own `validate` | `INVALID_PARAMS` |

The probe trusts its own registry and limits, never the healer's claims:
a compromised healer can only ask for remedies the app registered, at the rate
the app allows.

## Identity and transport

- mTLS both ways. The probe's client certificate names its patient
  (`spiffe://heals.dev/patient/checkout`) or, for multi-patient probes,
  itself (`spiffe://heals.dev/probe/k8s`; allowed patients are healer config).
- TLS profile (`15-cryptography.md`): TLS 1.3 only, AES-256-GCM/SHA-384,
  key exchange ML-KEM-1024 (the P-384 hybrid, or alone), ML-DSA-87 or P-384
  certificates. Under TLS a stream without a readable certificate reports for
  no one.
- Treatment signing keys are separate from TLS keys, so an in-cluster
  **relay** can forward streams without being able to forge treatments.
- Local BEAM development may use distributed Erlang, carrying the same message structs.

## Flow control and failure

- Signals are batched (the healer sets the maximum in Welcome).
- If the healer is unreachable, the probe keeps a bounded buffer, drops the
  oldest signals, and reports how many it dropped once reconnected.
- No heartbeat for 3 intervals: the healer marks the patient's data stale, so
  its verdict becomes `unknown` and nothing is applied.
- Reconnects use exponential backoff with jitter.

## Delivery acknowledgements (1.2)

A healer that speaks 1.2 says so in `Welcome.protocol_version`. Then:

1. Every `SignalBatch` carries a `batch_id`, a per-probe sequence number.
2. The probe keeps each batch until the healer answers with a `BatchAck`.
   The healer stores signals before it acknowledges, so an ack means they are
   in its database.
3. After a reconnect the probe sends every unacknowledged batch again, oldest
   first, with the same id and signals. The healer ignores signals it already
   has (by signal id), so a resend never counts twice.
4. `BatchAck.retry` means a signal failed for a reason that may pass (its
   incident was briefly unavailable, or the sender was over its signal
   rate); the probe sends the batch again at its next heartbeat. Signals rejected for good (invalid, another patient's) are
   acknowledged without retry: sending them again can't help.
5. Unacknowledged batches are bounded (64 by default). Past that the oldest
   is given up and its signals are reported in the next batch's `dropped`.

A 1.1 healer leaves `protocol_version` empty: the probe then sends
`batch_id` 0 and keeps nothing, as before. A 1.1 probe never sets
`batch_id`, and the healer doesn't acknowledge it.

## Treatment results after a reconnect (1.4)

A healer that speaks 1.4 says so in `Welcome.protocol_version`, and a probe
in `Hello.protocol_version`. Between the two:

1. Every `TreatmentResult` carries `session_id`: the session the step arrived
   on (its `TreatmentStep.session_id`).
2. The probe keeps each result it sent, or could not send because the stream
   was down, until the healer answers with a `ResultAck` for its
   `treatment_id` and `step_index`. The healer acknowledges every result it
   handled: it reached the treatment, or no running treatment wants it.
3. After a reconnect, right after the new `Welcome` and before any batch, the
   probe sends every unacknowledged result again, oldest first, unchanged:
   `session_id` still names the old session.
4. Kept results are bounded: at most 16, and none older than 10 minutes. Past
   either bound the oldest is given up (the Go probes give up a refusal
   before a result, since a healer can make refusals without signing
   anything). They live in memory, like batches. A Go or Python SDK that
   gives up a result it never sent rolls the step back locally, as for an
   undelivered result before 1.4; the Rust SDK only logs it.
5. The healer takes a result sent again on a new session only when it names
   the session the treatment is bound to, comes from the same sender (the
   same certificate identity) as that session, and is for this patient. The
   treatment is then bound to the new session (`rebound` in the intent log,
   reason `result_redelivered`), so its next steps, and any rollback, go to
   the probe that ran the earlier ones. Anything else is acknowledged and
   dropped, with one exception (6).
6. When the healer itself restarted mid-treatment, the treatment was marked
   `interrupted` at boot (`interrupted` in its intent log, with the state it
   was in) and has no executor left. A result sent again for it, naming the
   session it was bound to, for this patient, is recorded and never acted
   on: `result_after_restart` (step, outcome, undo ref, who reported it),
   once per step, and the treatment's reason says the step was applied
   unverified, so a person can check it and roll it back.

The session id is 128 random bits only the healer and that connection's
probe saw, so another probe of the same patient can't claim its results.
Before 1.4 a healer sends no `ResultAck` and the probe keeps nothing; a lost
result is no answer, as above.

## Queries a BEAM probe answers

| Query | Args | Answers |
|---|---|---|
| `vm` | none | OTP release, uptime, process/port/atom counts and limits, memory |
| `top_processes` | `by`: `memory`, `message_queue_len` or `reductions`; `limit` 1-50 | the top processes |
| `process_info` | `name`: a registered name | counters for that process |
| `supervision_tree` | `supervisor`: a registered name; `depth` 1-4 | its children, nested: at most 100 a supervisor and 1000 in all, ids cut to 200 bytes, about 128 KiB in all, `"truncated": true` when some were left out; for a supervisor of more than 1000 children only its counts (`specs`, `active`, `supervisors`, `workers`) |

Never returned: process state, messages or the process dictionary. Names are
matched against existing atoms only. At most 4 queries run at once, each with
a 2 s limit. The healer only accepts an answer on a session of the patient it
asked.

## Known limits (v1 draft)

- **Unacknowledged batches and results live in memory.** A restart of the probe's host
  (the patient, or heal-k8s) loses them; delivery is at least once across
  connection drops and healer restarts, not across probe restarts.
- **Plaintext only on loopback.** Without TLS the patient comes from `Hello`,
  and the healer refuses to bind anywhere but loopback.

## Versioning

- Package `heals.v1`, protocol version **1.4** (1.1 added `SignedEnvelope.algorithm`;
  1.2 added `SignalBatch.batch_id`, `BatchAck` and `Welcome.protocol_version`;
  1.3 bound every step to its session, `TreatmentStep.session_id`; 1.4 added
  `TreatmentResult.session_id` and `ResultAck`). The healer serves 1.3 and later.
  Within v1, changes only add fields; receivers ignore unknown fields.
- `Hello` carries the version; the healer refuses a major version it doesn't
  speak, with a clear error.
- One conformance suite in `protocol/` checks every probe and SDK.

How each message is handled in the healer, the BEAM probe and the Go
operator: [16-how-it-works.md](16-how-it-works.md). How it's tested:
[17-testing.md](17-testing.md).

## In the repository

| Path | What |
|---|---|
| `protocol/heals/v1/probe.proto` | The schema |
| `protocol/gen.sh` | Regenerates Go (`protocol/gen/go`) and Elixir (`libs/heal_protocol/lib/heals`) code, and the healer's OTLP messages from `protocol/third_party/opentelemetry-proto` |
| `libs/heal_protocol` | Elixir: conversions, ML-DSA-87 / ECDSA P-384 / Ed25519 signing, admission checks, the TLS profile, the OTP floor |
| `protocol/conformance/vectors.json` | Shared vectors: fingerprints and 17 admission cases with ML-DSA-87, ECDSA P-384 and Ed25519 keys |
| `protocol/admission` | Go: the admission checks in the same order, and `ReadPinned` for the healer's key files (used by heal-k8s; ready for the Go SDK) |
| `protocol/conformance/*_test.go` | Go reads the same vectors, and runs every admission case, with its context, through `protocol/admission` |
