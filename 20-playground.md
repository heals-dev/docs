# 20 — The polyglot playground

A small shop in four languages on a local kind cluster (or k3s). Orders flow through
all four services; break one and the failure cascades through the others,
then heals fixes the service at the root, and only that one. It is the
end-to-end demo for design partners. Code: `polyglot-shop/` and
`playground.sh` in heals-dev/cookbooks (moved there from heals-dev/app on
12 Dec 2026), next to the recipes built on it. How it was run and what it
printed: [17-testing.md](17-testing.md).

## The flow

```
 loadgen ──POST /orders──► orders ──POST /checkout──► checkout ──POST /charge──► payments
 4 orders/s, /stats        Elixir, patient zero       Go, sdk-go   ╲              Python, sdk-py
 (not a patient)           BEAM probe                               ╲─POST /notify──► notifications
                                                                                      Rust, sdk-rs
```

An order goes through patient zero's pipeline in `orders` (its queue and
worker), then to `checkout`, which charges it through `payments` and hands
a confirmation to `notifications`. Plain HTTP between Kubernetes Services,
with short timeouts and retries with backoff:

| Hop | Timeout | Retries | A failure means |
|---|---|---|---|
| loadgen → orders | 4 s | none | the order failed |
| orders → checkout | 2.5 s | 1 after 200 ms, on connection errors only | the order failed at checkout |
| checkout → payments | 600 ms | 2 (100, 200 ms); payments dedups by order id | the order failed at payments |
| checkout → notifications | 400 ms | 1 | the order succeeds; its confirmation is pending |

`payments` settles charges in order from a queue; a charge waits up to
450 ms. `notifications` takes a confirmation into a queue of 8 and sends
from it. The load generator serves `GET /stats`: placed, succeeded, failed,
success rate, p50 and p95 latency, confirmations pending and failures by hop,
for the last 10 s and since start.

The roadmap ([06](06-roadmap.md), Phase 2) had notifications in TypeScript.
There is no TypeScript SDK yet, so notifications is Rust.

## Two modes

Every service also works on its own, so each one's example and fault switch
work alone:

- **flow:** its downstream URL is set (`orders`: `CHECKOUT_URL`;
  `checkout`: `PAYMENTS_URL`, `NOTIFICATIONS_URL`) and the downstream has
  answered `/healthz`. With `TRAFFIC=off` the service makes no load of its
  own; the load generator drives the shop.
- **standalone:** a downstream that isn't configured, or hasn't answered yet,
  is simulated and succeeds at once, and the service makes its own background
  traffic. It checks every 2 s and switches to flow when the downstream first
  answers (readiness waits up to 10 s for that). Once in flow, a failing
  downstream counts as a failure; it is never simulated away.

Each service's `GET /status` says which mode each hop is in. On kind all of
them run in flow mode; `playground.sh up` waits for that.

## Root cause, not symptoms

| Fault | Root service, and when it reports | What cascades | Dependency symptoms | Heal, on the root only |
|---|---|---|---|---|
| `poison` | payments: a message it can't decode; after 3 failed deliveries (about 2.5 s) | charges stall; checkout's charges time out; orders fail at payments or checkout | checkout → `payments`; orders → `checkout` | `quarantine_message` (Python SDK) |
| `bad_config` | notifications: a config push names a relay that doesn't exist; after 3 s of failed sends | the confirmation queue fills; orders still succeed, confirmations pending (degraded, not down) | checkout → `notifications` | `revert_config` (Rust SDK) |
| `gateway` | checkout: its payment gateway client fails; on the first failed charge | orders fail at checkout | orders → `checkout` | `open_circuit` (Go SDK): charges queued for later settlement |
| `crash_loop` | orders: a poison order; the worker crashes until its supervisor gives up (milliseconds) | intake stops; orders fail at orders | none: only the load generator calls orders | `quarantine_message` + `restart_child` (BEAM probe) |
| `bad_deploy` | checkout: a new revision that panics 3 s after start; heal-k8s sees the crash loop | orders fail at checkout | orders → `checkout`; heal-k8s also reports readiness | `rollback_rollout` (heal-k8s) |

A service hurt by another's fault reports a **dependency symptom**: a signal
of kind `vital`, source `dependency_degraded`, subject the dependency.
(Signal kinds are a fixed list in the probe protocol; a kind of its own,
`dependency`, would be a protocol change, worth making.) These symptoms are
context, not something to treat:

- No runbook matches them, and the health contract counts only crashes and
  supervisors giving up, so they never start, block or undo a treatment.
- Their incidents open next to the root's, show in `watch`, and get a Scribe
  report ([19](19-learning.md)) with the outcome `untreated`.
- When the root is healed they stop, and their incidents close on their own
  (after 45 s without signals in the playground; the default is 5 min).

The runbook that acts belongs to the root service and is triggered only by
that service's own probe: `executor:` and `senders:` are exact principals,
`patient:<name>` for an app's own probe and `probe:k8s` for the rollback. So a
symptom in checkout can never make heals treat payments, or the reverse.

**Why checkout's circuit breaker isn't used for a payments failure.**
Opening it is a local, reversible mitigation, but here it would be the wrong
move. It would change a healthy service and defer every charge, to hide a
fault that payments' own runbook fixes in well under a second. Its
verification would also be confounded by that fix. The circuit stays the
remedy for checkout's own gateway client.

Each root service reports its fault after its normal retry budget, as a real
one would: payments after three deliveries, notifications after 3 s. That is
the window in which the cascade shows. The heal then takes milliseconds, and
the treatment is kept after the 10 s grace and 30 s settle window.

## How to run it

Docker Desktop, kind, kubectl, openssl, rsync, python3, and mise with the
app's Erlang and Elixir. app and the SDK repositories sit next to cookbooks
(`../app`, `../sdk-go`, `../sdk-py`, `../sdk-rs`) or are named with
`HEALS_APP_DIR` and `HEALS_SDK_DIR`; the healer still runs from app. With
`CLUSTER=k3s` it uses an existing k3s cluster (a Lima VM on a Mac, see
cookbooks' `clusters/k3s.md`) instead of kind.

```sh
./playground.sh up                # several minutes the first time (images); about a minute after
./playground.sh fault poison      # or bad_config, gateway, crash_loop, bad_deploy
./playground.sh watch             # incident and treatment events, end-to-end numbers every 5 s
./playground.sh status            # pods, probe sessions, each service, end-to-end numbers
./playground.sh fault clear       # every fault switch off
./playground.sh down              # delete the cluster, stop the healer
```

`up` is idempotent. It ends when every probe has linked over mutual TLS and
orders succeed end to end in flow mode, and prints a TLS check of the healer.

`fault <name>` prints, as it happens:

- the end-to-end line every 2 s;
- each incident as it opens, showing which service signalled what;
- the root treatment's intent log;
- the recovery, until every incident of the fault has closed;
- a table of those incidents (signals, status, treatment);
- the Scribe's reports: the root incident's in full, and each dependency
  incident's header and `Treatments: None.`

`down` deletes the cluster and the images and stops the healer.

## How it is put together

- **The healer runs on your machine**, as in the other dev demos
  (`mix run` in `apps/healer`), on 127.0.0.1:17443, with its own database
  (`heals_playground`) in the dev Postgres. Pods reach it as
  `host.docker.internal`, which Docker Desktop forwards to the machine's
  loopback. The healer's probe link serves mutual TLS only, and its HTTP
  ingest gets a random token for each run. This matters here, because the
  pods' connections arrive from loopback, where Postgres listens too: the
  dev Postgres has a random password, made on its first start into
  `tools/dev/keys/postgres.password` (mode 0600), which the scripts, compose
  and the healer's dev config read (`HEALS_DB_PASSWORD` overrides it). A
  Postgres volume made before that file keeps its old fixed password, with a
  warning; `docker compose -f tools/dev/compose.yml down -v` drops it (and the
  dev databases), and the next dev script starts a fresh one.
- **Mutual TLS everywhere.** `tools/dev/certs.sh` makes the dev CA and one
  certificate per patient (`spiffe://heals.dev/patient/<name>`) and one for
  heal-k8s (`spiffe://heals.dev/probe/k8s`). The playground also gives the
  healer a certificate from the same CA that names `host.docker.internal`.
  Every probe checks the CA, the host name and the healer's URI SAN, and
  offers only ML-KEM-1024 key exchange (TLS 1.3).
- **One namespace per patient** (`shop-checkout`, `shop-payments`,
  `shop-notifications`, `shop-orders`): whoever can create pods in a
  patient's namespace speaks for that patient, so they don't share one. The
  load generator has its own (`shop-loadgen`) and is not a patient.
- **heal-k8s runs in the cluster** (namespace `heals`) with
  `--patients checkout=shop-checkout;payments=shop-payments;...`. It reads
  and watches pods and deployments only in the shop's namespaces (its roles
  are bound there, one RoleBinding each) and may update Deployments and
  ConfigMaps only there. checkout deploys without surge, so a bad
  revision takes the old pod down first, as a one-replica service does.
- **Runbooks** for the run are in cookbooks' `polyglot-shop/healer/playground.exs`,
  one per root fault, none for dependency symptoms.
- **Each service listens on `LISTEN_ADDR`** (host:port), by default
  `127.0.0.1:8080`, because its fault switches take no credentials; the
  manifests set `:8080` inside the cluster. A service run on its own stays
  on this machine (`LISTEN_ADDR=127.0.0.1:18091 python main.py`).
- **The SDKs aren't published.** `up` copies the SDK working trees into a
  staging build context next to the app's sources. The Go service uses a
  `replace` directive and the Rust one a path dependency, both pointing at
  `app/../sdk-*`, which resolves the same in your checkout and in the context.
  The Python image installs the SDK from its copy. Images are loaded into
  kind, never pushed.

## What each fault shows of heals

| Fault | heals feature |
|---|---|
| `poison` | Root-cause discipline across three services; an SDK remedy in Python, reversible, undo data kept in the service |
| `bad_config` | A degraded (not down) shop; a reversible config remedy in Rust whose undo re-applies the config it replaced |
| `gateway` | An SDK remedy in Go: one signed step, checked by the SDK (signature, patient, session, freshness, kill switch, rate limit) |
| `crash_loop` | A two-step treatment on the BEAM: quarantine (L2, reversible), then restart the subtree (L1, forward-only) |
| `bad_deploy` | An infrastructure remedy: the runbook names heal-k8s's exact principal as executor and sender; a rollback to the previous revision |

Every treatment goes through the policy gate in the healer's default
`assist` mode; every remedy here is level 1 or 2, which `assist` runs on its
own. Each step is written to the hash-chained intent log before it runs, and
is signed with the healer's key, which every probe pins. Each treatment is
verified: if the runbook's senders report no new failure in the grace and
settle window, it is kept; a relapse rolls it back.

## Limits

- **macOS with Docker Desktop only.** The pods reach the healer through
  `host.docker.internal`. On Linux, bind the healer to the kind network's
  gateway instead (not scripted).
- **Small scale.** One replica per service; heal-k8s's quorum for a
  one-replica Deployment is one pod. The load is 4 orders a second.
- **Dependency symptoms use kind `vital`.** It shares the kind with real
  vitals until the protocol has a `dependency` kind.
- **The orders wrapper reads patient zero's queue state** (`:sys.get_state`)
  to know when its worker has taken an order. Patient zero has no call for
  that.
- **Incidents close sooner here.** The playground sets the quiet period to
  45 s; the healer's default is 5 min.
- **The healer's TLS profile also accepts classical P-384** key exchange
  (CNSA 1.0, for clients without ML-KEM), and `playground.sh tls` shows it.
  The probes offer only ML-KEM-1024 groups. Each probe's link is shown by the
  principal its certificate proved; the runs did not capture the probes'
  own handshakes.
- **Not in CI.** The examples are not in `tools/ci.sh`; they are checked by
  running the playground.
- **No TypeScript or Java service yet.**
