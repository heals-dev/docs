# Security audits

heals is audited with a source-first unit review: the code of each repository
is split into units of about 12 files, one reviewer reads each unit in full,
and a second agent checks every finding against the code before it counts.
A cross-unit pass then follows questions across units, and a chain step looks
for weaknesses that only matter together. Nothing is run against a live
system; the reviewers read code.

The rule: fix every finding, audit again, and repeat until a full run finds
nothing. Only then is the code pushed.

| Run | Date | Code audited | Result |
|---|---|---|---|
| 1 | 11 Dec 2026 | app `af319ce`, sdk-go `b579503`, sdk-py `eee98a4`, sdk-rs `a0cd58d` | 35 findings, 4 primitives; all fixed |
| 2 | 11 Dec 2026 | app `54c8fc7`, sdk-go `c655464`, sdk-py `7066151`, sdk-rs `9a09d38` | 15 findings, 1 primitive; all fixed |
| 3 | 11 Dec 2026 | app `8e11625`, sdk-go `a03d019`, sdk-py `f3a1ab6`, sdk-rs `d480a7c` | 15 findings, 1 primitive; all fixed |
| 4 | 11 Dec 2026 | app `96b8f3b`, sdk-go `1531c3d`, sdk-py `3df924c`, sdk-rs `e9eabcc` | 11 findings, 1 primitive; all fixed |
| 5 | 11 Dec 2026 | app `c25e6da`, sdk-go `7cf2d3f`, sdk-py `3cb90b1`, sdk-rs `27c3324` | 7 findings, 1 primitive; all fixed |
| 6 | 11 Dec 2026 | app `00ad193`, sdk-go `3acba1a`, sdk-py `11887e1`, sdk-rs `9803acd` | 2 findings, 1 primitive; all fixed. No SDK findings |
| 7 | 11 Dec 2026 | app `7febea1`, sdk-go `3acba1a`, sdk-py `11887e1`, sdk-rs `9803acd` | 5 findings; all fixed |
| 8 | 11 Dec 2026 | app `6894e01`, sdk-go `4bd5d71`, sdk-py `9712216`, sdk-rs `1aae384` | 4 findings, 2 primitives; all fixed |
| 9 | 11 Dec 2026 | app `c9bbea4`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 5 findings; all fixed. No SDK findings |
| 10 | 11 Dec 2026 | app `d321e1c`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 6 findings (1 high); all fixed. No SDK findings |
| 11 | 11 Dec 2026 | app `9661c6a`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 3 findings; all fixed. No SDK findings |
| 12 | 11 Dec 2026 | app `464d838`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 2 findings (low); all fixed. No SDK findings |
| 13 | 11 Dec 2026 | app `2ee1c17`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 2 findings (low); all fixed. No SDK findings |
| 14 | 11 Dec 2026 | app `7622799`, sdk-go `dbcb71a`, sdk-py `2ca26cd`, sdk-rs `9524d32` | 3 findings; all fixed. No SDK findings |
| 15 | 11 Dec 2026 | app `16fde4a`, sdk-go `2bba223`, sdk-py `306ca45`, sdk-rs `ab1a194` | **0 findings** |
| 16 | 12 Dec 2026 | app `0cca9af` (with approvals, OIDC, health contracts, NetworkPolicy, the playground), SDKs unchanged | 10 findings; all fixed. No SDK findings |
| 17 | 12 Dec 2026 | app `9497598`, sdk-go `2bba223`, sdk-py `306ca45`, sdk-rs `ab1a194` | 66 findings (1 high), 6 primitives; all fixed |
| 18 | 12 Dec 2026 | app `e4fb931`, sdk-go `cf2c85b`, sdk-py `012a245`, sdk-rs `acc5f45` | 58 findings (no high), 5 primitives; all fixed or narrowed |
| 19 | 12 Dec 2026 | app `f417c11`, sdk-go `b635a43`, sdk-py `1a49086`, sdk-rs `bc1da8b` | 37 findings (no high), 6 primitives; all fixed or narrowed |
| 20 | 12 Dec 2026 | app `7aeaa82`, sdk-go `43255e0`, sdk-py `26c4d92`, sdk-rs `920b6bf` | 41 findings (5 medium, no high), 3 primitives; all fixed or narrowed |
| 21 | 12 Dec 2026 | app `81a0961`, sdk-go `43da2c0`, sdk-py `c411a39`, sdk-rs `0ffcd0d` | 36 findings (9 medium, no high), 5 primitives; all fixed or narrowed |
| 22 | 12 Dec 2026 | app `cf10c04`, sdk-go `0aa2910`, sdk-py `da795ab`, sdk-rs `76cb17e` | 32 findings (7 medium, no high), 3 primitives; all fixed or narrowed |
| 23 | 12 Dec 2026 | app `29a6e06`, sdk-go `5505976`, sdk-py `15a151e`, sdk-rs `c586612` | 26 findings (5 medium, no high), 4 primitives; all fixed or narrowed. No Go findings |
| 24 | 12 Dec 2026 | app `8ef5372`, sdk-go `af165bb`, sdk-py `4abfb6b`, sdk-rs `d4e6766` | 23 findings (6 medium, no high), no primitives; all fixed, one narrowed |

Severities are the second check's, which reads each finding again and often
lowers it. A *primitive* is a real weakness that is not exploitable alone.

## Run 1

**What was audited.** 22 units: app 16 (with a second pass over the 6 most
open units), sdk-go 2, sdk-py 2, sdk-rs 2. 38 findings were checked; 8 were
refuted (a control stops them, or the operator sets them deliberately).

### app

| Severity | Finding | Fix |
|---|---|---|
| high | heal-k8s took a workload's patient from a label anyone in any watched namespace could set, so forged symptoms could make the healer roll back another tenant's workload | heal-k8s needs `--patients` (patient → namespaces); symptoms from other namespaces or unknown patients are dropped and counted |
| high | An overlong signal id, or a NUL byte in signal data, crashed incident processes and could stop the healer | Signals are normalised where they enter (probe link and HTTP ingest): bad ids are rejected, NUL and invalid UTF-8 replaced, strings capped; a failed store no longer crashes the incident |
| medium | HTTP ingest let any sender name any patient and failure kind | Each ingest token names its patients; probe-only kinds (`crash`, `supervisor_gave_up`) need an explicit setting |
| medium | Network-exposed HTTP ingest started without a token | Off loopback, ingest refuses to start without a token |
| medium | The database plaintext guard checked the config hostname, not the `DATABASE_URL` host | The URL's host is checked and used for SNI |
| medium | The policy read a remedy's level from one probe while the step ran on another probe of the same patient | A treatment binds to one session at proposal; the policy decides on that session's remedies; steps go only there and are never rerouted |
| medium | The health verdict trusted the sender's failure time, so one future-dated crash kept a patient degraded | `occurred_at` is clamped to arrival + 30 s, and health also bounds by arrival time |
| medium | Triage started one incident per distinct failure with no per-patient cap | At most 100 open incidents per patient; the rest share one overflow incident that no runbook matches |
| medium | Probes accepted any certificate from the CA with the right host name as the healer | The healer's certificate carries `spiffe://heals.dev/healer`, and every probe and SDK requires it |
| medium | In plaintext mode any local process on the healer host could report for any patient and trigger treatments | Plaintext probe links are an explicit opt-in (`HEALS_INSECURE_LOOPBACK=1`), loopback only, and only suggest treatments unless acting is also allowed |
| low | Treatment results were accepted from any session of the patient | A result counts only from the bound session, for the expected step |
| low | Intent log: an unkeyed hash chain with no anchor, in a table that could be updated | The table is append-only (database triggers); new entries are HMAC-SHA-384 with `HEALS_INTENT_LOG_KEY`; the head is logged on every append and `verify(anchor: ...)` catches truncation |
| low | An empty ingest token matched a request with no `Authorization` header | An empty token is a startup error; an empty bearer never matches |
| low | No limit on signals per ingest request | At most 500; the rest are reported as rejected |
| low | heal-k8s: remedy targets were looked up in every namespace | Lookups stay in the patient's namespaces; a patient in several must name one |
| low | heal-k8s: one healer link per label value, with no limit | Links only for listed patients; a refused link stops for good |
| low | BEAM probe: a reused query id got around the 4-query limit | A duplicate id is answered with an error and starts nothing |
| low | BEAM probe: no limit on treatments in flight | At most 4; past that a step is refused as `rate_limited` without starting |
| low | BEAM probe: plaintext link to any address | Plaintext only to a loopback healer |
| primitive | BEAM probe: an uncapped heartbeat interval from the healer crash-looped the link | Clamped to 1 s – 1 h |
| primitive | BEAM probe and heal-k8s: seen nonces live in memory, so a captured step could run again after a restart | See *Replay after a restart* below |
| low (chain) | A local process posing as the healer on a plaintext link could crash-loop a probe, then replay a captured step | Heartbeat clamp, loopback-only plaintext, and the replay rule |

### SDKs

| SDK | Severity | Finding | Fix |
|---|---|---|---|
| Go | medium | One goroutine per treatment request, with no limit; goroutines waiting at the session's end blocked forever | At most 4 in flight, the rest refused as `rate_limited`; results never block after the session ends |
| Go | low | A signal with invalid UTF-8 stopped the probe link for good | Strings are made valid UTF-8 before they go out |
| Go | low | Truncation by bytes split characters and dropped signals | Cut on a character boundary |
| Go | low | Replay protection in memory only, and no upper bound on a step's lifetime | See *Replay after a restart* |
| Go | primitive | The probe verified the healer only by CA and host name | Healer identity pinned (`spiffe://heals.dev/healer`) |
| Python | medium | One thread per treatment message, with no limit | At most 4 in flight, the rest refused |
| Python | low | A remedy that overran its deadline kept running, or started after `FAILED` was reported | A remedy whose deadline passed never starts; async remedies are cancelled; overrunning sync remedies are capped |
| Python | low | Outbound queue without bound | Bounded, with one sender |
| Rust | medium | One task per treatment request, with no limit | At most 4 in flight, the rest refused |
| Rust | low | `stop()` then `start()` emptied the nonce store, so a captured step could run twice | See *Replay after a restart* |

All three SDKs also refuse plaintext to a healer that isn't on loopback.

### Replay after a restart

Probes keep seen nonces in memory. A probe now refuses a step, as `expired`,
when it was issued more than 30 s in the future, is valid for more than
300 s, or was issued before the probe's nonce store started. Every step a
probe can still admit was therefore issued after its store started, so its
nonce is in that store: a restart can't readmit a step. The healer refuses to
start with a step timeout over 300 s (the default is 15 s). The shared
conformance vectors grew from 17 to 25 cases, and every probe and SDK runs
them.

## Run 2

**What was audited.** The code with every run 1 fix merged: 23 units (app 17,
each SDK 2). 20 findings were checked; 4 were refuted or not security. The
Rust SDK had none.

### app

| Severity | Finding | Fix |
|---|---|---|
| medium | Intent log: `verify/0` accepted a chain rewritten entirely with unkeyed or unknown-algorithm entries | Unknown algorithms never verify; unkeyed entries count only up to `legacy_unkeyed_until` (default none) |
| medium | BEAM probe: a treatment request without an envelope crashed the link when 4 treatments were in flight | Answered `REJECTED` in every state; never crashes |
| medium | Tokenless ingest on loopback accepted any patient, with no opt-in and no `Host` check | Needs `HEALS_INGEST_INSECURE_LOOPBACK=1`; a non-loopback `Host` is refused (DNS rebinding) |
| medium | The open-incident cap was per patient only, so made-up patient names opened unbounded incidents | A global cap of 5000 as well, with one global overflow incident; opening is serialised, so concurrent senders can't overrun either cap |
| medium | HTTP ingest inflated up to 16 MB and decoded it with no element or depth bound | 4 MB inflated at most; JSON depth 32 and 100,000 values, checked before decoding; OTLP protobuf at most 10,000 resources, scopes and records, counted on the wire |
| low | No limit on failed bearer-token attempts or on token strength | Tokens of at least 32 bytes; 10 failures a minute from one address get 429 |
| low | BEAM probe: each Welcome added another heartbeat timer chain | One timer per link, tagged with its session |
| low | BEAM probe: plaintext link with no server authentication by default | Plaintext needs `insecure_loopback: true` |
| low | Shared Go probe link (heal-k8s): one goroutine per treatment request, leaking after the session | At most 4 in flight; refusals inline, without a goroutine |
| low | Every signal cast to the one Healing process with no coalescing | At most one queued update per open incident |
| low | No way to deny a probe certificate | Deny list by SPIFFE URI or serial (`HEALS_DENY_IDS`, `HEALS_DENY_SERIALS`) |
| low | BEAM probe: healer-initiated work not rate limited | Queries 60 a minute; refusal logs 10 a minute |
| primitive | The private key file was written with the default mode, then set to 0600 | Created empty and set to 0600 before the key is written |

### SDKs

| SDK | Severity | Finding | Fix |
|---|---|---|---|
| Go | medium | Each request refused as busy started a goroutine, with no limit | Refusals answered inline; dropped and counted if the queue is full |
| Go | low | A step dated ahead of the probe clock could be replayed after a restart | Signed steps are bound to the session (protocol 1.3); see below |
| Python | low | An undo stayed usable after a rollback that failed or overran | Used up when its rollback starts |
| Python | low | A sync `validate` ran with no deadline while holding the executor lock | `validate` runs under the step deadline; the kill switch never waits for a step |

Also fixed, though the second check found no security effect: a Go remedy
that overran its deadline lost its undo. The late undo is now kept, and every
undo runs at most once.

### Signed steps bound to the session

Run 1's replay rule refused a step issued before the probe's nonce store
started. A step dated up to 30 s ahead of the probe's clock could still slip
through after a restart. Since protocol 1.3 every signed step carries the
session id from the healer's Welcome, and a probe refuses a step for any other
session as a replay. A restart or reconnect is a new session, so no captured
step survives it, whatever the clocks say.

## Run 3

**What was audited.** The code with every run 2 fix merged: 23 units (app 17,
each SDK 2), the second check, and the cross-unit pass. 2 app findings were
refuted. Most of what was left is about limits: what one sender, one token or
one peer can make the healer or a probe do.

### app

| Severity | Finding | Fix |
|---|---|---|
| medium | OTLP ingest converted a resource's attributes again for every record, so one request cost attributes × records of CPU | Converted once per resource |
| medium | The global open-incident cap was first come, first served: a sender with about 50 patients could fill it and leave every other patient's new faults untreated | Each sender (token or probe) has its own cap of 500 open incidents |
| medium | The OTLP protobuf limit counted only resources, scopes and records; attributes, events, links and nested values were decoded without bound | Every sub-message at every depth is counted on the wire against one budget |
| medium | Ten bad tokens from an address locked out valid tokens from the same address (a proxy or NAT) | The token is checked first; a valid token always gets through, and only failures are throttled |
| medium | BEAM probe: a signal string with invalid UTF-8 failed to encode and kept the link reconnecting | Signals are cleaned where they're collected: valid UTF-8, bounded strings, bounded depth and entries; one that still can't be encoded is dropped and counted |
| low | A step the probe applied after the healer's step timeout was never undone, and the treatment was recorded as rolled back | A late result is recorded as `applied_late` and undone; a step with no answer is `unknown`, and an interrupted one `interrupted` |
| low | A NUL in a probe's treatment result crashed the intent log | Probe-sent strings are made storable; a bad entry never crashes the log |
| low | No rate limit per ingest token | Requests and signals are rate limited per token |
| low | No rate limit on signals over a probe link | A token bucket per session (200 a second, burst 1000); the rest are counted as rejected |
| low | heal-k8s took a pod's workload from owner references and labels that the pod's creator sets | The workload is the controller chain as the Kubernetes API confirms it |

### SDKs

| SDK | Severity | Finding | Fix |
|---|---|---|---|
| Go | low | Plaintext accepted the name `localhost` without checking where it resolves | A plaintext name must resolve only to loopback addresses, and the link dials the resolved address; done in every probe and SDK |
| Python | medium | No receive-size limit: a peer posing as the healer could make the process buffer up to 4 GiB | 4 MiB at most, checked before reading; every probe and SDK has the same limit |
| Python | low | The kill switch was read before `validate` and not again before the remedy ran | Read again right before the remedy runs, in all five executors; turning it on never waits for a running step |
| Python | low | Signal batches were bounded by count only | 64 KiB per signal and 1 MiB per batch, in every link |
| Python | primitive | Session binding trusted the session id the healer chose, so a step captured on one replica could run on another | See *Sessions belong to one connection* below |
| Rust | low | No deadline on connect, TLS handshake or Welcome | 10 s for connect and TLS, and 10 s for the Welcome, in every link |

### Sessions belong to one connection

Protocol 1.3 bound each signed step to the session id from the Welcome. The
healer chose that id alone, so a step captured from one replica could be sent
to another replica of the same patient under the same id. Now each probe sends
a fresh 16-byte nonce in its Hello, the healer builds the session id from that
nonce plus 16 random bytes of its own, and a probe drops any Welcome whose id
doesn't start with its nonce. A session id is valid on one connection only.
The healer refuses a Hello without a nonce, so probes and healer are updated
together.

## Run 4

**What was audited.** The code with every run 3 fix merged: 23 units, the
second check and the cross-unit pass. Nothing was refuted. The Go and Rust
SDKs had no findings. One open question, whether the healer checks the
patient a probe names against its certificate, was answered from the healer's
code: it does, at the Hello and for every signal.

### app

| Severity | Finding | Fix |
|---|---|---|
| medium | A multi-patient probe was capped per patient it reported for, not as one sender | The probe link passes the sender (`probe:<id>`, or `patient:<name>` for a single-patient certificate) to triage |
| medium | The OTLP protobuf limit didn't count fields the decoder doesn't know | Unknown fields, of any wire type and at any depth, count against the element budget |
| medium | The probe deny lists (`HEALS_DENY_IDS`, `HEALS_DENY_SERIALS`) silently ignored an entry written after `, ` | Entries are trimmed; a malformed entry stops the healer from starting |
| medium | A probe could open any number of sessions, each registering a Hello of up to 4 MiB | A Hello carries at most 64 remedies and 64 queries of bounded size; a sender has at most 1000 sessions; gRPC messages at most 2 MiB |
| low | An incident's first and last seen times used the sender's unclamped clock | They use the clamped time |
| low | The signal rate was per stream, so a reconnect refilled it | One rate per sender, shared by all its streams |
| low | Signal de-duplication was per patient, so one sender could claim another's signal ids | Per sender and patient (additive migration) |
| low | BEAM probe: a crash reason sent to the healer could carry process state | Only the reason's type leaves the app: the exception module or the leading atom |
| primitive | BEAM probe: the supervision-tree query called children without checking they are supervisors | It looks inside supervisors only |
| low | heal-k8s: one lock held across Kubernetes calls with no deadline, so one patient could stall the rest | The lock covers bookkeeping only; steps run one at a time per patient, validation has the remedy's deadline, and the previous-revision lookup is bounded |

Found while fixing: the gRPC server counted every byte of a stream for its
whole life and cut a healthy probe link after 4 MiB. The probe link has no
such lifetime cap now; each message is capped, and volume is rate limited.

### SDKs and probes

| Where | Severity | Finding | Fix |
|---|---|---|---|
| Python | low | A treatment slot stayed taken if the session ended before the treatment started | The worker starts before the task, and always frees its slot |
| Python | low | Undo values were kept forever | At most 1000, each for 24 hours, oldest dropped first; a dropped one is refused as `invalid_params`. The same bound in every SDK and probe |

The same review pass made all five executors (BEAM, heal-k8s, Go, Python,
Rust) agree: a remedy's `validate` runs within the step deadline and a hang or
crash refuses only that step, and an undo is used up when its rollback starts.

## Run 5

**What was audited.** The code with every run 4 fix merged: 23 units, the
second check and the cross-unit pass. Nothing was refuted; the Rust SDK had no
findings.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | The per-patient incident cap was shared by all senders, so an ingest token could fill a patient's slots and push its probe's signals into the overflow incident, where no runbook matches | The per-patient cap is counted per sender, and each sender has its own overflow incident |
| BEAM probe | medium | A kill switch turned on at runtime was lost if the executor restarted | The switch belongs to the VM, not the executor; only `kill_switch(false)` turns it off |
| BEAM probe | medium | A send that timed out (a healer withholding its HTTP/2 window) crashed the link and crash-looped the probe | A send that exits counts as a lost connection; every link (Go, Python, Rust too) now has a send deadline and reconnects |
| BEAM probe | medium | A query whose args held a map entry without a value crashed the link | Decoding is total, and query args are converted in the query's own worker, so bad args fail only that query |
| healer | low | `/healthz` read and decoded JSON bodies without a token check | Only the Alertmanager route parses JSON |
| healer | primitive | The per-sender session cap was checked, then registered, so concurrent Hellos could exceed it | A session registers first, then counts, and backs out if over |
| Go | low | The 64 KiB signal limit applied only when sending, so the buffer held signals of any size while the healer was away | Checked when a signal is buffered, in every probe and SDK |
| Python | low | Refusal text from the healer was logged unescaped (log forging) | Every string from the healer is logged escaped and cut to 200 characters, in every probe and SDK |

## Run 6

**What was audited.** The code with every run 5 fix merged: 23 units, the
second check and the cross-unit pass. The three SDKs had no findings. One app
finding was refuted: the failed-token table clears itself when 10,000
addresses fill it, which only lets an attacker who already has those
addresses start counting again. Two open questions were answered from the
healer's code: it checks every patient a probe names against its certificate,
and its treatment signing key signs only `TreatmentStep`s.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | The OTLP protobuf decoder merges a singular message field sent many times, which costs time quadratic in the repeats | A singular message field repeated in one message is refused before decoding |
| healer | low | No total bound on the Hello data one sender's sessions keep | A Hello holds at most 64 KiB; a sender's sessions together at most 16 MiB (`max_hello_bytes_per_sender`); descriptors are stored once |
| BEAM probe | primitive | While a delivery stalled, pushed signals piled up in the collector's mailbox | Past twice the buffer size, a push is dropped and counted |

## Run 7

**What was audited.** The code with every run 6 fix merged: 23 units, the
second check and the cross-unit pass. One heal-k8s finding was refuted; the
Python and Rust SDKs had none.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | OTLP copied an uncapped `service.name` into every record's source, so one request cost hundreds of normalisations of a long string | Patient and source are worked out once per resource, and the source is cut to 255 bytes reading at most a bounded prefix |
| BEAM probe | medium | The probe turned on OTP crash reports for every logger handler but hid them only from the default one, so another handler of the host app could receive process state | No logger setting is changed: a filter hands crash reports to the probe and every other handler sees exactly what it saw before |
| healer | low | A patient name with control characters was written raw into log lines | Every string a peer sends is logged quoted, escaped and bounded |
| heal-k8s | low | Owner lookups ran for labelled pods in any watched namespace, before the patient check | The patient and namespace check comes first; lookups are cached for 10 s |
| Go | low | A treatment step still queued when its session ended was run, and its result and undo lost | Refused as `replay`; the same fix in every SDK and probe |

## Run 8

**What was audited.** The code with every run 7 fix merged: 23 units, the
second check and the cross-unit pass. Three app findings were refuted or not
security; the Go SDK had none.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | Probe streams refused at the Hello, or idle, were never closed, and streams before a Hello were not counted | A refused stream is closed at once; no Hello in 10 s or silence for four heartbeats closes it; at most 64 streams per peer wait for a Hello |
| heal-k8s | medium | Owner lookups for controllers a pod names had no budget and shared the client remedies use | Lookups have their own client and a budget (2 a second, burst 20); over it, the pod's own name is the source |
| healer | low | Heartbeats, empty batches and results had no rate limit | Every message after the Hello takes a token from one bucket per sender (200 a second, burst 2000); a session that keeps going over is closed; warnings are rate limited too |
| Rust | low | A refused step kept its nonce, so it could be sent again and run later in the session | A step spends its nonce when admitted or refused for anything but its signature, patient, expiry or replay. All five probes and SDKs follow this rule, and the shared conformance vectors check it |
| heal-k8s | primitive | A pod copying a Deployment's owner chain and labels could send crash symptoms under its name | The pod must also run its owner's template (containers, images, command); otherwise its symptoms count for the pod alone |
| Python | primitive | A remedy that ended with a `BaseException` counted as success | Any `BaseException` fails the step |

Also hardened: approving a treatment runs the policy checks again (frozen
patient, budget, one treatment at a time), and JSON numbers longer than 64
characters are refused before decoding.

## Run 9

**What was audited.** The code with every run 8 fix merged: 23 units, the
second check and the cross-unit pass. All five app findings were confirmed;
the three SDKs had none.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | OTLP/JSON time strings were turned into integers with no length limit | A time over 20 digits, or over a u64, falls back to arrival time before any parsing |
| heal-k8s | medium | A hand-made pod copying a Deployment's template could still speak for it | See *Pods and Deployments* below |
| healer | low | The flapping budget counted treatments by fingerprint across patients, so a 64-bit collision crossed patients | Counted per patient and fingerprint |
| heal-k8s | low | Every symptom was logged before admission, bypassing the per-namespace log limit | Logged only after admission, with its namespace, quoted, under the limit |
| BEAM probe | low | The link's reader passed every healer message on with no bound | The reader waits for the link to take each message; a healer that floods or stalls it is cut off and the link reconnects |

### Pods and Deployments

Runs 3, 8 and 9 each found a new way for a pod someone created by hand to
pass as one of a Deployment's pods. Comparing more fields can't end this:
whoever can create pods in a namespace can copy any field. So heals now treats
the right to create pods in a patient's namespace as authority over that
patient (see `09-security-model.md`), and heal-k8s raises the bar: the pod must
be in the Deployment's current ReplicaSet, run its template and have a name
the ReplicaSet controller would give it, and a symptom drives a
Deployment-level remedy only when min(2, replicas) such pods report it within
10 minutes. Until then it counts for the pod alone.

## Run 10

**What was audited.** The code with every run 9 fix merged: 23 units, the
second check and the cross-unit pass. The three SDKs had no findings, for the
second run in a row. One app finding was refuted (the failed-token table, as in
run 6).

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | high | Probe-link messages are decoded by a protobuf library that merges a repeated singular field by appending, so one 2 MiB message from a probe costs the shared healer quadratic CPU | `HealProtocol.WireCheck` (the OTLP check from run 6, made shared) runs before every probe-link message is decoded: a repeated singular field is refused, and elements and depth are bounded. The healer's probe link accepts only this checked codec |
| BEAM probe | medium | The same in the other direction: a healer peer could burn the patient's CPU | The probe runs the same check on every healer message |
| BEAM probe | medium | Healer messages could pile up in the gRPC stream process while the link was stalled | At most 64 unread messages, 8 MiB and 200k elements; past that the stream is reset and the link reconnects |
| healer | low | A lost wakeup in incident coalescing could stop healing from reconsidering an incident | The waiting update is changed in place, or queued again if it was taken meanwhile |
| heal-k8s | low | One quorum vote table for all patients, so one patient's pods could evict another's votes | One table per patient, each capped; a full table evicts only that patient's votes |
| heal-k8s | low | One owner-lookup budget for all patients | Each patient has its own budget (1 a second, burst 10) inside the global one |

## Run 11

**What was audited.** The code with every run 10 fix merged: 23 units, the
second check and the cross-unit pass. Three app findings were refuted; the
SDKs had none for the third run in a row. One open question, whether Go's
protobuf decoder has the same quadratic merge, was answered: it merges in
place, in linear time, and every Go link caps messages at 4 MiB.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| BEAM probe | medium | A treatment's payload was decoded without the wire check, so a peer that can't sign could still cause quadratic decoding | A payload whose signature fails is never decoded; every other decode of a payload runs the wire check first |
| healer | low | A runbook fired on signals from any sender for the patient | Runbooks name their `senders:`, by certificate principal; the default is the executor's kind |
| healer | low | A treatment bound to any session that declared the remedy's name, so a patient's own probe could take a treatment meant for heal-k8s | Runbooks name their `executor:`; a treatment binds only to a session of that kind, judged by its certificate |

## Run 12

**What was audited.** The code with every run 11 fix merged: 23 units, the
second check and the cross-unit pass. Two app findings were refuted as
documented limits; the SDKs had none for the fourth run in a row.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | low | Ingest copied every label and attribute a sender gave into each stored signal | Stored signal data is capped where every path meets (`Triage.normalize`): 64 entries per map or list, 512 values, 16 KiB of JSON; what is cut is recorded under `_truncated`, which a sender can't fake. The fingerprint never reads data, so cutting can't split an incident |
| healer | low | The same for signals from probes | Same fix |

Found while fixing: an Alertmanager alert whose `fingerprint` wasn't a string
crashed the request; such a fingerprint is now ignored.

## Run 13

**What was audited.** The code with every run 12 fix merged: 23 units, the
second check and the cross-unit pass. Two app findings were refuted (a
documented budget limit, and a remedy parameter only the operator sets); the
SDKs had none for the fifth run in a row.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | low | The intent log capped probe text by characters, not bytes, so text of any byte size reached the append-only log | Every string from a peer is cut by bytes on a character boundary, reading only a short prefix: 2000 bytes in the intent log, 1024 for a result's detail, 256 for an undo reference |
| healer | low | The shipped rollback runbook ran on any multi-patient probe allowed for the patient | It names heal-k8s's exact principal as executor and sender; the docs tell operators to do the same for every infrastructure runbook |

Found while fixing: a treatment reason over 255 characters failed to save and
froze the patient; it is now cut. A result with an enum value the healer
doesn't know crashed the executor; it now counts as a failed step. The BEAM
probe cuts wire strings by bytes too. Flaky healing tests were traced to
executors outliving their test's database sandbox.

## Run 14

**What was audited.** The code with every run 13 fix merged: 23 units, the
second check and the cross-unit pass. One app finding was refuted (the shared
owner-lookup budget, a documented limit); the SDKs had none for the sixth run
in a row.

| Where | Severity | Finding | Fix |
|---|---|---|---|
| healer | medium | A probe message was decoded with up to 1M elements before any per-sender limit, about 250 MB at the peak | A message may hold 262,144 elements (a full batch of 500 dense signals; the derivation is in `proto_codec.ex`), and each sender has a decode budget of two such messages at a time, charged before decoding |
| healer | low | The settle-window verdict counted failures from every sender, so a sender the runbook excludes could force an undo | Treatments store their runbook's senders; verification counts only failures from them and the executor |
| healer | low | A probe session outlived its client certificate | An expired certificate is refused, a session closes when its certificate expires, and the deny list is checked again every minute |

## Run 15: no findings

**What was audited.** The code with every run 14 fix merged: 23 units, the
second check and the cross-unit pass. The unit reviewers raised two app
candidates; the second check refuted both. The SDKs had no findings for the
seventh run in a row. This is the first full run with nothing to fix, so the
audit loop ends here and the code is pushed.

One known limit, documented in the code and in the heal-k8s README: all
patients share one global owner-lookup budget (each patient has its own share
inside it). Someone able to create pods for two patients can use it up, and
for a while other patients' crash signals then name the pod instead of its
Deployment, which delays a Deployment rollback. It needs pod-create rights in
two patients' namespaces, and its effect is a delay, not a wrong action.

## Phase 4 review

Phase 4 (learning, `19-learning.md`) was written after run 15, so its change
(app `16fde4a..7148f0c`) had its own security review with the skill's diff
review mode: one reviewer over the whole change, then the gate. Result: no
findings. Two notes went into `19-learning.md`: write access to the healer's
database is now runbook authorship, and the similar-incident lookup must be
scoped to one patient before an agent gets it.

## Run 16: the Phase 2 round

**What was audited.** Everything built since run 15: approvals (CLI, signed
webhooks), OIDC sign-in, health contracts with OTLP metrics, NetworkPolicy
isolation, learning and the polyglot playground. The app grew from 17 to 30
units. Three candidates were refuted or not security; the SDKs had none. One
open question was answered from the Rust SDK's code: with no pinned keys every
step is refused (it fails closed).

| Where | Severity | Finding | Fix |
|---|---|---|---|
| approvals | medium | With OIDC email mapping, revoking an approver didn't stop them signing in | A revoked approver is refused by every sign-in path, OIDC email and webhook relay included, until added again |
| approvals | medium | The final approval didn't check the kill switch again before starting the treatment | The kill switch is checked with frozen, budget and verdict at the final approval; a refusal is recorded |
| CLI | medium | `heals` printed strings relayed by the healer to the terminal with control characters intact | Every string the healer sends is cleaned (control, escape, bidirectional and invisible characters) and capped before printing |
| approvals | medium | A wrong personal token cost a full PBKDF2 run before the lockout check | The lockout is checked before hashing, and a token whose id matches no credential costs no hashing |
| ingest | medium | OTLP packed repeated numbers weren't counted against the element limit | Each packed value counts against the budget before decoding |
| healer | low | The kill switch didn't stop the remaining steps of a treatment already running | The executor checks it before every step, stops and rolls back what ran |
| contracts | low | The contract watch counted every sender's readings, so an excluded sender could hide a breach | A rule is evaluated over all senders, the patient's own and each runbook's senders; a breach in any raises it |
| approvals | low | A webhook's callback rate bucket was spent before its signature was checked | Only after the signature checks out; before that only the per-address limit applies |
| ingest | low | The shared rate-bucket table was wiped when full | Two tables (authenticated and not); full tables drop refilled, then least-recently-used buckets, never everything |
| CLI | low | The OIDC session file was briefly readable by others | Written in an owner-only folder, exclusively, then renamed; a session file readable by others is refused |

## Run 17: a deeper pass

**What was audited.** The same code as run 16 with its fixes, read more deeply:
31 app units and the three SDKs. The reviewers raised 72 candidates; the
second check confirmed 52 in app (1 high), 5 in Go, 7 in Python and 2 in Rust,
found 6 primitives and refuted 3. Several open questions were answered from
code already in place (the Rust SDK refuses plaintext to a non-loopback
healer; the healer replaces NUL and marks unanswered steps unknown).

| Theme | What was found | What changed |
|---|---|---|
| Probe link (high) | A Hello's protocol version was split and parsed before any size check; raw messages stayed pinned by kept strings; idle connections never timed out | Every Hello field is bounded before parsing; kept strings are copied; idle and per-certificate connection limits; stream opens and messages are rate limited before decoding |
| Storage | Signals had no retention; denied proposals grew the intent log without limit | `Healer.Retention` prunes signals (30 days, 100,000 per patient by default) and never touches incidents, treatments, reports or the intent log; proposals are capped per patient |
| Intent log | A negative-zero reading broke verification; a failed append could leave a treatment stuck | Numbers are made canonical before hashing (old chains still verify); a proposal stays void until its entry is written; verification reads in pages |
| Healing | One patient could keep the healing process busy; the runtime kill switch lived only in memory; budgets counted from the proposal | Incident work runs in bounded tasks; the kill switch applies at once, is persisted and restored at boot; budgets count from approval |
| Contracts and triage | Breaches shared one principal and cap; one slow patient stalled the watch; a 64-bit fingerprint collision could join another sender's incident | Per-patient caps; the watch rotates, runs patients in parallel with timeouts and a round deadline; a signal never joins an incident of a different problem |
| Approvals and CLI | A revoked approver's earlier approval still counted; no per-sender queue cap; the CLI sent an approval before showing the steps and skipped the name check for IP URLs | Approvals count only while the approver is valid; per-sender caps; `heals approve` shows the steps and hash first; IP certificates are checked; responses are streamed and capped |
| Config | Unknown kill-switch or autonomy values failed open; a bad ingest-token entry printed the token | Both stop the healer at startup; entries are reported by position |
| Probes and SDKs | Leaked channels and response processes; a crashing helper reset the executor; raw error text reached the healer; results lost when a session ended; unbounded queues and resends | Channels and streams are closed; remedies run monitored; only error types are sent; an undelivered result is logged and rolled back locally; healer messages capped at 64 KiB; at most 5 resends; NUL replaced; data nesting capped |
| heal-k8s | Isolation could report success while other policies still allowed traffic; remedies acted by name only; terminating pods counted towards a quorum | Isolation refuses when other policies allow traffic; remedies recheck UID and patient label; rollback needs a recent rollout; terminating pods are ignored |
| Dev tools | Dev Erlang nodes listened on all interfaces with a published cookie; the playground built SQL from probe data | Loopback only with a random cookie per run; psql variables; a dev-script check runs in CI |

## Run 18: after the run 17 fixes

**What was audited.** The same scope with the run 17 fixes in place. The
reviewers confirmed 40 findings in app, 9 in Go, 2 in Python and 7 in Rust,
with 5 primitives and no high. Most were limits that held per connection or
per sender, where one patient or one probe could still use up a share meant
for many.

| Theme | What was found | What changed |
|---|---|---|
| Approvals | An approver revoked while a request was in flight still counted; a shared address bucket could lock out valid tokens; contract-breach requests skipped the per-sender cap | The approver is re-read once the body arrives; a valid credential passes an emptied address bucket; each request is charged to the sender the runbook acts on |
| Kill switch | A treatment's log entry could turn the switch off again at boot | Only the healer's own entries restore it, and an unreadable one keeps it on |
| Listeners | Ingest, the approvals API and the probe link had no total connection limit; a probe that stopped reading held sends | Connection limits and read timeouts; sends give up after 10 s; small reply buffers; a certificate's connections count only after a completed handshake |
| Fairness | Budgets, freezes, signal rates and retention were shared by every patient or sender of a probe | Each is counted per patient and executor or per sender; signals over a rate are asked to be resent |
| Contracts | A count with no readings looked healthy | Missing readings count as missing; each recent sender is also evaluated on its own |
| Runbooks | A runbook could not see the namespace of the symptom | `namespace:` matching and `{{namespace}}`; a runbook never acts on another namespace |
| Ingest | Token principals were named by position; bad field types gave a 500 with a stack trace | Principals are `ingest:<id>` or a token hash; bad fields get 400 |
| Remedies | `restart_child` could restart the probe's own tree or leave a child stopped; an overrun step reported rolled back | The probe's tree, other applications and temporary children are refused, and the restart always completes; an overrun step gets no answer, so the healer freezes the patient |
| heal-k8s | One namespace could silence warnings for others; isolation ignored the running pods' labels | Per-patient budgets; isolation checks running pods; `heals.dev/no-rollback` |
| SDKs | A failed result send lost the rest; a silent healer kept the session open; replays and refused steps did not count against limits | Unsent results go back to the queue; a session silent for three heartbeats ends; replays and refusals count; signals are kept encoded; rollback runs newest first |
| Dev and playground | Distributed Erlang with a published cookie; a fixed dev database password | No cookie on the command line, orders runs without distribution; a random dev password in `tools/dev/keys` |

Narrowed, not closed: the incident identity still leaves out the namespace (it
is part of the protocol fingerprint); the webhook queue cap is per patient;
there is no per-address connection limit on the HTTP listeners.

## Run 19: after the run 18 fixes

**What was audited.** The same scope with the run 18 fixes in place. The
reviewers confirmed 28 findings in app, 2 in Go, 2 in Python and 5 in Rust,
with 6 primitives and no high. The pattern of run 18 continued one level
down: limits that were now per patient still let one executor or one sender
of a shared patient affect another, and the network listeners still lacked
limits per address and per request.

| Theme | What was found | What changed |
|---|---|---|
| Gate and healing | The verdict, flapping budget and cooldown mixed readings and treatments of different senders and executors | Each counts only the runbook's senders and executor; a containment step (`isolate_workload`) is kept when the verdict is bad, until a person lifts it |
| Runbooks | A flooding sender could choose the namespace a runbook acted in | The namespace comes from the runbook's own senders' newest signal |
| Learning | Report budgets were shared across patients; a report could misread approvals or hide a cut list | Per-patient budgets under a total; approvals and verdicts read from their own entries; truncation is stated |
| HTTP listeners | No per-address connection limit, no request deadline, answers before the body kept the connection | Per-address limits at accept, request deadlines, bounded keep-alive, HTTP/2 off on these listeners, early answers close the connection |
| Probe link | Stalled handshakes, unfinished messages and denied or retired certificates could hold resources | Handshake timeout and per-address cap, bounded unfinished messages, denied certificates fail the handshake, retired ones close |
| Ingest | A shared sender's patients shared one bucket; one oversize OTLP record refused the whole export | A bucket per patient; records past a limit are left out and the rest kept |
| Probes | The kill switch was read before the last validation; `restart_child` accepted dynamic supervisors | Kill switch and session read again right before apply; dynamic supervisors refused; tree answers bounded |
| SDKs | Results of steps still running when a session ended could be lost; a rate limit of 0 was raised; batch size ignored framing; signal times out of range | One hand-off after the last step; 0 is honoured; framing counted; out-of-range times are sent as now; the executor clock never moves back |

Narrowed, not closed: the step signature has no context string (a protocol
change for a later revision); an OIDC approver's own bucket can still be
drained by someone who knows the subject from a shared address.

## Run 20: after the run 19 fixes

**What was audited.** The same scope with the run 19 fixes in place. The
reviewers confirmed 33 findings in app (5 medium) and 8 low ones in the SDKs,
with 3 primitives. The count did not fall: each round's limits and buckets
are new code the next round reads. This round's fixes aimed at whole classes
instead of single places.

| Theme | What was found | What changed |
|---|---|---|
| Approvals | Unverified OIDC tokens could drain a named approver's fallback bucket; a revoked approval could be given again | A token's signature is checked against the cached keys before a named bucket is spent; an approval that stopped counting can't be repeated by the same approver |
| Keys and names | Patient names and other values of any size became rate-limit and table keys | Names are bounded where they enter, before any table keeps them |
| Ingest | Totals were per request; invalid UTF-8 refused a whole protobuf export | Totals shared between resources; only the bad record is left out |
| Healing and contracts | An app's runbook could hide an operator's; an empty window looked healthy for heartbeats sent by another sender | Runbooks with a busy executor are passed over; empty-window rules expect the patient's own probe unless `senders:` says otherwise |
| Listeners | Per-address caps could be sidestepped across an IPv6 prefix | Caps per IPv6 /56 and /48; larger listener totals |
| Probes | The probe's gRPC receive size followed the send size | The receive side is bounded separately |
| SDKs | A clock stepped back could reopen replays; a healer could flood messages; reconnects could storm; a lost result could roll back over a newer step; no revocation check | Monotonic clocks and an expiry floor for forgotten nonces; a message cap per minute; backoff resets only after a stable session; rollback skips when a newer apply ran; an optional CRL file, checked at every handshake |

Changes for operators: a contract rule that breaches on an empty window now
expects readings from the patient's own probe unless it names `senders:`;
`handshake_proof_ms` is gone; the approvals API allows 1,024 connections and
ingest 4,096.

Narrowed, not closed: opening a new incident still takes one global lock (a
per-sender lock would break the global cap); OTLP JSON with invalid UTF-8 is
refused whole, since it is not valid JSON.

## Run 21: after the run 20 fixes

**What was audited.** The same scope with the run 20 fixes in place. The
reviewers confirmed 25 findings in app (7 medium), 2 medium and 3 low in
Rust, 2 low in Go and 4 low in Python, with 5 primitives. This round's fixes
favoured simple bounds and one shared rule over new mechanisms.

| Theme | What was found | What changed |
|---|---|---|
| Shared caps | Each cap (incidents, approval queue, webhook queue, proposals) had its own sharing rule, and one party could crowd out the rest | One fair-share rule (`Healer.FairShare`) for all of them; totals stay hard limits |
| Ingest | OTLP JSON from a multi-patient token could name any patient; a resource could repeat its identity; duplicate token values were accepted | OTLP JSON only from a one-patient token; repeated identities skipped; duplicate tokens stop the healer at start |
| Probe link | Bad `grpc-timeout` values, oversized results and too many unfinished handshakes per IPv6 prefix | Refused at the gate; results rebuilt small before sending; handshake caps per prefix and in total; streams over the open rate end the connection |
| Approvals | A removed relay's approvals still counted; a channel not configured took answers; revocation ignored clock skew | Relayed approvals end with the relay; unknown channels get 403; the cut-off allows for skew |
| Healing | Bad signal times and kinds reached the open lock; placeholders expanded inside inserted values | Rejected first; placeholders filled in one pass with a params bound |
| Probes and heal-k8s | Unbounded interim headers and length prefixes; `rollback_rollout` on a paused deployment; a cluster-wide watch | Bounded; paused or unsynced deployments refused; only the patients' namespaces are watched, with a RoleBinding per namespace |
| SDKs | TLS session resumption skipped the CRL check; floods counted per session; reconnect resets differed; a late remedy could roll back over a newer step | No resumption; sessions end after an hour so the handshake checks again; floods counted across sessions; one backoff rule (30 s of stable session) in all three |

Changes for operators: multi-patient senders must export OTLP as
`http/protobuf`; heal-k8s's watch role is now bound per namespace (delete the
old `heal-k8s-watch` ClusterRoleBinding on upgrade); new probe link keys
`max_handshakes`, `max_handshakes_per_ipv6_prefix`, `max_streams_per_connection`.

## Run 22: after the run 21 fixes

**What was audited.** The same scope with the run 21 fixes in place. The
reviewers confirmed 22 findings in app (6 medium), 1 medium and 3 low in
Rust, 2 low in Go and 4 low in Python, with 3 primitives in app.

| Theme | What was found | What changed |
|---|---|---|
| Ingest | One Alertmanager notification from a multi-patient token could mix patients; refused and over-size bodies left no trace; a negative OTLP enum value refused the whole export | One patient per notification (else `400`); refusals logged with the sender within its log budget; the bad record alone is left out |
| Probe link | The Welcome allowed batches larger than the sender's burst; partly received messages per certificate were unbounded; failed handshakes filled the log; a deny-list entry could name no identity | Batches within the burst; `max_incomplete_per_peer` (16); failed handshakes not logged; a `HEALS_DENY_IDS` entry that can't match stops the healer at start |
| Dev defaults | Plaintext link and tokenless ingest worked without an opt-in; the intent log used a published key | Both need `HEALS_INSECURE_LOOPBACK` / `HEALS_INGEST_INSECURE_LOOPBACK`; dev scripts make a random intent-log key, and the published one is refused outside tests |
| Retention | Closed incidents were bounded only by age | `max_closed_incidents_per_patient` and `max_closed_incidents`, with an index for the prune |
| Approvals | Revoked tokens, failed OIDC proofs, relayed answers after a revoke, credential-less API approvals and the list endpoint each had a gap | Active token set; `failed_proofs_*` bounds; a webhook answer counts only if signed after the last revoke; API approvals need a credential; `GET /v1/approvals` is fair per patient with `total` and `truncated`; a repair migration resets `not_before` from the intent log |
| Healing and probes | `contract:` runbooks could name a namespace; a BEAM remedy that died mid-apply was recorded as failed and rolled back; Vitals crashed on huge values; heal-k8s caches kept whole objects | Such runbooks refused at start; that outcome is unknown, so the treatment ends `interrupted`; values over 1e15 dropped; caches keep bounded fields |
| SDKs | A full buffer dropped from whatever came next; a long send could outlive the session's age; batches kept going out while `max_pending` waited; a far-future expiry crashed Rust; rollback could undo an undelivered step under a newer one | Drop from the busiest kind and source; a hard session deadline; no new batch while `max_pending` wait; the expiry is refused; rollback stops at the first newer step that stays |

Narrowed: the heal-k8s pod cache has bounded fields but no per-patient count;
an applied isolation always warns that connections opened before it may
survive, with no setting; contract runbooks stored in the database are not
checked at start, they never match.

Changes for operators: an Alertmanager shared by several patients must
`group_by: ['heals_patient']`; a shared OTLP collector keeps its batches under
4 MB; dev needs the two loopback opt-ins and a dev database written with the
old intent-log key must be dropped; new keys `max_incomplete_per_peer`,
`max_closed_incidents_per_patient`, `max_closed_incidents`, `failed_proofs_*`;
migrations add an incidents index and repair approvers' `not_before`.

Follow-up (closing what run 22 narrowed, and run 23's #4, #8 and #16 in
the same areas):

- The heal-k8s pod cache holds at most `--max-pods` (default 1000) pods
  per patient and namespace, and per namespace for unconfigured patients;
  past its share a pod is not cached, and the first refusal is logged.
- `--networkpolicy-ends-established` says the network plugin ends
  connections opened before an isolation; only without it does the applied
  result warn that they may survive. heal-k8s still can't see or end such
  connections itself: that needs node-level access to conntrack.
- A database contract runbook naming a namespace is refused when stored
  (promotion, and a constraint on rows not retired); one stored before
  stops the healer at start until it is retired.
- The probe-link and ingest TLS listeners' log-capture tests fail without
  `log_level: :error` on OTP 28.5: failed handshakes write no line.
- An Alertmanager notification is split by each alert's `heals_patient`, so
  a shared Alertmanager no longer needs `group_by`; each alert is checked
  and decoded alone, and patients share the values a notification may hold
  (fair share). The 4 MB body limit still covers the whole notification.
  The content type is checked before the body is read (run 23 #8).
- An OIDC approver linked by subject keeps a proof bucket of its own past
  its address's limit, also before its first sign-in (run 22 #9 was
  closed for personal tokens only).
- A relayed approval counts only while its webhook is loaded, has a
  callback secret and covers the patient (run 23 #4); a repair migration
  gives an OIDC link moved to another approver the `not_before` of its
  earlier approver's revocation (run 23 #16).
- The dev scripts drop and make again a `heals_dev` database written with
  the old published intent-log key, with a one-line notice.

Changes for operators after the follow-up: no `group_by` for a shared
Alertmanager (still a choice if one patient's alerts can be huge); new
heal-k8s flags `--max-pods` and `--networkpolicy-ends-established`; a stored
contract runbook naming a namespace must be retired before the healer
starts; migrations add a runbooks constraint and repair moved OIDC links.

## Run 23: after the run 22 fixes

**What was audited.** The same scope with the run 22 fixes in place. The
reviewers confirmed 20 findings in app (3 medium) with 3 primitives, 2
medium in Python, 4 low in Rust with 1 primitive, and none in Go. Run 23's
#4, #8 and #16 were fixed with the run 22 follow-up above.

| Theme | What was found | What changed |
|---|---|---|
| Shares between senders | Closed-incident bounds evicted other senders' incidents; proposals had no bound per sender across patients | Incidents record their opener, and eviction starts with the senders that opened the most; `proposals_per_principal` (100), shared fairly |
| Signal floods | Crash signals and telemetry rules had no limit per source; heal-k8s budgets did not scale with patients | A BEAM probe takes at most `fingerprint_limit` signals of one fingerprint per `fingerprint_window_ms` and sheds the most frequent first; heal-k8s gives each patient min(20, 200/n) a second |
| Approvals | Forged JWTs could drain an approver's proof bucket; long OIDC identities were never recognised as signed in; a stale cache load could revive a retired runbook | Failed proofs charged per identity and address; with the buckets empty a token is still checked a few at a time, so a valid one gets through; long keys looked up hashed; a generation counter and a database check before a learned runbook runs |
| Healing and contracts | One bad patient name stopped every contract watch round; a patient's own slow treatment held off the operator probe | The bad patient is skipped; only outside executors exclude each other |
| Ingest and probe link | WireCheck's first pass had no totals; one probe could use the shared stream log budget; vital size was checked on the stored number | The first pass stops at 4 times the totals; stream log lines budgeted per peer; vital size measured on the text |
| Probes | Histogram lists cut their last bucket; a disconnect left a second reconnect chain; an event vital detached on a raising `error` function; a rollback could drop the patient label | Cuts at 65; one reconnect timer; the vital stays attached; such templates are refused |
| SDKs | Python: SETTINGS floods and GOAWAY bypassing the abort. Rust: results lost on a session cut, long flushes ending a live session, a far-past time panicking. All: an older overrun step rolled back under a newer one | Frames counted from headers; every transport aborted at session end; results held until sent; one batch per turn; time clamped; overruns and healer rollbacks count as changes in all three. Go also caps header lists at 64 KiB and ignores DNS service config |

Narrowed: the healer's own contract sender is exempt from the proposal
cap. #15 (clients behind one local proxy share an address's 32
connections) was first only documented, since any finite share can be
filled by one client. A follow-up fixes it in code: with `trusted_proxies`
set, each request from a trusted proxy counts under its client's address
from the forwarding header (the rightmost that is no trusted proxy), for
the rate, failed-token and failed-proof buckets and for the client's
connection share while it is handled; the proxy's own connections are held
only to `max_connections_per_proxy` and the listener's total. HTTP ingest
takes the same setting. Without it, or behind a tunnel that writes no
forwarding header, the proxy must still limit connections per client.

Changes for operators: new keys `proposals_per_principal`,
`unproven_checks_at_once`, `unproven_checks_wait_ms`,
`stream_log_lines_per_second`, `stream_log_lines_burst`, and the BEAM
probe's `fingerprint_limit` and `fingerprint_window_ms`; `data_max_entries`
is 65; a migration adds `incidents.opener` (older incidents count as one
sender). After the #15 follow-up: new keys `trusted_proxies`,
`forwarded_header` and `max_connections_per_proxy` for the approvals API
and HTTP ingest, and `HEALS_APPROVALS_TRUSTED_PROXIES`,
`HEALS_INGEST_TRUSTED_PROXIES`, `HEALS_APPROVALS_FORWARDED_HEADER`,
`HEALS_INGEST_FORWARDED_HEADER`; nothing changes unless they are set.

## Run 24: after the run 23 fixes

**What was audited.** The same scope with the run 23 fixes in place. The
reviewers confirmed 18 findings in app (6 medium), 2 low in Go, 1 low in
Python and 2 low in Rust, with no primitives. Fixed together with run 23's
#15 in code: with `trusted_proxies` set, the approvals API and HTTP ingest
count each client behind a proxy by its forwarded address.

| Theme | What was found | What changed |
|---|---|---|
| heal-k8s caches | Deployments had no cap; lists were loaded whole before the cap; slim objects kept long strings; a rollback could reopen an isolation | Deployments capped per share (`--max-deployments`); lists paged 10 at a time and slimmed per page; every kept string bounded; rollback of an isolated deployment refused |
| Shared OTLP and retention | One patient past the totals got a shared export refused; a shared sender's retention ignored patients | That patient is levelled to its share and the rest kept; retention levelled between the sender's patients |
| Crash identity | Pids, text child ids and supervisor names let app users make new fingerprints at will; telemetry rules shared one | Unnamed supervisors named by module, pids and refs folded, text ids quoted; fingerprints bounded per group; each rule has its own subject |
| Approvals | A retired runbook could start through the cache; ID tokens with extra audiences and no `azp` passed; PBKDF2 ran before the token's own limit | Answers read the runbook's state from the database; `azp` required with extra audiences, access-token claims refused; derivations run a few at once, after the token's bucket |
| Listeners | `max_incomplete_per_peer` was sampled; new TLS handshakes had no rate | Counted from a message's prefix; handshake tokens per address and per listener on all three listeners |
| Reports | A backslash before a pipe could break a table cell | Pipes and backslashes from peers shown as look-alikes |
| SDKs | Acks counted toward the flood limit; resends held back results; Python counted frame starts only; Rust ignored a revoked intermediate; an overrun without rollback wasn't a change | Fixed in all three where they applied: first acks not counted, results and heartbeats between resends, every read counted, the chain checked against the file's CRLs, overruns counted |

Narrowed: #14, text supervisor names can still make about 2,100 fingerprints
in a window, more than one patient's incident cap; a tighter bound would
fold real apps' signals.

Changes for operators: new keys `trusted_proxies`, `forwarded_header`,
`max_connections_per_proxy`, `token_checks_at_once`,
`token_checks_wait_ms` and the handshake rates; heal-k8s `--max-deployments`;
new OIDC refusals `untrusted_audience` and `access_token_claims`.

## Summary

| Runs | Findings fixed |
|---|---|
| 1 | 35 (2 high), 4 primitives |
| 2 to 5 | 48, 4 primitives |
| 6 to 9 | 16, 3 primitives |
| 10 to 14 | 16 (1 high) |
| 15 | 0 |
| 16 | 10 (Phase 2 round) |
| 17 | 66 (1 high), 6 primitives |
| 18 | 58, 5 primitives |
| 19 | 37, 6 primitives |
| 20 | 41 (5 medium), 3 primitives |
| 21 | 36 (9 medium), 5 primitives |
| 22 | 32 (7 medium), 3 primitives |
| 23 | 26 (5 medium), 4 primitives |
| 24 | 23 (6 medium) |

## Facts for the operator

Facts the audit could not decide from the code, for the operator: the
deployed proxy in front of HTTP ingest, the database's own roles (the intent
log is append-only by trigger, and an owner role can still drop a trigger),
and where the intent log's head is anchored outside Postgres. Stored signals
were then bounded only per row and by rate; since run 17, `Healer.Retention`
prunes them (see run 17), and since run 18 it also deletes closed incidents
that no treatment refers to.

## Fix commits

Every fix is a commit in the repository it changes. For each run, the list is
every commit between the code that run audited and the code the next run
audited, so it is the complete set of changes the next run reviewed. App
commits are SHA-1; SDK commits are SHA-256. Hashes are shortened to 10
characters.

### Run 1

**app**

- `cdecd0e540` TLS: healer accepts pure ML-KEM-1024; probes offer ML-KEM-1024 only
- `72ee9345e9` heal_probe: bound treatments in flight, refuse reused query ids, clamp heartbeat
- `db1305fcb2` heal-k8s: patients bound to namespaces; links only for configured patients
- `78b2d66e9f` Healer: fix the audit findings in ingest, healing, triage and the intent log
- `c91305080f` Probes: no replay after a restart; healer identity pinned; plaintext only to loopback
- `54b6ad96b5` Admission: no skew on the nonce-store bound
- `54c8fc793f` Healer refuses a step timeout longer than probes admit (300 s)

**sdk-go**

- `738395d04c` TLS: P-384 + ML-KEM-1024 hybrid only (CNSA 2.0); Go logo in README
- `931c7a0875` Bound treatments in flight, valid UTF-8 on the wire, plaintext only to loopback
- `f2b17c89de` README: steps run one at a time, at most 4 in flight
- `3310debca7` No replay after a restart; the healer's identity is pinned
- `c655464635` Admission: no skew on the nonce-store bound (vectors synced)

**sdk-py**

- `62267f262e` sdk-py: grpclib transport with ML-KEM-1024 key exchange (CNSA 2.0)
- `656b97d3d5` README: official Python logo and trademark note
- `bf0f37268b` No replay after a restart; the healer's identity is pinned
- `7066151ca8` Admission: no skew on the nonce-store bound (vectors synced)

**sdk-rs**

- `19bfc80ae4` TLS: ML-KEM-1024 only (CNSA 2.0); Rust logo in README
- `d9a13c907e` Bound treatments in flight, plaintext only to loopback
- `9a09d38c93` No replay after a restart; the healer's identity is pinned

### Run 2

**app**

- `e0c9f51b79` Audit run 2: fix every finding in app
- `8e11625147` Protocol 1.3: every signed step is bound to its session

**sdk-go**

- `93c5901fd9` Busy refusals inline; a late remedy keeps its undo; undo used once
- `a03d019577` Protocol 1.3: a step runs only on the session it was issued for

**sdk-py**

- `b073352d63` Undo used once; validate within the deadline; kill switch never waits
- `f3a1ab6dad` Protocol 1.3: a step runs only on the session it was issued for

**sdk-rs**

- `d480a7c66d` Protocol 1.3: a step runs only on the session it was issued for

### Run 3

**app**

- `27edf854cf` OTLP ingest: resource attributes converted once; every element counted on the wire
- `8c2a69c426` Ingest lockout: a valid token from a throttled address gets through
- `b20004c747` Intent log: probe-sent strings are made storable; a bad entry never crashes the log
- `444ffb4d59` Triage: a cap per sender, so one sender can't fill the global cap
- `72975ddd7c` Ingest: a rate per sender, for requests and for signals
- `947dde4636` Executor: a step with no answer is unknown, never silently rolled back
- `6e454c8b1e` heal-k8s: a pod's source is its workload only as the API confirms it
- `054a9ec111` Ingest: flatter OTLP collect and authorize (credo strict)
- `96b8f3bdc6` Session ids belong to one connection; every probe link bounded

**sdk-go**

- `1531c3d373` Session ids belong to one connection; the link is bounded

**sdk-py**

- `3df924c3fe` Session ids belong to one connection; the link is bounded

**sdk-rs**

- `e9eabcc7a7` Session ids belong to one connection; the link is bounded

### Run 4

**app**

- `567a916bc6` Triage: an incident's first and last seen times use the clamped signal time
- `65ebc90bf9` Triage: a multi-patient probe counts as one sender
- `a0d765c155` Probe link: one signal bucket per sender, and a cap on its sessions
- `4b05999d2a` Ingest: unknown OTLP fields count against the element budget
- `d58627d6e9` Triage: a signal id is unique per sender, not per patient alone
- `198aa7fe46` Probe link: bound the Hello, and a sender's sessions across patients
- `02dec99770` Probe link: deny lists trim their entries and refuse bad ones
- `2610879317` Probe link: a stream isn't cut after 4 MiB of traffic
- `acbb4c5349` heal_probe and heal-k8s: crash reasons, supervision queries, executors
- `c25e6dab4b` heal_probe and heal-k8s: an undo is used up when its rollback starts

**sdk-go**

- `7cf2d3f63d` Undo values are bounded; Validate runs within the deadline

**sdk-py**

- `3cb90b191c` Treatment slots and undo values are bounded

**sdk-rs**

- `cbd53ca9a1` Undo values are bounded by count and age
- `27c3324250` Validate runs within the deadline; an undo is used up when rollback starts

### Run 5

**app**

- `b77ef8f266` Healer triage: the per-patient incident cap counts per sender
- `c99652dffc` Healer ingest: /healthz never reads a request body
- `66ec4b8c01` Healer probe link: the per-sender session cap holds under concurrent Hellos
- `00ad19306b` heal_probe, heal-k8s, probelink: fail-safe kill switch, total decoding, bounded sends and logs

**sdk-go**

- `3acba1a927` Bound sends and signals at enqueue; log healer strings quoted

**sdk-py**

- `11887e1981` Peer text is logged quoted; stalled sends reconnect; oversized signals aren't buffered

**sdk-rs**

- `9803acd379` Oversized signals are dropped when reported; stalled sends reconnect; peer text is logged escaped

### Run 6

**app**

- `d343b7714f` Healer ingest: refuse a singular OTLP message field repeated in one message
- `a00b577691` README: note the OTLP singular-field rule
- `c50a62f474` Healer probe link: bound Hello data per Hello and per sender; keep descriptors once
- `7febea1950` heal_probe: bound the Collector's mailbox while a delivery is stalled

### Run 7

**app**

- `6894e01bb6` Fix run-7 audit findings: OTLP source cap, SASL scope, log escaping, k8s lookups, queued steps

**sdk-go**

- `4bd5d714ba` A step still queued when its session ends is refused, not run

**sdk-py**

- `9712216626` A step still queued when its session ends is refused, not run

**sdk-rs**

- `1aae384f07` A step still queued when its session ends is refused, not run

### Run 8

**app**

- `c6a1a9b30c` Fix run-8 audit findings: probe stream limits, owner lookup budget, forged pods, nonce spend
- `c9bbea412f` Probe message bucket is per sender; probelink batch test no longer timing-bound

**sdk-go**

- `dbcb71aa91` A refused treatment step spends its nonce

**sdk-py**

- `2ca26cdc16` A remedy ending with a BaseException fails; a refused step spends its nonce

**sdk-rs**

- `9524d32e9a` A refused treatment step spends its nonce

### Run 9

**app**

- `0e67861844` OTLP/JSON times: refuse digit strings longer than a u64
- `aea155ca59` heal-k8s: a Deployment symptom needs a quorum of its current pods
- `d170edc947` Flapping budget is counted per patient and fingerprint
- `6d717a4d4b` heal-k8s: log symptoms only after admission, per-namespace limited
- `83f2ab91d7` Probe link: hand healer messages to the link one at a time
- `d321e1c170` Probe link: keep credo strict happy in the reader's handoff loop

### Run 10

**app**

- `f817d6b6a0` Probe link: check each message on the wire before the healer decodes it
- `b11c9d7f1f` Probe: check the healer's messages before decoding, and bound the unread queue
- `5d4a1eb079` Healing: no lost wakeup when coalescing incident updates
- `9692c92c90` heal-k8s: one quorum vote table per patient
- `9661c6a5a8` heal-k8s: owner lookup budgets per patient, within the global one

### Run 11

**app**

- `cff2c20a7f` heal_probe: wire-check a treatment payload before decoding it
- `464d8380a4` Healing: a runbook names the probe that runs it and the senders that trigger it

### Run 12

**app**

- `2ee1c17` Triage: bound each signal's stored data by entries, values and bytes

### Run 13

**app**

- `cb1caaa1a3` Healer: cap probe and peer strings by bytes, not graphemes
- `7e122038a5` Healing: the shipped rollback runbook names heal-k8s's exact principal
- `1faaf35e35` Tests: stop treatment executors before the sandbox owner goes
- `6ecf9a6425` LogText.cap: drop an unreachable clause; test Triage's byte caps
- `2841bc258d` Executor: a result enum the healer doesn't know is a failure, not a crash
- `762279995f` heal_probe: cut strings on the wire by bytes, not graphemes

### Run 14

**app**

- `f2ae38ef42` Health: verify a treatment only on failures from its runbook's senders
- `c32b4aacb6` Probe link: decode a probe message within a budget, and a sender within one too
- `16fde4a4a2` Probe link: a session ends when its client certificate expires or is denied

### Run 16

**app**

- `6d21a55` revoke marks the approver revoked for every sign-in path
- `9401c93` approvals: lockout before hashing; webhook buckets after the signature; rate buckets never wiped
- `ebcfe90` kill switch at the final approval and before every step
- `40eec86` contract watch: an excluded sender can't hide a breach
- `c41d5f2` OTLP: packed repeated values count against the element budget
- `bcefb3f` heals CLI: clean every string from the healer before printing
- `cd84502` heals CLI: the session file is never readable by others
- `9497598` Credo

### Run 17

**app**

- `6144421503` healer: bound a Hello before its version is parsed; copy what a session keeps
- `75da129b5f` heal_probe: a dropped connection leaves no channel or stream process behind
- `0d84bb2666` heal_probe: remedies run unlinked; only error types reach the healer
- `6d9e99f784` heal_probe: an event that makes a telemetry rule raise no longer turns it off
- `ad8ce77664` heal_protocol: serves?/1 bounds a peer's version before parsing it
- `66a1d4b52c` heal_protocol: the private signing key is never in a file others can open
- `ec47908d14` healer probe link: rate stream opens, pace before decode, idle connections close
- `43555f9722` probelink: a signal with invalid UTF-8 no longer wedges the link
- `adb3b157f1` heal-k8s: a remedy's error detail is never cut mid-character
- `61721774ed` heal-k8s: remedies act only on the object validated; rollback only after a rollout
- `c64cd5eda1` heal_core: Signal.digest/1, the whole SHA-256 the fingerprint is cut from
- `b37ca0be9d` healer triage: no cross-problem merges, copied keys, per-patient contract cap, log budget
- `a399891331` heal-k8s: an isolation's allow rules refuse IPv4-mapped CIDRs
- `e36b5bb9b9` healer ingest: bound the requests one sender has in decode at once
- `0b0884996f` healer: prune stored signals by age and per patient
- `66c0090fa0` heal-k8s: isolate_workload refuses when other policies keep the target open
- `9f9bd745f6` heal-k8s: pods being deleted never count towards a Deployment's quorum
- `ec5c58aadd` healer intent log: hash numbers as jsonb returns them; verify in pages
- `5d5217aa25` dev scripts: distributed Erlang on loopback only, with a cookie per run
- `1f8fee0373` dev: healer.sh no longer lets plaintext probes act or ingest go tokenless by default
- `69e47c643a` playground.sh: SQL takes values as psql variables, never pasted in
- `0f5ce30f5f` polyglot-shop checkout: listen on LISTEN_ADDR, loopback by default
- `44c039a49f` healer healing: consider incidents off the process, log before acting, keep the kill switch
- `ff9894a7df` healer approvals: unproven guesses spend their own bucket, not the approver's
- `56192e31d3` probelink: the SDKs' bounds: 64 KiB from the healer, 5 sends a batch, clean data
- `cf8a40555f` heal-k8s: a flood of bad signatures is refused without verifying
- `ef747facb1` healer approvals: count only approvers who still may; cap pending per sender; text reasons
- `e306ebfb99` heal_probe: the SDKs' bounds on the link and the executor
- `7f38db9016` healer webhooks: per-webhook delivery slots and queue share; retries go last
- `a2e96e2487` healer OIDC: map by email only for an ASCII address, folding ASCII case only
- `364503d4e5` healer contract watch: rotate patients, isolate each, bound the round
- `050d972f1e` healer learning: reports wait for waiting treatments and say what they cut; conditional state changes
- `034fd13599` healer runtime config: refuse unknown kill switch and autonomy values; never echo ingest tokens
- `f9aa018165` heals CLI: approve shows the steps and asks before it sends anything
- `db97b07f3f` heals CLI: check the certificate's IP names for an IP URL; cap the answer as it streams
- `71e690cc04` heals CLI: cover the terminal question, the IP check's other verdicts and whole answers
- `1928aa3dc7` healer probe link: at most max_connections_per_peer TLS connections per certificate
- `7dbde51166` healer healing: an operator proposal whose query exits is not_recorded, not a crash
- `53cb005d4e` healer tests: restart the healing process without spending the supervisor's restart intensity
- `54e6dcea92` heals CLI tests: no always-true conditional in the confirm stub
- `e4fb9310a6` README: plaintext and tokenless dev flags, signal retention; CI runs the dev-script checks

**sdk-go**

- `cf2c85bd39` Run-17 audit fixes: undelivered results, bounded receive, fair flush, poison batches

**sdk-py**

- `012a24514b` Undelivered results roll back; replies, flushes, batches and signal data are bounded

**sdk-rs**

- `acc5f45e35` Undelivered results roll back here; bounded resends, receive size and refusal logs

### Run 18

**app**

- `936dcb1420` heal-k8s: give each namespace its own share of the drop warnings, and let them expire
- `6b8b7ad604` heal-k8s: give each patient its own signal budget
- `8c81cb338b` healer approvals: re-read the approver at the decision and after the kill-switch body
- `790187083b` probelink: bound the buffer and pending batches by bytes; heal-k8s cuts long data strings
- `e5bf66011f` healer approvals: a valid personal token passes an address bucket drained by others
- `0497d15a32` healer: a treatment stopped by the kill switch no longer turns it off at boot
- `47e4f4393e` heal-k8s: isolation checks a deployment's running pods and never opens a closed direction
- `25e2854498` heal-k8s: leave a step with an unknown outcome unanswered
- `6edfa42409` healer: bound the HTTP ingest and approvals API listeners' connections
- `b6806d94c6` heal-k8s: let a deployment or revision opt out of rollback_rollout
- `a71bb6f49e` healer probe link: a send gives up on a probe that doesn't read; the connection cap holds in total
- `c089edb77a` heal_probe: restart_child only touches the patient's own supervisors, and always restarts
- `7a0ac9c6de` healer contracts: agg :count and :increase no longer read an empty window as healthy
- `b4f913b430` heal_probe: an executor restart restarts the link, so its session ends with the nonce store
- `2e2bf2e41f` healer ingest: an OTLP or Alertmanager field of the wrong type is a 400, not a 500
- `d5b4ceb7af` healer: no query logs outside dev; production logs from :info
- `df7f396eb6` heal_probe: leave a step that overran its deadline unanswered
- `dcf72c3f82` healer ingest: a token's principal is its id or its hash, not its place in the list
- `0df4622d2f` heals CLI: approve shows the whole request before it asks, executor included
- `d68f3ff7c3` tools/dev: dev nodes read their cookie from ~/.erlang.cookie, never a flag
- `a0d6db2b2c` tools/dev: the playground healer's ingest gets a random token for each run
- `4c975d40c5` heals CLI: an answer that isn't 200 is refused past 4 MB while it arrives
- `2561f0efc7` playground: log a probe's session fields quoted, and read them back exactly
- `dc4e19ed66` polyglot-shop: orders runs without distributed Erlang
- `4ea9e1c867` heal_core: a signal name may not hold the digest's separator 0x1F
- `bd30d11caa` healer probe link: a sender's message overdraft is shared by its sessions
- `171810fff6` healer probe link: each patient of a multi-patient probe has its own signal share; rate-limited batches are retried
- `c08d90efdd` healer approvals: a request is charged to the sender the runbook acts on
- `4476f644a1` polyglot-shop: loopback by default, bounded reads, and no silent plaintext
- `ce183cc3c0` README: unanswered steps of unknown outcome, and the Go link's byte bounds
- `fc573ced1b` healer: treatment budget, proposal cap and freeze are per patient and executor
- `6e3b89aab6` heal_probe: cover restart_child's failure paths and an overrun rollback
- `50039bc55f` healer contract watch: each recent reporter's readings are also evaluated alone
- `34ce447d36` healer: credo cleanups for this round's fixes (aliases, nesting)
- `3eaeb0be44` healer OIDC: each issuer's keys are fetched in a task of their own, within one deadline
- `d80cf1dd47` healer webhooks: one patient's share of a webhook's queue; a newer event replaces a waiting one
- `d98e0e315e` healer learning: reports of untreated incidents within an hourly budget
- `2fa67518b9` healer retention: a flooding sender evicts its own signals; per-sender bound; old untreated incidents go
- `705e9e12c7` healer probe link: only connections that proved their key count toward a certificate's share
- `3c6b2c012d` healer runbooks: a symptom's namespace is matched, templated and never crossed
- `b584b2eeba` healer: credo cleanups (alias order, nesting)
- `3c89501040` tools/dev: the dev Postgres gets a random password, not a fixed public one
- `2b8b2c531d` README: start the dev Postgres through dev_db_up (its password is random now)
- `54ba4816f3` healer tests: name the ingest token by its id (principals no longer follow list order)
- `f417c11a5c` README: ingest principals and the token-N upgrade, shared collectors, per-patient signal shares and retry, per-executor freeze, retention per sender

**sdk-go**

- `0fb51c4799` A failed result send hands on the rest of the results taken with it
- `2579f47c06` A replayed signed step counts towards the limit on signature checks
- `8f6cd1cfd6` A step refused by Validate counts towards the per-minute limit
- `efc23d2df3` Log given-up batches after the link's lock is released
- `6ac16c42e1` A reconnect counts a send only for the oldest pending batch
- `b1bc5db82e` Backoff starts over after a session that got its Welcome
- `02f66fbe61` Signal data is cleaned before conversion: bad bytes and non-finite numbers
- `62c14c6cd2` A session with nothing from the healer for three heartbeats ends
- `219bdba489` Buffered signals and pending batches are kept encoded
- `aad4c0a22b` Undelivered steps a session ends with are rolled back newest first
- `dd90eebb78` A result sent but never confirmed is logged when its session ends
- `b413aa9650` A session's end refuses waiting steps before undelivered ones roll back
- `b635a43ee0` Buffer the batching test's signals before the link connects

**sdk-py**

- `0ffd7c84ad` Signal data: NaN and infinities go out as their JSON strings
- `c65a48d0f4` A rollback that never started keeps its undo, whatever stopped it
- `4006820fa4` A reconnect counts a send only for the oldest pending batch
- `3fb1ad13f0` A given-up batch is logged after the link's lock is released
- `f7169a5326` A healer silent for three heartbeat intervals ends the session
- `31d49dcaad` A result sent but never confirmed is logged when its session ends
- `c778da84c4` Buffered signals and pending batches are kept encoded
- `ef36a54a87` Undelivered steps a session leaves behind are rolled back newest first
- `fb30dfe840` Refusals after a valid signature count towards the verify limit
- `30deb513bc` Steps refused by validation count towards the rate limit
- `1a4908669d` A sync remedy that overran keeps its undo if it still completes

**sdk-rs**

- `f773f37014` Read the kill switch after the lock wait before a local rollback
- `f0d9882380` Call remedy closures inside the guarded task
- `1e6a3e6f69` Count verified replays towards the unverified-refusal gate
- `71fe9dfa7e` Count steps refused by validate against the rate limit
- `1fc217bee6` Keep the undo of an apply that completes after its deadline
- `0c7a1df095` Roll back a session's undelivered steps newest first
- `6b8e0fe018` Close the results channel before handing on a result that could not be sent
- `ab8fc8b33e` Start the reconnect backoff over after a session that got ready
- `6f34fde5e8` End a session whose healer has gone silent
- `2f9dc4cd2f` Sort undelivered rollbacks with sort_by_key (clippy)
- `3dc65986c4` Log results the healer had not confirmed when the session ends
- `7da7eac5ea` Log given-up batches after the link's lock is released
- `b03210d8d5` Charge a reconnect's resend only to the oldest pending batch
- `bc1da8b9fb` Hold buffered signals and pending batches encoded

### Run 19

**app**

- `e8cac0f48c` heal_probe: read the kill switch and the session again after the run's own validation, right before apply
- `b3afbae8bb` healer HTTP: answers sent before the body is read close the connection
- `e51b05297b` heal_probe: restart_child refuses supervisors with dynamic children and the id :undefined
- `f78ac55f93` healer approvals: the per-patient pending bound is kept per executor
- `7270be0b85` healer runbooks: a symptom's namespace comes from the runbook's senders' newest signal, whatever other senders flood
- `54db7e9ab1` heal_probe: bound a supervision_tree answer in all, and mark one cut short
- `f887391abc` heal_protocol: a key file that isn't JSON is reported by position, never with its contents
- `2f9ca89b32` healer probe link: a denied certificate fails the handshake; every stream takes its open token; a retired certificate's connections close
- `b2583ad91a` healer gate: the verdict counts only the readings of the runbook's senders and executor
- `1cbce48090` heals CLI: show invisible characters by code point instead of passing them through
- `6789e1c12d` healer approvals: an OIDC sign-in ends with its token, also for a late body
- `8ce20f7135` heal-k8s: a deployment's isolation is refused while a pod the policy can't isolate still runs
- `335f138b7e` healer probe link: a certificate's connections are counted again once proven; the newest past its share close
- `4e870e30bb` healer approvals: OIDC approvers and signed callbacks get past a flooded address
- `09782b9e53` healer gate: the flapping budget and an incident's cooldown are per executor
- `b95f071079` healer approvals: a refused final approval is logged once per request, approver and reason
- `f8905df098` healer learning: the budget for untreated incidents' reports is each patient's own, under a total; an operator's report is outside it
- `f4a2a4f2af` healer learning: the start-up sweep writes every treated incident's report first, in batches
- `364e8f50c6` healer learning: a report reads approvals and the verdict from their own entries, and says when its intent list is cut
- `b1fdba510e` healer: a learned runbook's state is read again before its proposal is recorded
- `81fe1ea9e5` healer probe link: stalled TLS handshakes end after handshake_timeout_ms; one address has a few unfinished at once
- `1a6050486c` healer HTTP: connections per address at accept, a deadline for each request, bounded keep-alive
- `ba4d3b3165` healer executor: a containment step (isolate_workload) is kept whatever the verdict after the settle window
- `770bf418d2` healer ingest: a bucket per patient below a shared sender's, max_signals after the filter
- `d4988e8b73` healer contract watch: a sender alone with no readings of a rule's vital is no breach
- `000db566a4` healer webhooks: a sender's share of a webhook's queue, over all its patients
- `bbb35b5d81` healer probe link: a sender's unfinished messages are bounded: fewer streams, smaller messages, a deadline
- `ca5596c92d` healer contract watch: each sender set gets its share of the patient's deadline
- `9b254a12ef` healer contracts: a reading's fields are fetched only in a shape and size the engine can use
- `b366e05bbe` healer ingest: an OTLP record past a limit is left out, not the whole export
- `cae3f410b5` healer repo: the TLS check decides on the options Ecto will connect with
- `2025c3b66f` healer: credo cleanups for this round's fixes (helpers for nesting and complexity)
- `d434438472` healer: credo cleanups for this round's HTTP fixes (aliases), steadier watchdog tests
- `7aeaa82d19` README: this round's fixes (per-executor gate budgets and approvals, containment kept, runbook senders' namespace, untreated report budget, probe link and HTTP listener limits, ingest shares and trimming, heal-k8s deployment isolation)

**sdk-go**

- `ba112d9426` Hand on a lost session's results together, after its running steps
- `4f26db4d34` Send an out-of-range Signal.At as the time of reporting
- `31ed7950f7` Drop signal data surely too large before converting it
- `60356fe660` Count framing in a batch's size limit
- `43255e0098` Never let the executor's clock move back past a forgotten nonce

**sdk-py**

- `7506307e44` Drop signal data surely too large before converting it
- `1a155ff797` Decode pending batches one at a time as they go out
- `6d99a468a4` Hand on a lost session's results together, after its running steps
- `e7e526ff86` Count framing in a batch's size limit
- `e9aa648426` Never let the executor's clock move back past a forgotten nonce
- `bb1daa41a9` A rate limit of 0 refuses every step instead of allowing six a minute
- `26c4d921cd` Send a signal time a Timestamp can't hold as the time of reporting

**sdk-rs**

- `704a4a89aa` A rate limit of 0 refuses every step instead of allowing one a minute
- `ff6f287050` Count framing in a batch's size limit
- `5b7fee8978` Decode pending batches one at a time as they go out
- `3e46655cf2` Hand on a lost session's results together, after its running steps
- `1f7129d72b` Never let the executor's clock move back past a forgotten nonce
- `da56f4d8c2` Drop signal data surely too large before converting it
- `bb4fd1ef12` Send an out-of-range signal time as the time of reporting
- `920b6bf11b` Pin setup-protoc to the commit of v3.0.0, not its tag object

### Run 20

**app**

- `c2a36c4e87` healer repo: with no host configured, PGHOST is checked and pinned, a Unix socket counts as local
- `a567f5e380` healer executor: a rollback never lifts a containment step (a later step failed, the kill switch, a late APPLIED)
- `390120f4e1` healer approvals API: every limit and the lockout count an IPv6 client by its /64
- `f5b3141b8e` healer healing: a treatment waiting for people holds its incident only for its own executor; the next free runbook is considered
- `aa8ea92ae3` heal_protocol wire check: what skip mode keeps grows with the fields left out, not the fields kept
- `2cc39f1e72` healer approvals API: past an address's limit a bearer is proven before it spends a named bucket; subjects are text; lookups bounded
- `1ad28b4966` healer intent log: the kill switch restored at boot is the newest only if the chain after it holds (and reaches a configured anchor)
- `b04f0ce5be` healer probe link: a certificate's share counts each finished handshake; a stalled handshake gives way to a new one on its address, IPv6 prefix configurable
- `18d89bbf27` healer scribe: untreated reports take a sender's share first (bounded keys), then the patient's and the total
- `b0f0a37b79` heal_probe link: a healer message is refused at a prefix over 64 KiB and must be complete within 5 s
- `867947e8c9` healer approvals: the last revocation is kept: older OIDC tokens and approvals stay void after save or relink
- `cc889e3432` healer approvals: an approver who approved may still deny, and the denial ends the request
- `2a2943d58a` healer probe link: requests the adapter can't serve are refused at a gate, unlogged and charged a stream-open token; only plain gRPC framing is served
- `dd39e06491` heal_probe queries: a supervisor past 1000 children is answered with counts, one supervision_tree at a time
- `7bee9164f2` healer approvals: a person's proposal has its own per-patient room for pending requests; the total bound counts all
- `60b27a3fc2` healer HTTP listeners: IPv6 counted by /56 and /48 too, the total 32 addresses' shares
- `2a1a22a220` healer contract watch: a rule's senders (default the patient's own probe) are evaluated as a set of their own, so another principal can't fill the window they left empty
- `fda3d18a16` heal_probe signals: control characters in a child or supervisor name are replaced; a signal that can't be made is counted as dropped
- `f3d780e7b6` healer ingest: the OTLP totals are shared between resources, and a string that isn't UTF-8 leaves out its record only
- `268c26a133` healer ingest: a patient names a bucket only once it is a name Triage stores, and bucket keys are bounded in bytes
- `8ff6301ffd` healer approvals: a pending request is checked against its runbook as filled for the treatment's own namespace
- `c9eaeee52a` heal_probe: a step refused unverified (rate limited) is remembered for the session, so it never runs later
- `280bcbd42b` healer retention: each bound is pruned on its own, with a longer query timeout and an index for the per-sender bound
- `62c70ddb88` healer triage: a capped sender reaches its open overflow incident without the open lock
- `3547cec991` healer triage: credo cleanup (the locked open in its own function)
- `93cc64b842` probelink, heal-k8s treat: a step refused unverified never runs later in its session; past 1200 healer messages a minute the session ends; refusal logs bounded
- `2c71b0195f` heal_probe restart_child: a failed start is tried once more; a child left down is a partial change, not answered as a failure
- `c617bb9e5d` heals CLI: runs of spaces are shown as their length; a peer's free text is quoted and cut short
- `c2b50a518a` heal-k8s watch: the global owner-lookup budget holds every configured patient's share, so flooding patients leave the others theirs
- `c6045c8ef7` README: this round's fixes (approvals proven before their bucket, revocation time kept, deny after approve, containment never rolled back, contract senders, intent log checked at start, ingest shares and UTF-8, listener prefixes, probe link gate, probe receive limits, refused steps remembered)
- `81a096196c` Listener test: leave a loaded machine room before the request deadline

**sdk-go**

- `53e30f8455` Keep the executor's windows on the monotonic clock, not a wall ratchet
- `9723a846d1` Bound healer messages per minute and read only a refused step's label
- `b718b6842c` Charge maps, []byte values and the signal's names to the size budget first
- `4c151c47f8` Back off after sessions cut at Welcome and resend only the oldest batch
- `38021b4eb3` Don't roll back an undelivered step under a later apply
- `43da2c01e5` Add ClientTLSWithCRL to refuse a revoked healer certificate

**sdk-py**

- `d69985ea83` Keep the executor's state on the monotonic clock, not a wall-clock ratchet
- `285d0b714b` Bound the healer's messages a minute and never parse an unverified step's params
- `56a158dac5` Charge a signal's kind, source and subject to its budget, and cut text first
- `b507241a40` After a reconnect send the oldest batch alone, and back off unless a session held
- `e342f1cdd8` Never roll back an undelivered step over a newer apply
- `c411a39435` Refuse a revoked healer certificate when given a CRL

**sdk-rs**

- `a187391cb5` Keep no wall time in the executor, so a clock step can't lock it out
- `d8778fb629` Bound the healer's messages, and label refusals without decoding
- `3b9f5e17e5` Count kind, source and subject towards a signal's size first
- `f8cc16775f` Resend only the oldest batch after a reconnect, and back off until stable
- `faeebffdb9` Never roll back an undelivered step over a newer apply
- `0ffcd0dce2` Check the healer's certificate against a CRL, read at every handshake

### Run 21

**app**

- `72b11412aa` heal-k8s treat: a spent nonce is kept a minute past its step's last fresh instant, so another patient's prune can't re-admit a replay judged fresh just before
- `4575513796` heal-k8s rollback_rollout: a paused deployment, one its controller hasn't synced, or a template not the current ReplicaSet's is refused, so a pending change is never overwritten
- `c16ed18b73` Probe link gate: a grpc-timeout the adapter can't read is refused before it, unlogged, with its stream-open token
- `e339fab1ab` heal_probe inbound: an oversized length prefix already in grpc's buffer when the watch begins stops the stream, as one that arrives later does
- `eb430275e9` healer incident: every incident process arms its quiet timer at start; a failed close is retried (three attempts) and never crashes; a crashed process is not restarted, so it can't end the shared supervisor
- `df5b404a6d` heal_probe inbound: more than 8 headers, trailers and errors (interim responses) on the stream stop it as a misbehaving peer
- `a58fd23e42` healer approvals: a relayed approval counts only while the approver still lists its webhook in relays and the webhook channel is on
- `7737f12ed1` heal-k8s watch: only the patients' namespaces are listed and watched, each with its own informers, caching only the fields detect reads; the watch role is bound per namespace
- `18c28a13c6` Probe link session: a step's result and a query's answer go on once, rebuilt small and copied, never the decoded message
- `c240a64920` healer approvals: a channel not in channels takes no answers (webhook callbacks refused as unknown_webhook, API answers as channel_off)
- `903cdc7795` heal-k8s README, polyglot-shop README: the watch covers only the patients' namespaces, bound per namespace; rollback_rollout refuses a change not rolled out yet
- `c14c35541e` Probe link transport: unfinished TLS handshakes are bounded per IPv6 /56 and /48 and in all, the oldest giving way
- `96340811a9` heal_probe link: only a Welcome or a Refusal is taken before the Welcome; results finished while disconnected share the refusal log limit; only a session that lasted a minute resets the backoff
- `f3abe6655a` healer approvals: an OIDC token counts as issued after a revocation only past the clock skew validation allows
- `1c2cf183a6` healer triage: a signal's time before 1970 (or not a date-time), or a kind or severity outside the protocol, is rejected before the open lock; times are kept as UTC, so an incident's opening insert never fails on what a sender chose
- `25c9bbbe4d` heal_probe: the collector's buffer and the link's unacknowledged batches are bounded by encoded bytes too (4 MiB and 8 MiB, as in the Go link)
- `10f3f43b70` healer triage: a sender's incident cap is shared fairly between its patients: at the cap a patient below its share (cap / patients holding) still opens incidents, up to twice the cap, so the largest holders overflow first
- `e7d111b89c` healer migrations: approvers revoked before revoked_at existed are revoked again from the intent log; legacy approvals without a credential stop counting on pending requests
- `4e6a472ef8` healer learning: advice queries only past incidents with a treatment, so newer untreated ones can't hide the last treated one
- `0e700af51e` heal_protocol wire check, healer OTLP: a field the decoder refuses (wrong wire type, bad field number, packed run cut short) leaves out its record or span, not the whole export
- `a46bf3fce0` healer OTLP limits: the protobuf totals are shared by patient, then between that patient's resources, so many resources from one app don't cut the others' share
- `8edb5c7e06` healer OTLP: a resource that names heals.patient or service.name more than once is skipped and counted, JSON or protobuf, so no copy of either decides the patient
- `4be25d5a33` healer OTLP ingest: JSON only from a token for one patient (or tokenless loopback), 415 otherwise, so one app's record can't refuse a shared collector's whole export
- `725c7385ca` healer ingest tokens: one token value configured twice (under two ids, or as the short form and an entry) is refused at startup
- `bc87e49de2` healer runbooks: params are filled in one pass over the runbook's own text (inserted values never filled again); a plan whose filled params pass the 4096-byte step bound is refused; an overlong namespace names nothing
- `0c1d1d6810` heal_protocol wire check: an invalid field number is checked before the field is walked (credo nesting)
- `c2e8cb56ca` Probe link gate: every stream takes its open token there; one past the rate is refused and its connection closed, at most 16 streams a connection
- `e34b1e51df` dev healer.sh: its ingest token reports for payments only, so ingest-demo's OTLP JSON is still taken
- `d86cc42b27` healer: caps shared by sub-parties follow one fair-share rule past the cap (approval queue per principal and patient, webhook queue per principal and patient, proposals per patient and executor), up to twice the cap
- `191dfc263a` heals CLI: what an approval binds is never approved cut short; --full shows it uncut
- `5baacd55fa` healer session test: a multi-patient probe's cap counts a third patient's fair share
- `268cda5519` healer approvals: credo cleanup (Channel and OIDC aliased)
- `ce2fbfcced` mtls test: a stalled handshake past the address's share closes the first one the listener accepted, whichever socket that is
- `e250f9c79e` healer triage: the per-sender incident cap uses Healer.FairShare, the one fair-share rule of the approval, webhook and proposal caps
- `19e036f051` README: this round's fixes (OTLP JSON from one-patient tokens, shares by patient, repeated identity attributes, decoder-refused fields, token values unique; probe link grpc-timeout, stream-open close, handshake prefixes and total, rebuilt results; fair shares of the incident, approval, webhook and proposal caps; signal times; incident close retries; one-pass runbook fill; OIDC skew, relays, channels, legacy repair, advice; BEAM probe before-Welcome, byte bounds, interim headers; CLI --full)
- `2de4a03d3a` heal_protocol wire check tests: unpacked repeated scalars and bytes, their wrong wire types, and shares over a body that isn't protobuf (coverage back over the threshold)
- `cf10c04e71` OTLP protobuf test: each test starts with a full log budget, so lines it asserts aren't dropped after earlier tests' warnings

**sdk-go**

- `e2e6c6733f` End each link session after at most an hour so the healer's certificate is checked again
- `a603701752` Drop the oldest signal of the busiest fingerprint when the buffer is full
- `62c5b51891` Bound the heartbeat interval a healer's Welcome sets to 60 s
- `25f589f3b7` Count the healer's messages per minute across sessions
- `bca187141f` Start the backoff over only after a session stayed up MaxBackoff
- `638a0c7bdf` Don't roll back a late remedy over a step applied while it overran
- `57b86afd3d` Read at most 32 fields of an unverified payload to label its refusal
- `0aa2910042` Never resume a TLS session on the link

**sdk-py**

- `5e5267e419` Start the reconnect backoff over only after a session up max_backoff
- `0916e928ae` Count the healer's messages and HTTP/2 frames per minute across sessions
- `bc87bba652` Bound the healer's heartbeat interval and drop a session's connection
- `ebb77fb722` End a session after an hour so the healer's certificate is checked again
- `ca892cde1e` Don't roll back a late overrun over a step applied after it started
- `d38e19d33f` Read at most 32 fields of an unverified step to label its refusal
- `c91e55307e` When the buffer is full, drop from the fingerprint with the most signals
- `da795ab76a` End an aged session at the latest a tenth of its age later

**sdk-rs**

- `8fdfe47f4c` Replace NUL in a failed step's detail, as in signals
- `e1009436ce` Read at most 32 fields of an unverified step to label its refusal
- `8121f3f82e` Take the heartbeat interval from Welcome as at most 60 s
- `e4ddd87b6d` Never resume a TLS session, so every reconnect checks the CRL
- `094a71ffff` Count the healer's messages per minute across sessions
- `328f571178` Don't roll back a late apply over a newer one
- `d5e37155f4` Drop from the noisiest fingerprint when the signal buffer is full
- `824c2bc919` End each link session after at most an hour
- `87f9d1d905` Document the reconnect backoff rule in the README
- `76cb17e0dd` End a session past its age after a grace, whatever is in flight

### Run 22

**app**

- `f57116d395` heal-k8s isolate_workload: the applied result and the remedy's description say connections established before the policy may survive, depending on the network plugin
- `ce1c23cd08` healer approvals: a proposal or request is charged to an allowed sender of the incident that still has room, the opener first; refused only when none has
- `952e334096` heal_probe: a remedy that raises, exits or dies once applying is unknown, not failed
- `6749770678` heal_probe: Vitals drops a measurement beyond 1e15 instead of crashing the reporter
- `9c65af6d8b` heal-k8s watch: the pod and owner caches keep a digest of each container's image, command and args, bounded labels, selectors and controller reference only; refused pods are cut to a stub; expired owner answers go on every insert
- `d39b51d5b3` runbooks: refuse a contract runbook that names a namespace, at start and when matched
- `33b0d21767` retention: bound closed untreated incidents per patient and in total, oldest first; index incidents by patient and first seen
- `3186d4b8f3` intent log: fixed key in tests only; dev scripts make a random per-checkout key, and the healer refuses the published one outside tests
- `f906493c05` approvals list: each patient's requests in turn, with the total and whether the list was cut; heals approvals says how many it shows
- `ee766022b6` executor: an applied step keeps the probe's capped detail, in the treatment, the intent log and the incident report
- `89b63ffb6f` approvals API: approvers' and webhooks' buckets in a table of their own, so names ingest senders invent can't push them out
- `0efb4c1bf8` heal_protocol wire check: an enum value negative as an int32 (single, unpacked or packed) is a local fault, so only its record is left out of an OTLP export instead of the decoder refusing the whole
- `319accef8a` healer ingest: an Alertmanager notification from a token for several patients holds one patient's alerts (route grouped by heals_patient), and refused notifications and over-size OTLP bodies are logged with their sender within its log budget
- `8e1e2a88e9` healer config: plaintext probe link and tokenless ingest are on by default in test only; dev needs HEALS_INSECURE_LOOPBACK=1 / HEALS_INGEST_INSECURE_LOOPBACK=1, which healer.sh and ask.sh set
- `a304d561dd` probe link: the Welcome's max_batch_size is at most the sender's signal burst (and its patient burst for a multi-patient probe), so a resent batch's tail past the burst is no longer never accepted
- `7e98013d38` probe link: a peer may have at most max_incomplete_per_peer (default 16) streams found inside a message at a check; a stream found past it is closed at that check, so one certificate's streams can't hold their incomplete messages together
- `41091ac7ca` probe link and ingest TLS: listeners set log_level :error, so OTP writes no line for each failed handshake an unauthenticated client causes
- `9e5eb54040` probe link: a HEALS_DENY_IDS entry that names no identity this healer accepts (another trust domain, or a path other than /patient/<name> or /probe/<id>) stops the healer instead of revoking nothing
- `f3d39c4544` approvals API: whether a token past its address's limit names an active credential is read from an in-memory set of active token ids, not a lookup bucket made-up ids drain; OIDC issuers' keys are read at start and when none is held
- `94c45ea97d` approvals API: OIDC tokens past the address's limit get a signature check only while failed checks have room, per address and in all; approvers who signed in are charged per identity, and a token already proved isn't checked again
- `217f589e3f` approvals webhooks: a callback counts only if signed after the approver's last revocation (by more than the callback skew), also when decided later
- `3edb91544c` approvals: an API approval with no credential (recorded by an older healer) no longer counts; OIDC by email records "email"
- `2634cab369` approvers: revoking an id that doesn't exist is refused (not_found), and logs nothing
- `538cdd6e07` approvals migration: not_before from the last revoke or disable in the intent log, also for approvers and OIDC links restored before the upgrade
- `61cc902a41` README: round 22 fixes (Alertmanager one patient per notification from a multi-patient token, refused and over-size bodies logged, negative enum values left out; dev opt-ins for plaintext link, tokenless ingest and the intent log key; Welcome batch within the burst, incomplete messages per peer, quiet failed handshakes, deny list entries that can match; closed-incident count bounds; contract runbooks without a namespace; approvals: active token ids, failed OIDC proofs, own throttle table, relays after revocation, API approvals without a credential, unknown revoke, list total, charge with room, not_before repair; applied-step detail, BEAM unknown outcomes, vitals bound; heal-k8s cache bounds and isolation note)
- `0f4d4ca058` healer approvals test: a token another node makes active is found by a miss after the reload interval (coverage back over the threshold)
- `2f2f993078` healer: Alertmanager refusal test for an unlabelled alert and a body that isn't JSON; known?/2 and unmatchable_deny_ids/2 lose defaults no caller uses (coverage back over the threshold)
- `29a6e065cc` Healing test: wait for the second treatment to leave void before reading its state

**sdk-go**

- `9ef57b8ba2` When the buffer is full, drop from the kind and source with the most signals first
- `df41843001` End a session a tenth past its age even inside a long send
- `dee710f9f8` Send no new batch while MaxPending batches wait for an ack
- `5505976fde` Don't roll back an undelivered step under a newer one that may still land or stays

**sdk-py**

- `30f0dc45fd` When the buffer is full, drop from the kind and source with the most signals first
- `52e435052b` Count the healer's HTTP/2 frames by their headers, not only by h2 events
- `61c39c30cf` Count the healer's frames from the moment the connection is made
- `08ef4c0a01` Send no new batch while max_pending batches wait for an ack
- `c9981b9839` Refuse a step whose expiry plus the clock skew passes the largest datetime
- `15a151e5be` Don't roll back an undelivered step under a newer one that may still land or stays

**sdk-rs**

- `bc1350d82a` Refuse a step whose expiry plus the clock skew passes the largest time
- `b02154e3e3` Bound a session by its age and grace from its Welcome, whatever it awaits
- `2ba47e7aff` Don't roll back an undelivered step under a newer apply that overran
- `5b2fb2684c` Stop rolling back undelivered steps once a newer one of them stays
- `a4e9d4a501` When the buffer is full, drop from the kind and source with the most signals first
- `c58661254b` Send no new batch while max_pending batches wait for an ack

### Run 23

**app**

- `4908d87d46` heal-k8s watch: the pod cache holds at most --max-pods pods (default 1000) per patient and namespace, and per namespace for unconfigured patients; a pod past its share is not cached, its first refusal per share is logged
- `bd8cb0ac04` heal-k8s isolate_workload: --networkpolicy-ends-established says the network plugin ends established connections; an applied isolation then says new and established connections are cut, and warns only without it
- `ea08ca0eb0` dev certs.sh: umask 077, so the dev CA key and every other key are created owner-only (the CA key had no chmod)
- `48f9526457` Throttle: known?/2 normalises its key like take/5, so approvers whose issuer|subject is over 255 bytes are recognised as signed in and keep their own proof bucket
- `21ab2acd3d` contract watch: a patient whose breach signal fails (a name Signal.new refuses) is skipped and the cursor moves past it, so it no longer aborts every round for all patients
- `fd91e629c6` heal_probe collector: each fingerprint adds at most 10 signals a second and a full buffer sheds the most frequent fingerprint first, so a crash or telemetry flood of one problem can't push out the patient's other signals
- `260b391417` contract watch: besides the 8 newest senders, 8 more of a patient's senders are evaluated alone in turn each round, so many senders' newer healthy readings can't hide an older sender's breach for good
- `4d37b613ee` heal_probe vitals: an event's error function runs before the counters and an exit or throw is caught, so it no longer detaches the vital for good or counts a failed check as a success
- `075080a3b9` health: vital readings' size guard measures the text form, not jsonb's packed numerics, so short numbers such as 1e308 that print as hundreds of digits are no reading and the 4 KiB bound holds
- `6137441e2d` approvals API: failed OIDC proofs are charged per claimed identity and address, and past the proof buckets a valid token is still checked a few at a time, so forged tokens can't lock approvers out of deny and the kill switch
- `3accec63d1` HTTP listener doc: behind a proxy or tunnel all clients share one address's connections, so the proxy must limit connections per client and buffer requests
- `60b1744024` heal_probe link: a disconnect clears the incomplete-message tracker, the check needs a live connection, and the link keeps one tagged reconnect timer that a retry replaces, so a peer can't start a second reconnect chain past the backoff
- `a0d65116fa` learning library: a cache load that overlaps a retire or demotion is never read (generation counter), and commit's last check reads a learned runbook's state from the database, so a withdrawn runbook can't run without approval from a stale cache
- `1570454495` heal_probe queries: supervision_tree cuts child ids by bytes and bounds the whole answer at about 128 KiB (marked truncated), so a tree of ids heavy with combining marks can't pass the healer's message limit
- `9a393e41ef` heal-k8s link: each patient's signal budget is min(20/s, 200/s over the patients) with its burst scaled the same way, so more than ten flooding patients can't use up the healer's budget for the operator's other patients
- `c48c7fc5ab` heal-k8s rollback_rollout: a rollback or its undo never puts back a template without the patient label the current pods carry or on the host network, so it can't take an isolated deployment's pods out of its isolation policy
- `259a0c177d` healing: a treatment run by the patient's own app no longer holds off another executor's (evaluate, commit, operator proposals, approval recheck), so a compromised app can't delay its own isolation or rollback by answering slowly
- `676d0c9bce` healer ingest: an Alertmanager notification is split by each alert's heals_patient: each alert is checked and decoded on its own, refused for a patient the token may not name, and the alerts kept share their values by patient (FairShare); the content type is checked before the body is read, which is marked read only once it is all in
- `1ce249f51e` approvals: a relayed approval counts only while its webhook is still loaded, with a callback secret and patients that cover the request's patient
- `8c89b4d043` approvals migration: an OIDC link moved to another approver gets not_before from its earlier approver's revoke or disable while it held the link
- `2f261deb6b` heal_probe Clean and healer Triage: list and map cut at 65 entries, so a histogram with the permitted 64 bounds keeps its last bucket and percentile rules see tail latency
- `1ebc0895d2` heal_protocol WireCheck: shared walks stop at 4 times the totals, note needs as counts per group and skip empty slices, so a few KB of gzip can't make the healer build millions of heap entries
- `2ae06345b3` healer probe link: stream log lines are charged per peer (certificate, else address) with a cap on all peers behind it, and dropped lines are counted, so one probe can't hide other patients' refusals and closures
- `3346008107` healer shares per sender: closed-incident bounds level by the incident's opener (stored now) and spare incidents with another sender's signals, and proposals are capped per charged principal across patients (proposals_per_principal), so one sender can't evict others' evidence or make up patient names for proposal room
- `074649dabf` contract watch and learning library tests: a patient whose evaluation fails is skipped and logged, and a runbook state the database can't give is none; reporters take no special case for a patient without rules (coverage back over the threshold)
- `eb22ca294a` README: round 23 fixes (proxy duty for shared connections; 65 entries per list; closed-incident bounds by opener; OIDC proofs per identity and address with checks a few at a time; proposals per principal; patient-run treatments do not hold off other executors; learned runbook state from the database; contract watch rotation, skipped patients and vital text bounds; stream log budgets per peer; WireCheck share ceiling; BEAM probe fingerprint limit, vitals error functions, one reconnect timer, supervision_tree bytes; heal-k8s budgets by patient count and isolable rollbacks)
- `3c38d52e6f` healer ingest: Alertmanager alerts left out past a patient's share are logged per patient only for a token that lists its patients; a token for any patient gets one line per notification
- `e5710d6ad0` runbooks: a database contract runbook that names a namespace is refused when stored (promote, and a constraint on rows not retired); one stored before stops the healer at start, naming it, until it is retired
- `75b13d72ea` dev scripts: healer.sh and ask.sh find a heals_dev database whose intent log was chained with the old published key, and drop and make it again with a one-line notice
- `3da8598518` approvals API: an OIDC token past its address's limit that claims an identity an active OIDC link names gets that identity's own proof bucket, also before its first sign-in since the start (ActiveTokens holds the linked subjects)
- `ce50e8695b` README: shared Alertmanager split by heals_patient (no group_by needed), stored contract runbooks refused, OIDC linked approvers' proof buckets, isolation setting, dev database with the old intent-log key
- `d217060c71` healer ingest: Alertmanager left-out lines in a helper of their own (credo)
- `91a2d3a3e9` healer ingest: one Alertmanager alert may hold up to the notification's 50,000-value share; split tests for the walker, refusals and the shared part past 1000 names
- `3ae3fd91ff` mtls test: the stalled handshake closed at once is the oldest the healer accepted, whichever connect that was

**sdk-go**

- `a759f18570` Count overruns and healer rollbacks as changes before a local rollback
- `af165bbdee` Bound the healer's headers and ignore DNS service config

**sdk-py**

- `50b00a3016` Bound SETTINGS frames before h2 parses them; abort transports grpclib closed
- `4abfb6bc52` Count overruns and healer rollbacks as changes before a local rollback

**sdk-rs**

- `28aa0b86b3` Hand on a result cut off mid-send; send backlogs a batch per turn
- `7f94629568` Count overruns and healer rollbacks as changes before a local rollback
- `ff7e83f484` Don't convert a signal time 2^63 s or more before the epoch
- `d4e6766d7b` Shut a session's sockets down when it ends

### Run 24

**app**

- `29760a4860` HTTP listeners: trusted_proxies, so clients behind a proxy each count under their own address
- `635e8f12fb` learning report: a peer's pipes and backslashes become look-alikes (¦, ⧵), so no renderer's escape rules can end a table cell or code span early
- `c26cd24eb6` heal-k8s: rollback_rollout and its undo refuse a deployment isolated now, so a template put back can't reopen an isolation through another policy
- `2d7289446a` heal_probe signals: no pid, ref or port in a crash name, and text ids always quoted, so neither unnamed supervisors nor user text make new or borrowed sources
- `400aea1e6a` heal-k8s watch: every string a slim object keeps is bounded (status image 512 bytes, reasons, phase and condition status 128, status names 253, revision only as up to 20 decimal digits, one condition kept), so the cache bounds hold whatever the object's size
- `ace560caac` heal-k8s watch: deployments are cached under the same per-share cap as pods (--max-deployments, default 100; unlabelled ones never cached), and every list is paged 10 objects at a time from etcd with each page capped and slimmed before the next
- `b43874c8d9` probe link: a peer's incomplete messages are counted from the moment a message's length prefix arrives to its last byte, and a stream past max_incomplete_per_peer is refused then, however the peer times them
- `2ad4a846c4` TLS listeners: new handshakes take a token per address and per listener before they start (probe link, approvals API, HTTP ingest), so a flood of ClientHellos can't make the healer do key exchanges at its connection rate
- `943dd199e5` approvals: an answer reads a learned runbook's state from the database, so one retired from another process voids its request at once, not after the runbook cache's cache_ms
- `bd1a05c5b1` approvals OIDC: an ID token with audiences beside client_id needs azp naming it (without azp, client_id is its only audience), and one carrying an access token's scp, appid or cid is refused
- `2f45da8087` approvals API: personal-token key derivations run a few at once for all addresses (token_checks_at_once), and a token already proven spends its credential's bucket before deriving, so one token from many addresses can't keep the healer's cores busy
- `de672233f7` heal_probe queries: supervision_tree lists children only when the largest of specs, active and supervisors + workers is within the limit, so a :simple_one_for_one supervisor's are never listed past it (run 24 #15)
- `772a48fa7b` heal_probe collector: a supervisor (kind and subject) adds a bounded number of fingerprints, then folds under heals.folded; a full buffer sheds from the group holding most; each telemetry rule is its own subject (run 24 #14, #17)
- `c97bf65b64` heal_probe collector: the group's eviction pick in a helper of its own (credo)
- `4bea9587c6` tls test: a probe with the healer verify_fun refuses a healer chain from another CA (unknown_ca), even when it carries the healer identity
- `81629fb8bd` OTLP shares: one patient far past the totals is levelled, not a refusal of the shared export
- `32632865bf` retention: a shared sender's bounds are levelled between its patients
- `c727c65760` README: run 24 changes (shared OTLP levelled not refused, incomplete messages counted at the prefix, handshake rates, retention levelled per patient, probe crash names and fingerprint groups, heal-k8s deployment cap, paged lists and isolated-rollback refusal)
- `2a26e60757` playground: load tools/dev/env.sh for the dev database password and intent-log key

**sdk-go**

- `17d1210a6e` Close run 24: uncounted answering acks, fair resends, intermediate CRLs, stopped applies

**sdk-py**

- `8f777c2a66` Close run 24: per-read frame charge, uncounted answering acks, intermediate CRLs, cancelled applies

**sdk-rs**

- `fdf537b6da` Close run 24: revoked intermediates, aborted overruns, uncounted answering acks
