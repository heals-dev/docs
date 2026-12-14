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

## Addendum: OIDC sign-in for approvers (2026-12-12)

Built on app branch `oidc` ([18](../18-approvals-and-heal-modes.md), "OIDC
sign-in").

1. **OIDC is an identity method, not a channel.** `Healer.Approvals.OIDC`
   sits next to personal tokens in `identities:`; the API takes a verified
   ID token as the bearer, and the same approver records, roles and rules
   apply. Webhook-relayed answers are unchanged: they still need approvers
   who opted in.
2. **JOSE on OTP alone.** A small verifier (`Healer.Approvals.OIDC.JWT`) on
   `:public_key` and `:crypto`: RS*, PS*, ES256/384/512 and EdDSA; `none`,
   `HS*` and keys carried in the token's header are refused whatever the
   configuration. We chose this over `jose` or `joken`: verification is the
   only operation we need, the library surface (JWE, HS*, header keys) is
   the part we would have to turn off, and the healer's dependencies stay
   what an air-gapped operator can audit. It is tested against a local fake
   provider with real keys of every kind.
3. **Keys only from the issuer's discovery and JWKS**, over verified TLS 1.3
   (pinned CA optional), cached with a TTL, refetched on an unknown `kid` at
   most once a minute per issuer by one process, bounded in size, kept up to
   24 hours when the provider is down.
4. **Identities map; they never create.** An explicit issuer+subject link
   per approver (`mix healer.approvers oidc`), or, if configured, a verified
   email in allowed domains equal to the approver's id. Roles from groups are
   off by default; configured per group and patient glob, they add to an
   existing approver's roles for one request and are never stored.
5. **The CLI signs in with the device authorization grant** (RFC 8628): no
   browser or listener on the machine running `heals`. The session is a 0600
   file, refreshed when a refresh token allows. The authorization code flow
   with PKCE is deferred; the healer's claim checks already take a nonce
   for it.
6. **The intent log records how each answer was signed in**: the token's
   credential id, or the OIDC issuer and subject.
7. **Proven against a real provider.** Besides the in-test fake provider,
   the demo runs Keycloak 26.8 in Docker (pinned by digest, loopback only,
   throwaway realm and credentials) through the device flow, subject and
   email mapping and group roles. SAML-only organisations are served
   through an OIDC broker (such as Keycloak brokering SAML), not by SAML in
   heals.

Consequences: issuing a personal token no longer revokes an approver's other
credentials (only older tokens); `revoke` revokes tokens and OIDC links. A
provider whose signing key is compromised can sign in as any linked
identity, within those approvers' roles and never past the rules; that is
the trust every app of that provider already places in it.

## Addendum: queued approvals (2026-12-14)

Built on app branch `sec-followups` ([18](../18-approvals-and-heal-modes.md),
"Busy executor").

An approval that completes a request while the patient's executor is busy
with another treatment is recorded and queued; before, it was refused
(`policy:busy`) and lost. Decisions 2 and 4 still hold. The request stays
pending and expires at its usual expiry, and the gate's checks run when the
treatment starts. A refusal at that point voids the request, so an approval
never waits out a kill switch or a freeze to run later. At most 3 queued
requests per patient. The queue lives in the database (an `approval_queued`
intent log entry on a pending request), so a restart keeps it.
