# 18 — Approvals and heal modes

Status: **approvals are built** (app branch `approvals`, ADR
[0013](adr/0013-approvals.md)): requests, approvers with roles and personal
tokens, the approvals API, the `heals` CLI, webhooks with a signed callback,
and IEx, all behind one channel interface. **Heal modes (part 2) are still a
proposal.**

## 1. Approvals

### When an approval is needed

Unchanged from the gate ([05](05-safety-and-guardrails.md)): by autonomy mode,
treatment level and reversibility. In `assist` (the default), level 3 and up
need approval; in `observe`, level 2 and up are suggestions; irreversible and
level 4 treatments always need a human. A treatment a person proposed, or a
learned runbook in `assist`, also waits ([19](19-learning.md)). Rollback to a
known-good state stays pre-approved within budget.

Every treatment the gate sends to people (`awaiting_approval` or
`suggested`) gets one **approval request** (`Healer.Approvals`).

### The rules

Every channel hands answers to the same rules, decided one at a time in the
healer (`Healer.Healing.decide/1`):

| Rule | How |
|---|---|
| **Exact steps** | A request is bound to a SHA-384 hash of the treatment id, patient, executor, level and steps (remedy, params, reversibility), keys sorted. An approval names the hash it was shown; another hash is refused (`stale_steps`). If the treatment's steps no longer match, or its runbook now gives another plan (edited or retired), the request is **void** and the treatment never runs |
| **Distinct people** | `required` approvals from distinct approvers, each with the `approve` role for the patient. Nobody counts twice; the proposer can't approve their own proposal |
| **Deny** | Any approver with a role for the patient may deny, with a reason. One denial ends the request; the treatment never runs |
| **Relayed answers** | An answer relayed by an integration (a webhook callback) counts, but a request needing two or more approvals needs at least one from someone signed in to the healer itself (API token or IEx) |
| **Nobody answered** | A request past its expiry is `expired` and its treatment never runs. **Nothing ever applies because nobody answered.** A still-degraded patient gets a fresh proposal with fresh evidence, after the cooldown, within budgets |
| **Gate again** | The approval that completes a request re-runs the gate's checks (busy, frozen, budgets, verdict, the probe still offering the steps). If they refuse, nothing is recorded and the request stays pending |
| **Audited first** | Every request, answer and state change is an intent log entry written before it takes effect: `approval_requested`, `approval` (one yes: who, channel, steps hash, reason), `approved` (all approvers), `approval_denied`, `approval_expired`, `approval_void` |
| **Bounded** | 20 pending requests per patient, 1000 in all; past that a treatment that needs people is denied `approval_queue_full`, never left waiting unseen |

States: `pending` → `approved` | `denied` | `expired` | `void`. The
treatment's own state follows: `approved` (then it runs), or `denied`,
`expired`, `void` (never run). While a request is pending, its incident gets
no new proposal.

### How many, and for how long

Per patient glob, and by level and reversibility (the most that applies; 1
to 5):

```elixir
config :healer, :approvals,
  expiry_ms: 30 * 60_000,                                   # default
  required: [reversible: 1, forward_only: 2, level_4: 2],   # default
  patients: [{"payments/*", [required: [reversible: 2], expiry_ms: 600_000]}]
```

The first `patients` glob that covers the patient wins. `HEALS_APPROVAL_EXPIRY_MS`
sets the expiry.

### Approvers

An approver (`Healer.Approvals.Approvers`) has an id (`alice`,
`alice@example.com`), a display name, roles and relays:

- **Roles** are `glob=role`. The glob covers patients: `*` is any run of
  characters, and `checkout/*` covers `checkout` and `checkout/production`.
  Roles add up. `approve`: see, approve and deny. `deny`: see and deny.
  `kill_switch` (scope `*`): turn the healer's kill switch on or off.
- **Relays**: the webhooks allowed to relay this person's answers. Empty by
  default: a webhook can't answer for someone who didn't opt in.
- **Personal tokens**: `heals_<24 hex>_<43 base64url>`, 32 random bytes. The
  healer stores only a PBKDF2-HMAC-SHA-384 hash (16-byte salt, 210,000
  iterations) and compares in constant time. A token is printed once; a new
  one revokes the old; revoking or disabling works on the next request.

```sh
mix healer.approvers add alice --by root --name "Alice" --role 'checkout/*=approve' --role '*=deny'
mix healer.approvers add carol --by root --role 'checkout=approve' --relay oncall
mix healer.approvers token alice --by root     # prints the token once
mix healer.approvers revoke alice --by root
mix healer.approvers disable alice --by root
mix healer.approvers list
```

Every change is written to the intent log (`approver_saved`,
`approver_token_issued`, `approver_tokens_revoked`, `approver_disabled`).
At most 1000 approvers, 32 roles and 16 relays each. A release has no Mix:
`Healer.Approvals.CLI.run(argv)` in its remote shell.

**Identity is pluggable.** The API asks each configured identity method
(`:approvals, identities:`) for the approver behind a bearer token; personal
tokens are the first. OIDC comes next: a method that verifies an ID token and
maps its issuer and subject to an approver through a credential
(`method: "oidc"`, `subject`), so the same roles and rules apply.

### What a request shows

Every channel shows the same request (`Healer.Approvals.present/1`), frozen
when it is made:

| Field | From |
|---|---|
| Patient; incident id, kind, source, subject, signal count, first and last seen | incident |
| Verdict at the time, and the last failure | health contract |
| The exact steps: remedy, params, reversibility, level, blast radius, description | treatment steps and the probe's descriptors |
| Level, reversible or not, executor | treatment |
| Why the gate asked (`needs_approval`, `operator_proposed`, ...) | policy decision |
| Runbook or person that proposed it; advice from similar incidents | treatment record |
| Steps hash, approvals required and given, decisions (who, channel, reason, when), expiry | request |
| Timeline: the treatment's intent log events (seq, event, time) | intent log |

Never signal data, process state, message contents or secrets.

### Channels

One behaviour, `Healer.Approvals.Channel` (`describe/0`, `deliver/2`,
`verify/1`), and several channels on at once (`:approvals, channels:`). A
channel says who answered and how that was proven; it never decides whether
the answer counts.

| Channel | Reaches people | Answers | Proof | Status |
|---|---|---|---|---|
| **API + `heals` CLI** | People pull pending requests | `heals approve` / `heals deny` | Personal token (Bearer) | **Built** |
| **Webhook** | Signed POST of each request and change | Signed callback relaying a named approver | HMAC-SHA-384 callback signature, fresh, single use; approver opted in | **Built** |
| **IEx** | — | `Healer.Healing.approve/2`, `deny/2` with `by:` an approver id | Shell access | **Built** |
| Console inbox | Pending requests in the console | Approve or deny after SSO | OIDC | Phase 5 |
| Chat (Mattermost, Slack, Teams) | Message with the summary | Buttons; the chat user mapped to an approver | Signed action token + identity mapping | Later |
| Email | Message with the summary | One-time link to a confirmation page behind SSO | Signed action token + SSO | Later |
| FIDO / biometric gate | A prompt on the approver's device | Touch or biometric on a hardware authenticator | WebAuthn assertion (exploring the owner's `human-gate`, github.com/interposed/human-gate) | Later, exploration |

Air-gapped installs: the API, CLI, webhooks to internal endpoints and IEx
need no internet. Nothing in the approval path calls a SaaS.

### The approvals API

A separate listener (`config :healer, :approvals_api`, default
`127.0.0.1:7490`, `Healer.Approvals.Router`):

| Request | What |
|---|---|
| `GET /healthz` | Liveness, no token |
| `GET /v1/whoami` | The approver behind the token, roles, kill switch state |
| `GET /v1/approvals[?patient=]` | Pending requests the approver may see (at most 200) |
| `GET /v1/approvals/<id>` | One request; `404` if the approver has no role for its patient |
| `POST /v1/approvals/<id>/approve` | `{"steps_hash", "reason"?}`: the hash is required |
| `POST /v1/approvals/<id>/deny` | `{"reason", "steps_hash"?}`: the reason is required |
| `POST /v1/kill-switch` | `{"on": bool}`, role `kill_switch` |
| `POST /v1/webhooks/<id>/callback` | A webhook's signed callback (no token) |

- **TLS** with the heals profile (TLS 1.3, AES-256-GCM, hybrid ML-KEM first)
  from `HEALS_APPROVALS_TLS_CERT/KEY`, or the HTTP ingest's certificate.
  Without TLS it only starts on loopback.
- **Limits**: a token bucket per remote address (10/s, burst 30) before
  anything is read, one per token (5/s, burst 20) and per webhook; wrong
  tokens are counted per address and past 10 a minute get `429`. Bodies at
  most 16 KiB of JSON.
- **Refusals** are a status and a code: `401 unauthorized`, `403 forbidden |
  self_approval | needs_direct_approver | not_relayed | unknown_approver`,
  `404 not_found`, `409 stale_steps | already_decided | void | not_pending:* |
  policy:* | replayed`, `410 expired`, `422 steps_hash_required |
  reason_required`, `429`.

### The `heals` CLI

An escript (`apps/heals_cli`, `mix escript.build`) with nothing but OTP and
Elixir, so it runs wherever Erlang runs, air-gapped included:

```sh
export HEALS_URL=https://healer.internal:7490 HEALS_CA=/etc/heals/ca.crt
export HEALS_TOKEN_FILE=~/.config/heals/token        # mode 0600; or HEALS_TOKEN
heals approvals [--patient checkout]
heals show <id>
heals approve <id> [--reason "..."] [--steps-hash <hash from show>]
heals deny <id> --reason "..."
heals whoami
heals kill-switch on|off
```

HTTPS is verified against the pinned CA file only (never the system store),
TLS 1.3, ML-KEM-1024 groups only; plain http only to loopback. The token is
read from a file or the environment, never argv, and a token file others can
read gets a warning. `approve` fetches the request, prints the steps and
their hash, and approves that hash; `--steps-hash` approves only if the
request still has the hash you saw. `--json` prints the API's answers.

### Webhooks

Configured inline or in a JSON file (`HEALS_APPROVAL_WEBHOOKS_FILE`, mode
0600):

```json
[{"id": "oncall", "url": "https://oncall.internal/heals",
  "secret": "<32+ bytes>", "callback_secret": "<32+ other bytes>",
  "patients": ["checkout/*"], "ca_file": "/etc/heals/oncall-ca.pem"}]
```

**Deliveries.** Each new request (`dev.heals.approval.requested`) and each
change (`dev.heals.approval.updated`) is POSTed as JSON: the request as every
channel shows it, and the callback path. No secrets. Headers:

```
heals-delivery:  <uuid, the same on every retry>
heals-timestamp: <unix seconds of this attempt>
heals-signature: v1=<hex HMAC-SHA-384(secret, "<timestamp>.<delivery>.<raw body>")>
```

A receiver verifies by recomputing the HMAC over the exact body bytes,
comparing in constant time, refusing a timestamp more than 5 minutes off,
and dropping a delivery id it has seen. Any 2xx is success; otherwise up to 8
attempts with exponential backoff (1 s doubling to 60 s, with jitter), 10 s
per attempt, at most 64 KiB of answer read. The queue holds 1000 events
(waiting, in flight or due for a retry); past it new events are dropped and
logged, which never decides anything. `https` URLs are verified (TLS 1.3,
`ca_file` or the system's CAs); `http` only to loopback. Only patients in the
webhook's `patients` are sent.

**Callbacks.** `POST /v1/webhooks/<id>/callback`:

```json
{"request_id": "...", "steps_hash": "...", "decision": "approve",
 "approver": "carol", "timestamp": 1797024443, "nonce": "<16-64 [A-Za-z0-9_-]>",
 "reason": "..."}
```

with `heals-signature: v1=<hex HMAC-SHA-384(callback_secret, S)>`, where S is
these lines joined by `\n`: `heals-callback-v1`, the webhook id,
request_id, steps_hash, decision, approver, timestamp, nonce, reason (empty
if none; last, so it may hold newlines).

The answer counts only if, in this order: the webhook exists and has a
callback secret; the fields are well formed; the signature holds (constant
time); the timestamp is within 5 minutes; the nonce was never used by this
webhook (kept in the database until it could no longer be fresh, so a restart
doesn't reopen replays; at most 10,000 per webhook, past that answers wait);
the approver exists, is enabled and lists this webhook in `relays`; then the
usual rules: role for the patient, the patient in the webhook's `patients`,
not the proposer, not twice, the exact steps, and for two or more approvals
at least one direct approver.

**Threat model of this channel.**

| Threat | What stops it |
|---|---|
| Forged or altered delivery to the receiver | HMAC-SHA-384 over timestamp, delivery id and exact body; receivers check it |
| Replayed delivery | Timestamp within 5 min; delivery id seen once (receiver) |
| Forged callback | HMAC-SHA-384 with a separate callback secret over every field and the webhook id |
| Replayed callback | Timestamp within 5 min, nonce single use per webhook, stored in Postgres |
| A callback for a request or steps other than shown | The request id and steps hash are signed; a changed plan voids the request |
| The integration invents an approver | The approver must exist, be enabled, opt in to this webhook (`relays`) and hold the role |
| The callback secret leaks | The holder can answer as any approver who opted in to that webhook, for that webhook's patients only, never as the only approval of a two-person request. Rotate the secret; remove the relay |
| The webhook endpoint is compromised | It sees requests (no secrets) and can relay as above; it can't widen scope or skip the gate |
| Delivery flood or slow receiver | Bounded queue, per-attempt timeout and answer cap; deliveries are advisory |
| Secrets in payloads | None: no tokens, no secrets, no signal data |

## Deferred

- **OIDC** for approvers (next): an identity method behind the same
  interface.
- **Chat** (Mattermost, Slack, Teams) and **email**: channels behind
  `Healer.Approvals.Channel`, with signed action tokens.
- **FIDO / biometric approval** through the owner's human-gate project: an
  exploration.
- **Console inbox** with the console (Phase 5).
- Old requests are kept; a retention job is not built yet.

### Delegated approvals (next)

Two forms of a signed, scoped standing approval: *"act yourself next time"*,
offered while approving (the same patient, trigger and signed steps, for a time
or count the approver picks), and *time-boxed grants* ("until Friday, these
patients, reversible up to level 3, at most 10 heals"). Granting needs the
approvals of the riskiest covered fix; forward-only and level 4 only when named,
with two signers; a hard end and a budget; a failed or flapping fix ends the
grant; revocable at once; no agent can create, widen or extend one; every heal
names its grant in the intent log. See the roadmap ([06](06-roadmap.md)).

## 2. Heal modes

### The idea

Today every treatment is applied **in place**: to the live patient that is
failing. Some teams want a fix tried somewhere safer first. A heal mode says
*where* a treatment is applied; the autonomy mode keeps saying *whether a
human must agree*. The two are independent.

| Mode | What happens | When to use |
|---|---|---|
| `in_place` (default) | Apply to the live patient, verify, keep or roll back | Most remedies: restarts, quarantine, rollback to a known-good revision |
| `elsewhere_first` (staged) | Apply to a stand-in first (a canary, a staging copy, a shadow replica), verify there, then promote to the live patient and verify again | Riskier changes: config, new versions, anything level 3 and up |
| `dry_run` | Plan, check the gate, record what would have run with the full evidence, apply nothing | Onboarding a patient, testing runbooks, change freezes |
| `suggest_only` | Like `dry_run`, but the record is presented as a suggestion a human can turn into a real treatment | Teams that want heals as an adviser first |

`dry_run` and `suggest_only` are close to the `observe` autonomy mode; the
difference is scope. A heal mode can be set per remedy, while autonomy is per
patient and environment.

### How it is set

Per patient in the probe or SDK configuration, with per-remedy overrides. The
healer also has a say: the most restrictive of the probe's mode and the
healer's policy wins (a probe can ask for `dry_run`, but it can't widen what
the gate allows).

Elixir (BEAM probe):

```elixir
{HealProbe,
 patient: "payments",
 healer: "healer.internal:7443",
 remedies: [HealProbe.Remedy.RestartChild, Payments.Remedy.ToggleFlag],
 heal_mode: :in_place,                         # default
 heal_modes: %{toggle_flag: :elsewhere_first},  # per remedy
 stand_in: {:node, :"payments-canary@host"}}    # where "elsewhere" is
```

Go (SDK and heal-k8s):

```go
probe := heals.New(heals.Config{
    Patient:  "checkout",
    HealMode: heals.InPlace,
    HealModes: map[string]heals.Mode{
        "rollback_rollout": heals.InPlace,
        "scale":            heals.DryRun,
    },
    StandIn: heals.Canary{Deployment: "checkout-canary"},
})
```

The mode travels in `Hello` with each remedy descriptor, so the healer knows
it before proposing anything, and each `TreatmentStep` names the target
(`live` or `stand_in`), so the probe can refuse a step aimed at the wrong one.

### What "elsewhere" means per platform

| Platform | Stand-in | Promotion |
|---|---|---|
| Kubernetes | A canary Deployment with a slice of traffic, or a copy in a separate namespace | Apply the same remedy to the live deployment |
| BEAM | A separate node running the same release (a canary or a hot standby) | Apply on the live node; for code, the BEAM keeps old and new versions side by side |
| Feature flags (OpenFeature) | A percentage rollout: a few percent of traffic first | Widen to 100% |
| Config | A staging environment with the same config source | Apply to production |

### Verification before promotion

The stand-in must pass the patient's health contract for its own settle window
under real or replayed traffic. If it doesn't, the treatment rolls back on the
stand-in and is never promoted; the live patient was never touched. After
promotion, the live patient is verified again as today, and the usual rollback
applies.

### Proof before apply (exploring)

`elsewhere_first` grows into a proof an approver can see: dry run, canary, or a
rehearsal on a disposable copy made from a snapshot of the patient, with the
health contract checked there and the signed result attached to the approval
request as a `proof`. It is opt-in, the approver quorum may skip it (recorded),
and urgent rollbacks to known-good stay in place. The copy never has real
egress: no payments, emails or writes to real queues. See the roadmap
([06](06-roadmap.md), Later).

### Failure modes and costs

- **Time**: a staged heal takes at least two settle windows. For a patient
  that is down, `in_place` with a known-good rollback is usually the better
  choice, which is why it stays the default.
- **A stand-in that isn't representative**: no traffic, different data, a
  different version. A pass there proves less. The request and the intent log
  record what the stand-in was and what traffic it saw.
- **Cost**: a canary or standby uses resources even when idle.
- **State**: fixes that touch data (a migration, a queue) can't be fully tried
  on a stand-in. Such remedies should say so in their descriptor, and the gate
  should not allow `elsewhere_first` to stand in for an approval for them.
- **Two places to roll back**: a promoted fix that fails is undone on the live
  patient; the stand-in is reset to match.

### Recommended order

1. **`dry_run`**: small to build (the gate and the intent log already exist),
   useful at once for onboarding and runbook testing.
2. **The mode in `Hello` and `TreatmentStep`** (a protocol 1.3 field), so later
   modes need no protocol change.
3. **`elsewhere_first` on Kubernetes** with a canary Deployment, the platform
   where a stand-in is cheapest and most common.
4. Feature-flag percentage rollouts, with the OpenFeature remedy.
5. BEAM stand-in nodes last: they need a release topology most teams don't run.

`suggest_only` can wait for the approvals work above, since it reuses the same
request.
