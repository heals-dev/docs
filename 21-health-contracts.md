# 21 — Health contracts: operator reference

A health contract says when a patient is healthy. The healer acts only on a
`degraded` verdict and keeps a treatment only when the contract is healthy
again after its settle window. This page is the reference for writing one.
How it fits the loop: [16-how-it-works.md](16-how-it-works.md) section 8b.
Why it is built this way: [ADR-0006](adr/0006-policy-engine.md).

Code: `apps/healer/lib/healer/healing/contracts.ex` (config and validation),
`contract/eval.ex` (the engine), `health.ex` (the verdict),
`contract/watch.ex` (breaches become incidents).

## The default

A patient no contract covers has the built-in contract, version 0:

| Condition | Verdict |
|---|---|
| No probe connected for the patient | `unknown` (never act) |
| A `crash` or `supervisor_gave_up` signal in the window (60 s) | `degraded` |
| A stuck rollout: a `vital` signal about `rollout` in the window | `degraded` |
| Otherwise | `healthy` |

Every contract you write keeps those rules (named `failures` and
`stuck_rollout`) unless it says `builtin: false`.

heal-k8s reports a rollout that hit `ProgressDeadlineExceeded` when it
happens and again every 30 s while it lasts. A release stuck on a version
whose pods never run is degraded, even while the old pods still serve
everyone: the next deploy waits behind it, and a node drain can put the
broken version in front of users. Once the rollout completes, the reports
stop and the patient is healthy again.

## Where contracts live

In `config :healer, :contracts` (Elixir maps), and optionally in a JSON file
named by `HEALS_CONTRACTS_FILE` (a list of the same maps with string keys).
The file's contracts come after the config ones. Both are checked when the
healer starts. A bad contract stops it, and the message says which contract,
which rule and which field:

```
** (ArgumentError) health contracts: config contract 1 ("checkout"): rule 0 ("lat"): needs one of above, at_least, below, at_most
```

The first contract whose patient glob covers a patient is its contract. A
glob is a name with `*` for any run of characters (`shop-*`, `*`), and
`name/*` also covers `name` itself. Globs are matched without regular
expressions.

```elixir
config :healer, :contracts, [
  %{
    patient: "checkout",
    rules: [
      %{name: "charge_latency", vital: "checkout.charge", agg: :p95, above: 800, window_ms: 120_000},
      %{name: "charge_errors", error_rate: "checkout.charge", above: 0.05, window_ms: 60_000},
      %{name: "queue", vital: "queue_depth", above: 1000},
      %{name: "sink_mailbox", growth: "mailbox.event_sink", above: 1000},
      %{name: "heartbeat", absent: "heartbeat", window_ms: 60_000},
      %{name: "panics", count: ["crash"], source: "payments", at_least: 3, window_ms: 30_000}
    ]
  }
]
```

The same in a file:

```json
[
  {
    "patient": "checkout",
    "rules": [
      {"name": "charge_latency", "vital": "checkout.charge", "agg": "p95", "above": 800, "window_ms": 120000},
      {"name": "heartbeat", "absent": "heartbeat", "window_ms": 60000}
    ]
  }
]
```

## Rules

Every rule has a `name`: letters, digits, `_`, `.` and `-`, at most 64
bytes, unique in its contract. Then exactly one of these:

| Rule | Reads | Example |
|---|---|---|
| `count: [kinds]` | Signals of those kinds in the window; optionally `source:`, `subject:`, `min_severity:` | `crash/supervisor_gave_up count >= 1 over 30s` is `%{name: "f", count: ["crash", "supervisor_gave_up"], window_ms: 30_000}` |
| `vital: name` | Readings of a vital, aggregated by `agg:` | `latency_p95("checkout.charge") > 800ms over 2m` is `%{name: "lat", vital: "checkout.charge", agg: :p95, above: 800, window_ms: 120_000}` |
| `growth: name` | `vital: name, agg: :delta` (last minus first) | `mailbox_growth` is `%{name: "mbox", growth: "mailbox.event_sink", above: 1000}` |
| `error_rate: name` | Errors over events, from readings that carry `count` and `errors` | `error_rate(checkout) > 5% over 1m` is `%{name: "err", error_rate: "checkout.charge", above: 0.05, window_ms: 60_000}` |
| `error_rate: %{errors: a, total: b}` | The increase of counter `a` over the increase of counter `b` | OTLP counters `http.errors` and `http.requests` |
| `absent: name` | No reading of the vital in the window is the failure | `absent(vital "heartbeat") for 60s` is `%{name: "hb", absent: "heartbeat", window_ms: 60_000}` |
| `adapter: Module` | An external engine (config only, never the file) | `%{name: "opa", adapter: MyApp.OPA, args: %{"policy" => "..."}}` |

**Aggregations** (`agg:`): `last` (default), `min`, `max`, `avg`, `sum`,
`count` (of readings), `delta` (last minus first), `increase` (of a counter;
a drop counts as a reset), `p50`, `p90`, `p95`, `p99`. A window with no
readings is `missing` for `count` too, except for a rule that zero breaches
(`below:`), which is degraded. `increase` needs a per-interval reading or two
readings of one cumulative series; one cumulative reading alone is missing.

**Comparison**: one of `above:` (>), `at_least:` (>=), `below:` (<),
`at_most:` (<=), with a number (at most 10^15). The rule is `degraded` when
the comparison holds. A `count:` rule without one means `at_least: 1`. An
error rate is compared with a fraction from 0 to 1. `absent:` takes none.

**Optional on every rule:**

| Key | Meaning | Default |
|---|---|---|
| `window_ms` | How far back the rule looks, 1 000 to 900 000 | the healing window (60 s) |
| `missing` | What a window without readings is: `healthy`, `unknown` or `degraded` | `healthy` |
| `severity` | Severity of the signal a breach raises: `warning`, `error`, `critical` | `error` |
| `senders` | The principals whose readings the rule expects, in a runbook's form (`patient`, `probe`, `ingest` or `<kind>:<id>`), at most 8. A window these senders left empty breaches a rule that an empty window breaches (`absent:`, a count that 0 breaches, `missing: degraded`), whoever else reports the vital. A heartbeat sent through an ingest token or an operator probe needs that sender named, for example `["ingest:collector"]` | `[patient]`, the patient's own probe |

`missing: healthy` is the default so that a vital a patient only reports
under traffic doesn't block every verification. Set `missing: unknown` when
silence must not pass, or write an `absent:` rule.

**Bounds**: at most 256 contracts and 32 rules a contract.

## Vitals: where the numbers come from

A vital reading is a signal of kind `vital` whose `source` is the vital's
name. The engine reads only these fields of its `data`, and only when they
are JSON numbers within ±10^15 (a string is never parsed as a number):

| Field | Meaning |
|---|---|
| `value` | The reading |
| `count`, `errors` | Events in the reading's interval, and how many failed |
| `bounds`, `buckets` | A histogram: at most 64 ascending upper bounds, one more bucket than bounds |
| `cumulative: true` | Counts are totals since some start; the window's share is the increase per `series` |
| `series` | Which series of a cumulative metric this is (at most 64 bytes) |

Three ways to send them, all within protocol 1.3:

**The BEAM probe** (`HealProbe`, option `vitals:`). Every `vitals_ms`
(default 5 s) one reading per vital:

```elixir
{HealProbe,
 patient: "patient_zero",
 # ...
 vitals: [
   # Telemetry events summarised: count, errors, mean, a histogram in ms.
   %{name: "payments.charge", event: [:patient_zero, :payment, :charge],
     measurement: :duration, unit: :native,
     error: &PatientZero.Symptoms.payment_timed_out?/2},
   # A number the app computes, read each interval (1 s limit).
   %{name: "queue_depth", poll: &MyApp.Queue.depth/0},
   # A process's mailbox length.
   %{name: "mailbox.event_sink", mailbox: PatientZero.EventSink}
 ]}
```

**An SDK** (Go, Python, Rust): a signal of kind `vital` with the fields
above in its data, for example in Go
`probe.Signal(heals.Signal{Kind: "vital", Source: "queue_depth", Severity: "info", Data: map[string]any{"value": 1200}})`.
The SDKs have no vitals helper yet; they send the same shape by hand.

**OTLP/HTTP metrics** (`POST /v1/metrics`, protobuf or JSON). Each data
point of a gauge, sum or histogram becomes a reading named after the metric:
a gauge or sum point's value, a histogram's `count`, `bounds`, `buckets` and
mean; cumulative temporality sets `cumulative` and `series` (a hash of the
point's attributes; the attributes are not stored). Exponential histograms
and summaries are skipped and counted. The same pre-decode limits as logs
and traces apply, with data points counted as items. Units are the metric's
own: a latency in seconds is compared with a threshold in seconds.

**Percentiles.** With histograms in the window, their buckets are merged
(readings with other bounds are left out and counted as `mismatched`) and
the percentile is interpolated in its bucket, as Prometheus'
`histogram_quantile` does; the open last bucket gives its lower bound.
Without histograms it is the nearest-rank percentile of the values.

## How the verdict is used

- **The gate**: the policy gate acts only on `degraded`. Any rule
  `degraded` makes the patient `degraded`; otherwise any rule `unknown`
  makes it `unknown`; otherwise `healthy`. No probe connected is always
  `unknown`. `unknown` never acts.
- **Breaches become incidents.** Every 5 s (`config :healer,
  :contract_watch`) the healer evaluates the contract of each connected
  patient with rules of its own. A rule that is `degraded` raises a signal:
  kind `vital`, source `contract/<rule>`, the rule's severity, its evidence
  as data, from the principal `healer:contract`, which no probe or ingest
  token can have. While the breach lasts it is raised again every 30 s.
  Each rule is evaluated over every sender's readings, the patient's own,
  each runbook's senders, and each of the last 8 senders that reported for
  the patient on its own, plus 8 of the others in turn each round (of at
  most 1 000), so one sender's healthy readings can't hide another's breach
  for long. A patient whose evaluation or signal fails is skipped with a log
  line; the round goes on to the others. A reading whose `value`, `count`
  or `errors` is over 32 bytes as text, or whose `bounds` or `buckets` are
  over 2 048 bytes as text, is no reading. Over the patient's own readings and over one sender's
  alone, a rule breached only because its window is empty (`absent:`, a
  count that 0 breaches, `missing: degraded`) doesn't count: that sender may
  never report the vital, while another's readings are there. A rule's own
  `senders:` (default `[:patient]`, the patient's own probe) are evaluated
  as a set of their own, and there an empty window does count: another
  sender's readings of the vital can't fill it. The sender
  sets share the patient's deadline (`patient_timeout_ms`, 15 s), each its
  part of it, so a set slow to evaluate is `unknown` on its own and the
  others' breaches still count.
- **Runbooks for a breach** name the rule:

  ```elixir
  %{
    name: "patient_zero/slow_payments",
    patient: "patient_zero",
    contract: "charge_latency",
    reason: "Charges are slow: open the circuit to the payment gateway.",
    steps: [%{remedy: "open_circuit", params: %{}}]
  }
  ```

  It matches only an incident with the healer's own breach signal, and
  only while the rule is breached counting the runbook's `senders` alone
  (default: its executor's kind, here the patient's own probe). So an
  ingest token the runbook leaves out can't trigger it by sending readings,
  and nor can a signal someone else names `contract/<rule>`.
- **Verification** after the settle window evaluates the whole contract
  over signals after the grace, counting only the runbook's senders and its
  executor. For a breach, the breached rule must have readings in that
  window (`missing` doesn't apply): a fix that stops the traffic is not a
  fix. `absent:` rules look at their whole window. The evidence of every
  rule goes into the intent log with `kept` or `not_healthy`.

Evidence looks like this (from the intent log of the demo in
[17-testing.md](17-testing.md)):

```json
{"rule": "charge_latency", "verdict": "healthy", "op": ">", "threshold": 250,
 "value": 0.95, "events": 296, "samples": 6, "window_ms": 30000}
```

## Safety bounds

| Bound | Default | Config |
|---|---|---|
| Readings a rule reads (the newest) | 1 000 | `:contract_eval, max_samples` |
| Senders looked at a rule | 256 | fixed |
| Whole evaluation | 5 s, then `unknown` | `:contract_eval, timeout_ms` |
| Patients a watch round | 1 000 | `:contract_watch, max_patients` |
| Watch interval, repeat | 5 s, 30 s | `:contract_watch, interval_ms, repeat_ms` |
| Window | 1 s to 15 min | per rule |
| Contracts file | 1 MiB, the ingest JSON limits | fixed |

Nothing in a contract or a reading creates an atom: names, kinds,
aggregations and comparisons are looked up in fixed tables. A rule that
fails to evaluate (a database error, an adapter that raises) is `unknown`,
so a broken rule can stop the healer from acting or keep a treatment from
being kept, but never make it act.

## OPA/Rego

Not embedded. An adapter is a module implementing
`Healer.Healing.Contract.Adapter`: `evaluate(args, context)` returns
`{:ok, verdict, evidence}`. The context gives the patient, the window, the
senders that count, and `readings.(vital)`, the same bounded readings the
native rules use. An adapter's error, exception, odd answer or slowness
makes its rule `unknown`.

An OPA adapter is the next step. Running OPA as a sidecar adds a service
and a network hop to every verdict; embedding it as WebAssembly needs a
native runtime inside the healer, which holds the signing keys. Neither is
worth it while the native rules cover vitals, rates and counts. See
ADR-0006.

## Not yet

- Contracts in the database, changed at runtime with approval (config and
  file only for now; a change needs a restart).
- An OPA adapter.
- Vitals helpers in the Go, Python and Rust SDKs.
- OTLP exponential histograms and summaries.
- Known-good snapshots signed from passing evaluations (ADR-0006).
