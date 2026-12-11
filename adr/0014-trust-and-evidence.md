# ADR-0014: Trust and evidence as one model

- Status: Proposed
- Date: 2026-12-12

## Context

heals has built approvals by people (ADR-0013), learned runbooks (ADR-0012) and
health contracts (ADR-0006). More ways to decide are coming: delegated
approvals (grants), heal modes (dry run, canary), and proof before apply
(rehearsal on a copy). Built one by one, each would grow its own rules and its
own exceptions in the policy gate.

## Decision

- Every treatment answers three questions: **who decides** (authority), **on
  what evidence** (proof), **where it is applied** (heal mode). The policy gate
  is the only place that combines them, with one decision rule
  ([22](../22-trust-and-evidence.md)); the intent log records all three.
- **Authority** is a person's approval, a **grant** a person signed (a case
  grant offered while approving, or a time-boxed window grant), a learned
  runbook that graduated, or the policy alone. Grants are scoped, time-boxed,
  budgeted, end at the first failure, are revocable at once, and can only be
  created, widened or extended by people with the approvals the riskiest
  covered fix needs.
- **Evidence** is the verdict, history, and signed proofs from dry run, canary
  or rehearsal. Proof can lower the number of approvers, never below one person
  for forward-only or data-changing fixes; a quorum may waive a required proof,
  on the record.
- **Heal modes**: in place (default, and right for a service that is down), dry
  run, canary, rehearse. A rehearsal copy never has real egress.
- **Agents** are one more proposer under the same rules; grants say whether
  they cover agent proposals.

## Consequences

- One gate rule to test and audit instead of one per feature.
- Grants and proofs need new records, and the approval request grows `proof`
  and `grant` fields.
- Rehearsal needs snapshot adapters per stack; stacks without them get dry run
  and canary only, and the request says so.
- Trust earned over time is visible and reversible: nothing becomes more
  autonomous without a person, and anything falls back on its own.
