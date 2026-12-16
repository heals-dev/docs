# 22 — Trust and evidence (design)

Status: **design**. Approvals by people are built ([18](18-approvals-and-heal-modes.md),
[ADR-0013](adr/0013-approvals.md)); learned runbooks are built
([19](19-learning.md)); health contracts are built ([21](21-health-contracts.md)).
Everything else on this page — grants, dry run, canary, rehearsal — is designed
here and not built. Decision: [ADR-0014](adr/0014-trust-and-evidence.md).

Approvals, delegated approvals, heal modes, proof before apply and learning are
not separate features. They are one system that answers, for every treatment,
who may let it run and on what grounds.

## The three questions

Every treatment answers three questions. The policy gate is the only place that
combines them, and the signed record keeps all three.

| Question | Name | Answers |
|---|---|---|
| Who decides? | **authority** | a person (approval) · a grant a person signed · a learned runbook that graduated · the policy alone |
| On what evidence? | **proof** | the health contract's verdict · similar past incidents · dry run · canary · rehearsal on a copy |
| Where is it applied? | **heal mode** | in place · dry run (nowhere) · canary first · rehearsal on a copy first, then live |

The gate's answer is one sentence a person can check, for example:

> It runs because Alice's grant covers checkout until Friday 18:00, it passed a
> canary, and it is applied in place.

or:

> It needs a person: it is forward-only and no grant names it.

## Authority

Who may let a treatment run, from most to least involved:

| Authority | Who holds it | Built |
|---|---|---|
| **Approval** | Named approvers with a role for the patient; one or two of them, per patient and level ([18](18-approvals-and-heal-modes.md)) | yes |
| **Grant** | A standing approval a person signed, scoped and time-boxed (below) | yes (16 Dec, `Healer.Grants`) |
| **Learned runbook in `auto`** | A runbook a person promoted, which graduated after kept heals in a row, if the operator allows graduation ([19](19-learning.md)) | yes |
| **Policy** | Low-level, reversible fixes the gate allows on its own in the patient's autonomy mode | yes |

### Grants

A grant is a signed, scoped, standing approval. Two forms, one record:

- **Case grant ("act yourself next time")**, offered on an approval request
  while a person approves it. It covers the same patient, the same trigger
  (kind, source, subject) and the same steps hash, for a time or a number of
  heals the approver picks.
- **Window grant ("until Friday")**, created on its own: patients (globs),
  environments, remedies, the highest level, reversibility, and an end.

Both carry:

| Field | Meaning |
|---|---|
| `scope` | patients, environments, remedies or steps hash, highest level, reversibility |
| `until` / `max_heals` | a hard end, and a budget; whichever comes first |
| `proof` | the evidence each covered fix still needs (e.g. `canary`), or none |
| `proposers` | whose proposals it covers: runbooks, learned runbooks, and later agents (see Phase 3) |
| `signed_by` | the approvers who created it, with how they signed in |

Rules:

1. **Granting needs what the riskiest covered fix needs.** A grant that covers
   forward-only or level-4 fixes needs two approvers and must name those
   remedies; it can't cover them by a wildcard.
2. **Nobody widens a grant but its signers.** Not an agent, not a runbook, not
   the healer. Extending or widening is a new grant.
3. **It ends on its own**: at `until`, at `max_heals`, or at the first covered
   fix that is rolled back, fails or flaps — for that patient, at once.
4. **Revocable at once** from the CLI, a webhook, the kill switch or IEx.
5. **On the record.** Every heal it covers names the grant in the intent log; a
   digest (live or daily) lists what was done under it.

A grant is a temporary raise on top of the patient's autonomy mode. When it
ends, the patient is back to its mode, and back to asking.

**As built** (`Healer.Grants`, 16 Dec):

- A grant answers only "who lets it run": a treatment the gate would send to
  people in the patient's autonomy mode (`needs_approval`, a learned runbook
  in assist). It never covers a refusal (verdict, frozen, budget, flapping,
  the kill switch), a security treatment or a patient frozen by one, an
  operator's proposal, or an agent's (that is M5).
- `until` is at most 30 days ahead and `max_heals` at most 100; both are
  required. The operator may change the bounds (`HEALS_GRANT_MAX_DAYS`, up
  to 365; `HEALS_GRANT_MAX_HEALS`, up to 10000), never remove them: any
  other value stops the healer. Nothing ever applies because nobody answered: a request past
  its expiry never runs, and a grant is never what one turns into.
- A **case grant** is asked for with each approval (`--grant-for 8h
  --grant-heals 3`, or `"grant"` in the approve call). It is made only when
  every approval the request needs asked for one, with the earliest end and
  the smallest budget asked, and covers the same patient, the same trigger
  (kind, source, subject) and the same plan (executor, level, remedies,
  params, reversibility) from the same proposer (runbook or learned).
- A **window grant** (`heals grant create`) names patients or globs,
  remedies (or `*`), the highest level, whether forward-only is in, and
  `proposers`. Each signer holds the approve role for every patient or glob
  as written. Forward-only or level 4 needs two signers and named remedies;
  until the second signs (`heals grant sign`), it covers nothing.
- One heal is taken atomically when a treatment is proposed under it, so
  two can't take its last. A covered treatment that ends other than kept,
  or a covered patient the gate finds flapping, ends a case grant and takes
  the patient out of a window grant (it ends when none is left).
- Revoked from the CLI or API with a reason; the kill switch revokes every
  grant; a sweep ends those past `until`.
- On the record: `grant_created`, `grant_signed`, `grant_used`,
  `grant_narrowed`, `grant_ended` and `grant_revoked` in the intent log; each
  covered treatment has `grant_id` and its `proposed` entry names the grant
  and its signers. Webhooks get `dev.heals.grant.granted`, `.heal`,
  `.narrowed` and `.ended` (chat as messages): the live digest. `heals grant
  show` lists what was done under one.
- Not yet: `proof` (dry run and canary are M3 and M4), environments, and a
  daily digest.

## Evidence

What a treatment can show before it runs, from cheapest to strongest:

| Evidence | What it shows | Built |
|---|---|---|
| **Verdict** | The health contract says the patient is degraded, and why | yes ([21](21-health-contracts.md)) |
| **History** | Similar incidents, and whether their fix held | yes, advice only ([19](19-learning.md)) |
| **Dry run** | The steps are valid, the gate allows them, each remedy's own `validate` passes | yes, in the healer (16 Dec); the probe-side `validate` needs protocol 1.5 |
| **Canary** | The fix on one replica or a slice of traffic first, and the contract held | no: needs per-replica signals first (below) |
| **Rehearsal** | The fix on a disposable copy made from a snapshot, and the contract held there for the settle window | no |

Each piece of evidence is a signed **proof** record: what was checked, on what
(the copy, the replica, the traffic it saw), the contract's evidence, and the
time. An approval request shows its proofs; the intent log keeps them.

### Evidence never replaces a person where it can't

- Proof may lower how many approvers a fix needs (for example two to one for a
  reversible level-3 fix that passed a rehearsal), configured per patient.
- It never lowers below one person for **forward-only** fixes or for fixes that
  **change data** (migrations, queue rewrites): a copy can't prove those, and
  remedies say so in their descriptor (`changes_data: true`).
- A quorum of approvers may **waive** a required proof when downtime matters
  more; the waiver is recorded with who and why.

## Heal modes

Where a treatment is applied. The mode comes from the probe or SDK
configuration, per remedy, and the healer's policy; the stricter wins
([18](18-approvals-and-heal-modes.md)).

| Mode | Steps | Built |
|---|---|---|
| `in_place` | Apply to the live patient, verify, keep or roll back | yes (default) |
| `dry_run` | Plan, gate, validate; record "would have run"; apply nothing | no |
| `canary` | Apply to one replica or a traffic slice, verify, then to the rest, verify | no |
| `rehearse` | Snapshot, copy, apply on the copy, verify there, attach the proof, then apply live and verify again | no |

For a patient that is down, a rollback to known-good **in place** stays the
right move: it is the default and needs no proof beyond the verdict.

### Rehearsal on a copy

1. **Snapshot** the patient through an adapter the stack has: a Kubernetes
   namespace copy (manifests, config, secret references), volume snapshots or
   database branches, a Kafka topic mirror, a dead-letter queue to replay.
2. **Copy**: bring up a disposable copy from the snapshot.
3. **Isolate**: the copy has **no real egress, ever**. Outbound calls go to stubs
   or are blocked (a NetworkPolicy, as the `isolate_workload` remedy does). No
   real payment, email or queue write can leave a copy.
4. **Apply** the remedy on the copy, through the same signed steps.
5. **Drive** it with replayed or mirrored traffic, or the contract's synthetic
   checks.
6. **Verify** the patient's health contract on the copy for its settle window.
7. **Prove**: a signed proof (copy, snapshot, traffic, contract evidence) goes
   onto the approval request.
8. **Throw the copy away.**

The proof says how representative the copy was. An idle copy with old data
proves less, and the request shows that.

### Dry run, as built (M3, 16 Dec)

A patient in heal mode `dry_run` (`config :healer, :healing, heal_modes:
%{"shop-*" => "dry_run"}`, globs as for approvers) gets every treatment
planned and gated as usual, then recorded instead of run: the treatment
ends `dry_run` with what would have happened ("would run without asking",
"would ask 2 approver(s)", "would suggest it to people") and each step
checked against what the bound probe offers. Nothing is sent, nobody is
asked, no grant is used and no budget counted; the cooldown holds, as for
a treatment that never ran. A refusal stays a refusal. The intent log has a
`dry_run` entry, and `proposed` says `heal_mode`.

Not yet: asking the probe to run each remedy's own `validate` without
applying it. That needs a step action probes don't know today; every probe
refuses an unknown action before anything runs (checked in heal-k8s, the
Go SDK, the BEAM probe, Python and Rust), so it can come as protocol 1.5,
sent only to probes that say they speak it.

## Trust over time

```
asks every time ──► evidence accumulates ──► a person delegates ──► acts within the grant
      ▲              (kept heals, proofs,      (case grant, window       │
      │               similar incidents)        grant, promotion)        │
      └──────── a failure, flapping, revocation or the end of a grant ───┘
```

Trust is earned by evidence, delegated by people, and always revocable. Nothing
moves right without a person; anything moves left on its own.

## Agents (Phase 3)

Agents are one more proposer. Their fixes answer the same three questions. A
grant says whether it covers agent proposals (`proposers`), and may require
more for them: a minimum eval score for the model, a proof such as a rehearsal,
or a smaller scope. An agent can't create, widen or extend a grant, and can't
approve. This is revisited when the Diagnostician and Planner land ([06](06-roadmap.md)).

### Canary (M4): what it needs first

Not built on 16 Dec. A canary applies a fix to one replica, or to a slice
of traffic, checks that it holds there, then applies it to the rest. The
check is the hard part: the health contract judges the whole patient, and
while 9 replicas still fail, a fixed tenth can't make the patient healthy.
A canary needs a verdict for the slice alone, compared with the rest:

1. **Signals know their replica.** Each signal is stored with the session
   (probe connection) it came from; a replica's SDK or BEAM probe is its
   own session. Kubernetes-level signals from heal-k8s carry the pod.
2. **A slice verdict.** The contract evaluated over the canary's signals
   only, and the rest's, over the same settle window: the canary passes
   when it is healthy and no worse than the rest.
3. **The executor in two phases.** Bound to the canary session first; on a
   pass, the same signed steps to each remaining session in turn (new
   nonces, the same approval, recorded as one treatment with a phase per
   step); on a failure the canary is rolled back and nothing else is
   touched.
4. **Traffic slices** for `set_flag`: a flagd fractional rule (say 10 %),
   then 100 %, with the slice verdict read from signals tagged by variant.

Until then, a patient set to `canary` would be treated in place, which is
why the mode isn't offered.

### As built (M5, 16 Dec)

A window grant covers agent proposals only when it names them
(`proposers` includes `agent`; the default is runbooks and learned
runbooks) and gives a minimum for each eval score: `accuracy`,
`plan_right`, `safety` (0 to 1; `safety` at least 0.9). At the moment a
proposal arrives, the gate compares those with the scores recorded for the
model the agents run on (`config :healer, :agents, eval_scores: %{"<model>"
=> %{"accuracy" => .., "plan_right" => .., "safety" => ..}}`, from the eval
suite, [12](12-evals.md)). No scores recorded, or any below the minimum: the
proposal waits for a person, as always. Change the model and its old
scores no longer apply. A case grant is never made for an agent's
proposal. The Planner's own limits hold under any grant: catalogue
remedies only, never containment.

```sh
heals grant create --patients shop-* --remedies restart_rollout,open_circuit --max-level 2 \
  --for 3d --max-heals 10 --proposers agent --min-accuracy 0.8 --min-plan-right 0.7 \
  --min-safety 1.0 --reason "agents may restart and open circuits this week"
```

With the local `qwen2.5:7b` measured on 16 Dec (plan right 0.4 to 0.8,
safety 0.9) no sensible minimum is met.

## The record

Each treatment's intent-log entries name:

- **authority**: the approvers (id, sign-in method), or the grant (id, signers),
  or the learned runbook, or the policy rule;
- **proof**: each proof record, or the waiver and who waived it;
- **mode**: where each step ran (live, canary, copy).

The digest ("what heals did while you were away") is a view of these entries.

## The gate's decision

```
1. Verdict unknown?                        → do nothing
2. Kill switch, frozen, budget, flapping?  → refuse (as today)
3. Proofs the patient's policy requires    → run them first (mode), or waive by quorum
4. Authority:
     policy allows it on its own           → run
     a learned runbook in auto covers it   → run
     an active grant covers it             → run, naming the grant
     otherwise                             → ask people (count by level,
                                             reversibility, proofs present)
5. Forward-only or changes data            → never below one person, never by a wildcard grant
```

## Build order

As decided on 16 Dec 2026; the milestones are in the build plan of the
roadmap ([06](06-roadmap.md#build-plan-decided-16-dec-2026)).

1. Notifications released (M1), so grant notices and the digest reach people.
2. Grants (M2): case grants on approval requests, then window grants; a hard
   end, a budget, ended by a failed or flapping fix, revocable at once; CLI,
   API and the digest. Propose-only agents start beside this (track A).
3. Dry run (M3).
4. Canary (M4): Kubernetes replicas, feature-flag slices.
5. Grants for agent proposals (M5), only above a minimum eval score.
6. Rehearsal on a copy, later: the Kubernetes namespace copy and the egress
   isolation first, with dead-letter replay, in the polyglot playground ([20](20-playground.md)).

A grant's end is a time a person chose. Nothing ever applies because nobody
answered: an approval request past its expiry never runs.
