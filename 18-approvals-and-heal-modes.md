# 18 — Approvals and heal modes (proposal)

Status: **proposed**. Nothing here is built beyond what exists today:

- The policy gate can decide `approve` or `suggest`; such a treatment is
  stored as `awaiting_approval` or `suggested` and waits.
- `Healer.Healing.approve/1` (IEx) approves one; it then runs like any other.

This page writes up the options for two things before we build them:

1. **How an approval request reaches people, and how they answer it.**
2. **Heal modes set through the SDK**: where a fix is applied, for example
   in place (the default) or somewhere else first.

## 1. Approvals

### When an approval is needed

Unchanged from the gate ([05](05-safety-and-guardrails.md)): by autonomy mode,
treatment level and reversibility. In `assist` (the default), level 3 and up
need approval; in `observe`, level 2 and up are suggestions; irreversible and
level 4 treatments always need a human. Rollback to a known-good state stays
pre-approved within budget.

### What a request shows

Every channel shows the same request, built from the treatment record:

| Field | From |
|---|---|
| Patient, environment, incident and its first/last signals | incident and signal events |
| Verdict and why (e.g. `degraded`: crash at 12:03:11) | health contract |
| The exact steps: remedy, params, target | treatment steps |
| Reversibility and blast radius of each step | the remedies' own descriptors |
| Why the gate asked (e.g. `needs_approval`, level 3) | policy decision |
| Runbook or agent that proposed it, and its evidence | treatment record |
| Expiry | request |
| A link to the full timeline and intent log | console |

The request never carries secrets, process state or message contents, the same
rule as introspection.

### Who may approve

- **Roles**: approvers are named per patient or environment (for example
  `checkout/production: sre-oncall`). The healer checks the role, not the
  channel the answer came from.
- **Two people** for irreversible (`forward_only`) and level 4 treatments:
  two distinct approvers; the proposer (a person who triggered a runbook, or
  an operator) can't be one of them.
- **Deny** is always allowed for an approver, and ends the request.

### Expiry and timeouts

A request expires (default 30 minutes, set per patient). An expired request
stays unapplied and is marked `expired`. **Nothing ever applies itself because
nobody answered.** If the patient is still degraded, a new proposal is made
with fresh evidence, subject to the usual cooldown and budgets.

An approval is for the exact steps it showed. If the plan changes (a new
runbook version, different params, a different target), the old approval is
void and a new request is made.

### How answers are authenticated

- People sign in with the organisation's identity provider (OIDC or SAML),
  through the console or the CLI.
- Answers that come from outside the console (a chat button, an email link)
  carry a **signed action token**: bound to the treatment id, a hash of the
  exact steps, the action (approve or deny), the intended approver and an
  expiry. Single use. The healer verifies it and then checks the approver's
  role; a token alone is never enough for a two-person approval.
- Tokens are signed with the healer's key (ML-DSA-87, the same profile as
  treatments).

### Audit

An approval or denial is an event in the intent log, in the same SHA-384 hash
chain as the treatment: who, through which channel, when, and the step hash
they approved. `IntentLog.verify/0` covers it.

### Channels: options and trade-offs

| Channel | How it reaches people | How they answer | Good | Costs and limits |
|---|---|---|---|---|
| **Console inbox** | Pending requests in the console, filtered by role | Approve or deny in the UI after SSO | Full context, the reference implementation, works air-gapped | People must look; needs the console (Phase 5) |
| **CLI** | `heals approvals` lists pending requests | `heals approve <id>` / `heals deny <id>` | Small to build, scriptable, works air-gapped and over SSH | Not a notification by itself |
| **Webhook / CloudEvent** | The healer posts `dev.heals.approval.requested` to a URL the customer sets | Their tool calls the healer's approval API with an authenticated user | Plugs into what they already run: ServiceNow, incident and on-call tools, internal portals; no chat vendor lock-in | They build the last mile; we must document the API well |
| **Chat**: Slack, Microsoft Teams, Mattermost (self-hosted, air-gap friendly) | A message with the request summary | Approve / Deny buttons carrying signed action tokens; the user is mapped to their identity | Fast, where people already are | One integration per vendor; chat identity must map to SSO; cloud chat isn't available air-gapped (Mattermost is) |
| **Email** | A message with the summary | One-time links (signed action tokens) that open a confirmation page behind SSO | Universal | Slow, easy to miss, links get forwarded (hence SSO on the confirmation page) |
| **Mobile push** | The console's mobile app | Approve after device unlock and SSO | Fast | Needs an app; later |

Air-gapped installs: console, CLI, webhook to an internal endpoint, Mattermost
and internal email all work with no internet access. Nothing in the approval
path may call a SaaS.

### Recommended first slice

1. **The approval API in the healer** (list, approve, deny) with roles, expiry,
   the two-person rule and intent-log audit. Every channel uses it.
2. **CLI** on top of it: the quickest useful way to answer.
3. **Webhook / CloudEvent** so requests reach whatever tool the customer
   already runs.
4. **Console inbox** with the console (Phase 5).
5. **Chat**: Mattermost and Slack first, then Teams. Email and mobile later.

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
