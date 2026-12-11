# ADR-0012: Learning down the ladder: human-promoted, exact, deterministic

- Status: Accepted
- Date: 2026-12-11

## Context

The healing ladder ([01](../01-brainstorm.md)) expects each rung to leave
knowledge for the rung below: a fix worked out by a human or an agent should
become a runbook. Phase 4 builds that. Phase 3's agents don't exist yet, and
heals is the most privileged system it watches: anything it learns becomes
something it will do on its own, so learning is a way in if an attacker can
steer it (a flood of signals, a sender that shouldn't count, a rolled-back
"fix").

## Decision

1. **Deterministic, no model.** The Scribe's reports, candidates, records and
   similar-incident lookup are built from what the healer recorded. Seams for
   Phase 3: a report's `summary` (set once) and `Healer.Healing.propose/3`,
   through which an operator, and later the Planner, proposes a treatment.
2. **Candidates only from kept, human-approved treatments that no runbook
   proposed**, and only when every sender of the incident is one of the
   treatment's senders. Never from signals alone, never from a rolled-back
   or frozen treatment.
3. **Promotion only by a human**, named, written to the intent log. A
   learned runbook starts in `assist`: every run waits for approval.
4. **Learned runbooks are exact.** The trigger is the incident's patient,
   kind, source and subject; params are fixed; `executor` and `senders` are
   the treatment's. Config runbooks match first and win on names.
5. **Graduation to `auto` is opt-in** (`learning: [auto_after: nil]` by
   default), after N kept runs in a row, never for level 3+ or forward-only
   remedies. Demotion to `assist` after 2 of the last 5 runs weren't kept. The
   policy gate stays authoritative: `Policy.tighten/2` can only turn `auto`
   into `approve`.
6. **Similar incidents are advisory only**: recorded with a proposal and in
   reports, never read by the gate. Text similarity is a bounded token
   Jaccard in Elixir, not `pg_trgm`, so no database extension is required.
7. **Records come from the treatments table**, not stored counters, so config
   and database runbooks are tracked the same way and counts can't drift.
8. **Reports are immutable** in the database (trigger), like the intent log.

## Consequences

- The first time a failure is fixed, a human does it twice: proposes and
  approves. Every later identical incident is proposed by the learned runbook
  and still needs one approval until the operator enables graduation.
- Learned runbooks are narrow: an incident with another subject doesn't match.
  Broader runbooks stay hand-written config.
- A Mix task can write to the intent log next to a running healer; appends now
  take a Postgres advisory lock.
- The healer has three more tables and three more treatment columns; the
  migration is additive.
