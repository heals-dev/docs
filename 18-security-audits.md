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
| 2 | 11 Dec 2026 | app `54c8fc7`, sdk-go `c655464`, sdk-py `7066151`, sdk-rs `9a09d38` | in progress |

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

### Not changed

Facts the audit could not decide from the code, for the operator: the
deployed proxy in front of HTTP ingest, the database's own roles (the intent
log is append-only by trigger, and an owner role can still drop a trigger),
and where the intent log's head is anchored outside Postgres.
