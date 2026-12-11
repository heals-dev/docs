# 20 — The polyglot playground

A small shop in four languages on a local kind cluster, which heals itself
while you watch. It is the end-to-end demo for design partners: break a
service, see the incident open, the treatment run, and the fix verified and
kept. Code: `examples/polyglot-shop` and `tools/dev/playground.sh` in
heals-dev/app. How it was run and what it printed:
[17-testing.md](17-testing.md).

## What's in it

| Service | Language | Probe | Fault | Heal |
|---|---|---|---|---|
| `checkout` | Go | `heals-dev/sdk-go` | `gateway`: the payment gateway goes down, every charge fails | `open_circuit`: charges go to a fallback queue |
| `checkout` | Go | heal-k8s | `bad_deploy`: a new revision panics 3 s after start | `rollback_rollout` to the previous revision |
| `payments` | Python | `heals-dev/sdk-py` | `poison`: a message the consumer can't decode blocks the queue | `quarantine_message`: to the dead-letter list |
| `notifications` | Rust | `heals-dev/sdk-rs` | `bad_config`: a config push names a relay that doesn't exist | `revert_config`: the last known-good config |
| `orders` | Elixir | BEAM probe | `crash_loop`: a poison order; the worker crashes until its supervisor gives up | `quarantine_message`, then `restart_child` of the orders subtree |

The roadmap ([06](06-roadmap.md), Phase 2) had notifications in TypeScript.
There is no TypeScript SDK yet, so notifications is Rust.

`orders` is patient zero: its order pipeline (`patients/patient_zero`), run
under the patient name `orders` with the BEAM probe over mutual TLS and a
small HTTP fault switch.

Each service is a few hundred lines at most, has background traffic,
reports every failure as a signal, registers its remedies with the probe,
and has an HTTP fault switch (`POST /fault/<name>`, `POST /fault/clear`,
`GET /status`). The bad deploy is a real new revision of the Deployment.

## How to run it

Docker Desktop, kind, kubectl, openssl, rsync, and mise with the app's Erlang
and Elixir. The SDK repositories sit next to the app (`../sdk-go`,
`../sdk-py`, `../sdk-rs`) or are named with `HEALS_SDK_DIR`.

```sh
tools/dev/playground.sh up                # several minutes the first time (Rust, Elixir images); under a minute after
tools/dev/playground.sh fault gateway     # or poison, bad_config, crash_loop, bad_deploy
tools/dev/playground.sh watch             # every incident and treatment event, live
tools/dev/playground.sh status            # pods, probe sessions, each service's /status
tools/dev/playground.sh fault clear       # every fault switch off
tools/dev/playground.sh down              # delete the cluster, stop the healer
```

`up` is idempotent: it reuses the certificates, the healer, the cluster and
unchanged images. It ends when every service's probe has linked to the healer
over mutual TLS, and prints a TLS check of the healer (below). `fault`
injects the fault, then prints the incident and every intent-log entry of
the treatment until it is kept or rolled back. `down` deletes the cluster and
the images and stops the healer; the `heals_playground` database is kept for
inspection.

## How it is put together

- **The healer runs on your machine**, as in the other dev demos
  (`mix run` in `apps/healer`), on 127.0.0.1:17443, with its own database
  (`heals_playground`) in the dev Postgres. Pods reach it as
  `host.docker.internal`, which Docker Desktop forwards to the machine's
  loopback. The healer is started with mutual TLS only, so it serves no
  plaintext at all; this matters here, because the pods' connections arrive
  from loopback.
- **Mutual TLS everywhere.** `tools/dev/certs.sh` makes the dev CA and one
  certificate per patient (`spiffe://heals.dev/patient/<name>`) and one for
  heal-k8s (`spiffe://heals.dev/probe/k8s`). The playground issues the
  healer one more certificate from the same CA that also names
  `host.docker.internal`. Every probe checks the CA, the host name and the
  healer's URI SAN, and offers only ML-KEM-1024 key exchange (TLS 1.3).
- **One namespace per patient** (`shop-checkout`, `shop-payments`,
  `shop-notifications`, `shop-orders`): whoever can create pods in a
  patient's namespace speaks for that patient, so they don't share one.
- **heal-k8s runs in the cluster** (namespace `heals`) with
  `--patients checkout=shop-checkout;payments=shop-payments;...`. It reads
  pods and deployments cluster-wide and may update Deployments and ConfigMaps
  only in the shop's namespaces.
- **Runbooks** for the run are in `examples/polyglot-shop/healer/playground.exs`.
  Each names its `executor:` and `senders:` as exact principals:
  `patient:<name>` for the service's own probe, `probe:k8s` for heal-k8s.
  So checkout's own SDK can't trigger the rollback, and heal-k8s's reports
  can't open checkout's circuit.
- **The SDKs aren't published.** `up` copies the SDK working trees into a
  staging build context next to the app's sources; the Go service uses a
  `replace` directive and the Rust one a path dependency, both pointing at
  `app/../sdk-*`, which is the same in your checkout and in the context. The
  Python image installs the SDK from its copy. Images are loaded into kind,
  never pushed.

## What each fault shows

| Fault | Signal and incident | heals feature it shows |
|---|---|---|
| `gateway` | `crash` from `payments-gateway`, reported by the Go SDK | An in-app SDK remedy: the healer signs one step, the SDK checks it (signature, patient, session, freshness, kill switch, rate limit) and runs it; verification sees no more failures |
| `poison` | `crash` from `payments-consumer`, Python SDK | The same contract in Python; the remedy is reversible, with the undo data kept in the service |
| `bad_config` | `crash` from `notifications-sender`, Rust SDK | A reversible config remedy: the undo re-applies the config it replaced |
| `crash_loop` | `supervisor_gave_up` from the orders supervisor, BEAM probe | A two-step treatment: quarantine (L2, reversible) then restart the subtree (L1, forward-only); OTP depth no other stack has |
| `bad_deploy` | `crash` for `deployment/checkout`, from heal-k8s | An infrastructure remedy: the runbook names heal-k8s's exact principal as executor and sender; a rollback to the previous revision, verified |

Every treatment goes through the policy gate in the healer's default
`assist` mode (every remedy here is level 1 or 2, which `assist` runs on its
own), is written to the hash-chained intent log before each step, is signed
with the healer's key and pinned by the probe, and is verified: no new
failure from the runbook's senders in the 10 s grace and 30 s settle window
keeps it; a relapse rolls it back.

## What a heal looks like

`fault gateway`, from the recorded run (app commit `263736a`, times UTC):

```
==> 21:21:44 fault gateway on checkout
    status: {"circuit_open":false,"failed":0,"gateway_down":true,"heals_link":"ready",...,"tls":true}
21:21:45.128  checkout  incident a6cb5821 opened: crash payments-gateway checkout (error)
21:21:45.360  checkout  proposed      checkout/payment_gateway_down  decision auto (level_2), executor patient:checkout
21:21:45.367  checkout  apply_intent  checkout/payment_gateway_down  step 0 open_circuit {}
21:21:45.378  checkout  applied       checkout/payment_gateway_down  step 0 in 0 ms
21:21:45.382  checkout  verifying     checkout/payment_gateway_down  grace 10000 ms, settle 30000 ms
21:22:25.389  checkout  kept          checkout/payment_gateway_down  verdict healthy
    status: {"circuit_open":true,"failed":1,"gateway_down":true,"queued":80,...}
```

One failed charge, then the circuit is open and every charge goes to the
fallback queue while the gateway stays down. The other four faults:
[17-testing.md](17-testing.md).

## Limits

- macOS with Docker Desktop: the pods reach the healer through
  `host.docker.internal`. On Linux, bind the healer to the kind network's
  gateway instead (not scripted).
- One replica per service; heal-k8s's quorum for a one-replica Deployment is
  one pod.
- Faults are switched over HTTP through the API server's service proxy; there
  is no load generator beyond each service's own background traffic.
- The healer's settle window is the default 30 s, so each heal takes about
  45 s from the first failure to `kept`.
- No TypeScript service yet; no Java.
- The healer's TLS profile also accepts classical P-384 key exchange (CNSA
  1.0, for clients without ML-KEM); `playground.sh tls` shows it. The probes
  offer only ML-KEM-1024 groups, and each one's link is shown by the
  principal its certificate proved; the run did not capture the probes' own
  handshakes.
- The examples are not in `tools/ci.sh`; they are checked by running the
  playground.
