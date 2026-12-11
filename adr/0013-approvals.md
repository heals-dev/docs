# ADR-0013: Approvals that reach people

- Status: Accepted
- Date: 2026-12-12

## Context

The policy gate sends level 3 and 4, irreversible, operator-proposed and
learned treatments to people ([05](../05-safety-and-guardrails.md),
[19](../19-learning.md)). Until now the only way to answer was
`Healer.Healing.approve/1` in the healer's shell, with a free-text name, one
approval for everything, and no expiry. A request has to reach the people who
can answer it, through tools they already use, without the approval path
becoming the easiest way to make heals act. Options were written up in
[18](../18-approvals-and-heal-modes.md).

## Decision

1. **One approval request per waiting treatment, bound to its exact steps.**
   A SHA-384 hash of the treatment id, patient, executor, level and steps;
   an answer names the hash it was shown. A changed plan (steps, or the
   runbook edited or retired) voids the request.
2. **Nothing applies because nobody answered.** A request expires (30 min by
   default) and its treatment never runs; a later proposal starts again under
   the usual cooldown and budgets.
3. **Named approvers with roles per patient glob** (`approve`, `deny`,
   `kill_switch`), **distinct people**: by default one for reversible, two
   for forward-only and level 4, set per patient. The proposer can't approve
   their own proposal; nobody counts twice; any approver of the patient may
   deny, with a reason.
4. **The same rules for every channel**, decided in one process
   (`Healer.Healing`), which re-runs the gate's checks before the last
   approval starts the treatment. Every answer goes to the intent log first.
5. **Channels behind one behaviour** (`Healer.Approvals.Channel`), several on
   at once. Built: the approvals API with the `heals` CLI (pull, personal
   tokens), webhooks (signed deliveries out, a signed callback in), and IEx.
   Chat, email, a console inbox and a FIDO/biometric gate are later channels
   behind the same interface.
6. **Personal tokens stored as PBKDF2-HMAC-SHA-384 hashes** (OTP `:crypto`,
   no native dependency), issued and revoked by a Mix task, checked on every
   request. Identity methods are pluggable, so OIDC maps an outside identity
   to the same approver records next.
7. **A webhook relays a named person's decision; it is never an approver.**
   The callback is signed with its own secret over every field, fresh within
   5 minutes, single use (nonces in Postgres), and counts only for an
   approver who opted in to that webhook and holds the role. A request that
   needs two approvals needs one from someone signed in to the healer itself.
8. **The approvals API is its own listener**: TLS with the heals profile or
   loopback only, rate-limited per address and per token, byte-capped.
9. **The CLI is an escript on OTP alone**, verifying TLS against a pinned CA,
   reading the token from a file or the environment, never argv.

## Consequences

- `Healer.Healing.approve/2` needs `by:` to name an approver who exists and
  holds the role; `deny/2` is new. Scripts that approved as "operator" must
  create that approver.
- A treatment someone proposes needs someone else to approve it.
- Learning candidates need an `approved` entry naming its approvers
  (`approvers`), so treatments approved before this change don't become
  candidates.
- Treatments have three more end states: `denied` by a person, `expired`,
  `void`. They count for the cooldown from when they ended.
- An incident with a pending request gets no new proposal.
- Five new tables, an additive migration. Old requests are kept; retention
  is a later job.
- Anyone who can write the healer's database can create approvers and
  tokens, as they can already write runbooks: the database role is the
  healer's alone.
