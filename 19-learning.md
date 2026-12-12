# 19 — Learning down the ladder

Phase 4. Every rung of the healing ladder should leave knowledge for the rung
below ([01](01-brainstorm.md)): a fix a human (later, an agent) worked out
should become a runbook, so the next time it costs nothing. This page covers
what was built, how it works, the operator's commands and the security rules.
Decision record: [ADR-0012](adr/0012-learning-down-the-ladder.md). Code:
`apps/healer/lib/healer/learning*` in heals-dev/app.

Everything here is deterministic. Phase 3's agents don't exist yet, so no
model writes or decides anything; the places where they will plug in are
marked as seams.

## The parts

| Part | Module | What it does |
|---|---|---|
| Operator proposal | `Healer.Healing.propose/3` | A human proposes a treatment for an open incident no runbook treats. Same policy gate; it always waits for approval. The seam where the Planner (Phase 3) will propose too |
| Scribe | `Healer.Learning.Scribe` | When an incident closes, writes an immutable post-incident report |
| Candidates | `Healer.Learning.Candidates` | A kept, human-approved treatment becomes a runbook candidate. Only a human promotes or rejects it |
| Learned runbooks | `Healer.Learning.Library`, `Healer.Healing.Runbooks.all/0` | Runbooks in the database, matched after the config runbooks |
| Track | `Healer.Learning.Track` | Every runbook's record; graduation to `auto` (opt-in) and demotion to `assist` |
| Similar | `Healer.Learning.Similar` | Past incidents like this one, and how they ended; advisory only |
| Operator surface | `Healer.Learning`, `mix healer.learning` | List, promote, reject, retire, records, reports, similar |

`Healer.Learning.Server` runs it: one process, one event at a time, driven by
telemetry (`[:healer, :treatment, :finished]` from the healer,
`[:healer, :incident, :closed]` from each incident).

## How it works

```
incident, no runbook ──► operator: Healing.propose(incident, steps, by: "alice")
                              │ policy gate (auto becomes approve: operator_proposed)
                              ▼
                         Healing.approve(id, by: "alice") ──► executor ──► verified
                              │
                 kept ────────┴──────── rolled back / frozen ──► nothing learned
                   │
                   ▼
   Candidates.record: approved by a human? not from a runbook? every sender
   of the incident one of the treatment's senders? all steps applied?
                   │ yes
                   ▼
   candidate (trigger = exact patient, kind, source, subject; steps; executor; senders)
                   │
      human: promote(candidate, by: "bob")      human: reject(candidate, by: "bob")
                   │
                   ▼
   learned runbook, state assist ──► next identical incident: proposed by the
                                     runbook, the gate decides, then approve
                                     (learned_assist) ──► a human approves
                   │
   Track after every run:   n kept in a row (if allowed) ──► auto
                            2 of the last 5 not kept     ──► back to assist
```

### Operator proposals

`Healer.Healing.propose(incident_id, steps, by: who, executor: ..., senders: ...)`.
Steps are given as in a runbook (`%{remedy: "reset_cache", params: %{}}`),
at most 8, params at most 4 KiB of JSON each. `executor:` and `senders:` take
the same values as a runbook's and default to the patient's own probe. The
incident must be open, and the patient must have no treatment in flight. The
treatment is bound to a session of the executor's kind and goes through the
policy gate like any other; then `Policy.tighten/2` turns an `auto` decision
into `approve` (`operator_proposed`): a proposal is never its own approval.
The treatment row records `origin: "operator"` and `proposed_by`.

`Healer.Healing.approve(id, by: who)` now records who approved (default
`"operator"`).

### The Scribe

When an incident closes, and no treatment of it is in flight (otherwise when
that treatment ends), the Scribe writes one report per incident
(`incident_reports`):

- the incident: patient, fingerprint, kind, source, subject, severity, first
  and last seen, closed;
- signals: total, by kind, by sender (the 20 biggest);
- each treatment (at most 20): runbook or operator, decision and why, level,
  steps with reversibility and outcome, approvals (who, when, intent seq)
  and the verification verdict (both read from their own intent entries,
  however many others the treatment has), the outcome (`kept`, `rolled_back`, `frozen`,
  `denied`, `not_run`), the advice it carried, and its intent log entries
  (seq, event, hash; at most 50, and the Markdown says when there were more);
- the report's outcome: `frozen` if any treatment froze the patient, else the
  latest treatment that ran, else `denied`/`not_run`, else `untreated`;
- up to three similar past incidents.

The database refuses to change or delete a report (a trigger, like the intent
log's). One column is the exception: `summary`, empty, kept for an
agent-written summary, may be set once (`Healer.Learning.summarize/2`).

On start, the server writes reports for incidents closed in the last 7 days
without one: incidents closed while the healer was down. Every treated one
comes first, in batches of 100, then at most 100 untreated ones, so a flood
of untreated incidents can't keep a treated one from its report.

`Healer.Learning.report(incident_id)` renders a report as Markdown: a header,
a timeline, signal tables, one section per treatment with its steps table
and intent log references, similar incidents, and the summary.

### Candidates

A finished treatment becomes a candidate, or adds evidence to one, only if
all of these hold:

1. It was **kept** after verification.
2. A human **approved** it (an `approved` entry in the intent log).
3. **No runbook proposed it** (`origin` is not `runbook`). A runbook's own
   runs go to its record; a candidate would only copy it. Today that means
   operator proposals; in Phase 3, the Planner's.
4. **Every sender** of the incident's signals is one of the treatment's
   `senders` (as `Runbooks.allows?/3` reads them). One signal from anyone else
   and nothing is learned. An incident with no signals teaches nothing.
5. The incident isn't an overflow incident, and every step was applied.

The candidate's trigger is the incident's exact patient, kind, source and
subject (equivalent to its fingerprint). Its steps and params, `executor`
and `senders` are copied from the treatment as stored, never widened. There
is one candidate per trigger, steps and scope: another kept treatment adds
its incident to the evidence (the newest 20) and counts it. A rejected
candidate stays rejected; a promoted one takes no more evidence (its
runbook's record does). A patient has at most 20 pending candidates
(`max_pending_per_patient`).

Recording a candidate writes `candidate_recorded` to the intent log.

### Promotion, rejection, retirement

Only a human, through `promote/2`, `reject/2` or `retire/2` with
`by: "<name>"`. No code path promotes on its own; `by` must be a non-empty
name (capped at 64 bytes) and can't be `heals`, the name automatic changes
are signed with. Each writes the intent log first: `runbook_promoted` (who,
the candidate, the runbook name, trigger, steps, executor, senders, state),
`candidate_rejected` (who, an optional reason) or `runbook_retired`.

A promoted runbook (`runbooks` table) is `origin: "learned"`, named
`learned/<patient>/<kind>/<hash>` (patient and kind reduced to letters,
digits, `.`, `_`, `-`; the hash over trigger, steps and scope), and starts in
`assist`. A name a config runbook has is refused.

### Learned runbooks in the healing loop

`Healer.Healing.Runbooks.all/0` gives the config runbooks first, in order,
then the database runbooks in `assist` or `auto` (at most 1000). Config
runbooks win: a database runbook with a config runbook's name is ignored, and
a config runbook that matches an incident is chosen before any learned one.

A learned runbook matches its trigger exactly: patient, kind, source and
subject must be equal (no subject matches only an incident without one), and
its params are used as stored, not filled from the incident. Its `senders`
still decide whether an incident's signals may trigger it, and its executor
still decides which session runs it.

The policy gate decides as for any runbook, then `Policy.tighten/2`, which
only ever turns `auto` into `approve`:

| Proposal | Gate says `auto` | Becomes |
|---|---|---|
| Operator (`origin: "operator"`) | auto | approve, `operator_proposed` |
| Learned runbook in `assist` | auto | approve, `learned_assist` |
| Learned runbook in `auto`, level 3+ or a forward-only step | auto | approve, `learned_needs_approval` |
| Anything else | auto | auto |

`approve`, `suggest` and `deny` pass through unchanged. Budgets, flapping,
frozen patients, the kill switch and autonomy modes apply as before.

The cache of database runbooks is cleared by every change made through
`Healer.Learning`, and reloaded after `cache_ms` (5 s) in any case, so a
change made by `mix healer.learning` in another OS process is seen within
5 s.

### Records, graduation and demotion

`Healer.Learning.runbooks/0` lists every runbook, config (`origin: human`)
and database, with runs (treatments that ended), kept, rolled back, failed
(rollback failed or interrupted), the success rate and the last five
outcomes. It is computed from the `treatments` table, the one source, so
counts can't drift and config runbooks have a record too.

After each run of a learned runbook:

- **Graduation** to `auto` only if the operator allows it:
  `config :healer, :learning, auto_after: 5` (default `nil`: never). It
  needs `auto_after` runs in a row since the runbook's last change of state,
  all kept, all level 2 or less, every step reversible. Written to the intent
  log as `runbook_graduated`, signed `heals`.
- **Demotion** to `assist` when 2 (`demote_after`) of its last 5
  (`demote_window`) runs were not kept. Written as `runbook_demoted`, logged
  as a warning. Counting for a new graduation starts again from there.

### Similar incidents

`Healer.Learning.similar(incident | incident_id | text, limit)`, best first:

| Tier | Match | Score |
|---|---|---|
| `fingerprint` | same patient and fingerprint | 1.0 |
| `trigger` | same patient, kind and source, another subject | 0.8 |
| `text` | Jaccard over the lower-cased words of kind, source and subject, any patient | 0.7 × similarity (similarity ≥ 0.3) |

Each result carries the incident's outcome (its latest treatment's).
Bounded: incidents first seen in the last 30 days, tiers 1 and 2 at most
`limit` rows, tier 3 over the 500 most recent incidents, a 2 s timeout per
query, `limit` at most 20, text input cut to 1 KiB and 64 words.

`pg_trgm` is available in the dev and test Postgres (17, not installed). It
isn't used: managed databases may not offer it, and a bounded scan in Elixir
is enough for one healer. It can replace tier 3 later.

**Advisory only.** When the healer proposes a treatment it asks
`Healer.Learning.advice/1` for the most recent similar incident of the same
patient (tier 1 or 2) that was treated, asking for treated incidents only,
so newer untreated incidents with the same fingerprint can't hide it, and records a sentence such as
"a similar incident (bab1bc28, same fingerprint) was rolled back last time"
in the treatment's `advice`, the `proposed` intent log entry, the log and the
report. The gate never reads it, so it can never allow more. A failure to
compute it never stops a proposal.

**Agent tool.** `Healer.Learning.similar_incidents(text, limit)` is the
future `similar_incidents(text)` tool of [02](02-architecture.md): read-only,
bounded, plain JSON-ready maps.

## Operator commands

```sh
mix healer.learning candidates [pending|promoted|rejected]
mix healer.learning promote <candidate-id> --by <name>
mix healer.learning reject <candidate-id> --by <name> [--reason <text>]
mix healer.learning retire <runbook-name> --by <name>
mix healer.learning runbooks
mix healer.learning report <incident-id>
mix healer.learning similar <incident-id | text...> [--limit n]
```

The Mix task starts only the database connection and an intent log writer,
so it runs next to a healer. Every intent log append now takes a Postgres
advisory lock while it reads the head and writes the next entry, so two
writers in different OS processes take turns instead of colliding on a seq.
A release has no Mix: in its remote shell use the same functions
(`Healer.Learning.promote/2`, ...) or `Healer.Learning.CLI.run(argv)`.

To propose: `Healer.Healing.propose/3` in IEx. A proposal is answered like
any approval request ([18](18-approvals-and-heal-modes.md)): `heals approve`,
a webhook, or `Healer.Healing.approve/2` with `by:` a named approver, who
can't be the proposer.

## Security rules

heals is the most privileged system it watches; what it learns must not
become a way in.

1. **Nothing learns from untrusted senders.** A candidate needs every sender
   of the incident to be one of the treatment's senders; signals alone never
   make one.
2. **Only kept treatments teach.** Rolled back, frozen, denied or never-run
   treatments never become candidates, and neither does one no human
   approved: the `approved` intent log entry must name its approvers
   (`approvers`), real approver ids, never `heals`.
3. **Promotion is always human.** `by:` is required, can't be `heals`, and is
   written to the intent log with what was promoted. Graduation is off by
   default, and when on it never applies to level 3+ or forward-only
   remedies; the gate re-checks that on every run.
4. **Scope is never widened.** A learned runbook's trigger is exact, its
   params are fixed, and its `executor` and `senders` are the treatment's.
5. **Peer strings are bounded and quoted.** Every string a probe or ingest
   sender could have supplied is capped in bytes (`Healer.LogText.cap/2`)
   before it is stored in a report or candidate; log lines quote it
   (`Healer.LogText.quoted/1`); Markdown sets it in a code span with
   backticks, pipes and control characters replaced; runbook names keep only
   safe characters.
6. **Everything is bounded.** One candidate per trigger, steps and scope, 20
   pending per patient, 20 evidence ids; one report per incident with capped
   lists; at most 1000 database runbooks loaded; similar-incident queries
   limited by window, rows, scan and timeout; the startup sweep writes the
   treated incidents' reports in batches of 100 and at most 100 untreated
   ones.
7. **Audited.** `candidate_recorded`, `runbook_promoted`,
   `candidate_rejected`, `runbook_retired`, `runbook_graduated` and
   `runbook_demoted` are intent log entries in the HMAC chain.

For the operator:

- **Database write access is runbook authorship.** Learned runbooks live in
  the `runbooks` table. Anyone who can write the healer's Postgres can add or
  change one, and a learned runbook in `auto` runs low-level reversible steps
  without approval. Give the healer's database role to the healer only.
- **Similar incidents span every patient.** `similar/2` searches incidents of
  all patients, which is fine for an operator. Before Phase 3 gives it to an
  agent that acts for one patient (`similar_incidents/2`), it must be scoped to
  that patient.


## Configuration

```elixir
config :healer, :learning,
  enabled: true,                 # off in tests unless a test turns it on
  auto_after: nil,               # graduation off; 5 is reasonable when enabled
  demote_window: 5,
  demote_after: 2,
  cache_ms: 5_000,               # database runbooks cache
  max_pending_per_patient: 20,
  similar: [window_days: 30, scan: 500, min_score: 0.3, timeout_ms: 2_000]
```

## Data

Additive migration `20261211000007_learning`:

- `treatments`: `origin` (`runbook` | `operator`), `proposed_by`, `advice`;
  indexes on `(runbook, inserted_at)` and `incident_id`.
- `incident_reports`: incident, patient, fingerprint, outcome, `report`
  (JSON), `summary`, written_at; unique per incident; immutable by trigger
  except setting `summary` once.
- `runbook_candidates`: trigger, steps, `steps_hash`, executor, senders,
  level, reversible, state (`pending` | `promoted` | `rejected`), kept count,
  evidence, who decided and when, the runbook it became; unique per trigger
  and steps hash.
- `runbooks`: name (unique), trigger, reason, steps, executor, senders,
  origin (`learned` | `human`), state (`assist` | `auto` | `retired`), the
  candidate, who promoted it, `state_changed_at`. Counts are not stored:
  they come from `treatments`.

## Not built yet

- Agent-written summaries and agent-proposed treatments (Phase 3): the seams
  are `summary` and `Healing.propose/3`.
- Database runbooks written by hand (`origin: human`) and editing a learned
  runbook: config runbooks cover the first; retire and promote again for the
  second.
- Runbooks broader than one trigger (a learned runbook for `patient: :any`
  or any subject). Deliberately not learned automatically.
- Turning a repeated L2 runbook into an L1 reflex in the probe.
- A console page for candidates and reports (Phase 5).
