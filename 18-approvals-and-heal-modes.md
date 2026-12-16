# 18 — Approvals and heal modes

Status: **approvals are built** (app branch `approvals`, ADR
[0013](adr/0013-approvals.md)): requests, approvers with roles and personal
tokens, the approvals API, the `heals` CLI, webhooks with a signed callback,
and IEx, all behind one channel interface. **OIDC sign-in for approvers is
built** (app branch `oidc`, ADR 0013 addendum): `heals login` with the device
flow, and the API accepting a verified ID token next to personal tokens.
**Heal modes (part 2) are still a proposal.**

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
| **Exact steps** | A request is bound to a SHA-384 hash of the treatment id, patient, executor, level and steps (remedy, params, reversibility), keys sorted. An approval names the hash it was shown; another hash is refused (`stale_steps`). If the treatment's steps no longer match, or its runbook now gives another plan (edited or retired), the request is **void** and the treatment never runs. The runbook is filled again for the namespace the treatment was planned for, so a signal from another namespace doesn't void it |
| **Distinct people** | `required` approvals from distinct approvers, each with the `approve` role for the patient. Nobody counts twice; the proposer can't approve their own proposal. An approval counts only while the credential it was given with is unrevoked and was given after the approver's and the credential's last revocation, so a stolen token's approval stops counting when the token is replaced or the approver revoked |
| **Deny** | Any approver with a role for the patient may deny, with a reason, also after approving it themselves. One denial ends the request; the treatment never runs |
| **Relayed answers** | An answer relayed by an integration (a webhook callback) counts, but a request needing two or more approvals needs at least one from someone signed in to the healer itself (API token or IEx) |
| **Nobody answered** | A request past its expiry is `expired` and its treatment never runs. **Nothing ever applies because nobody answered.** A still-degraded patient gets a fresh proposal with fresh evidence, after the cooldown, within budgets |
| **Gate again** | The approval that completes a request re-runs the gate's checks (frozen, budgets, verdict, the probe still offering the steps). If they refuse, nothing is recorded and the request stays pending |
| **Busy executor** | If the patient's executor is busy with another treatment (applying it, or in its settle window), the approval that completes a request is recorded and queued. The API answers `200` with `state: "queued"`; the request stays pending, with an `approval_queued` entry in the intent log. When a treatment of the patient finishes, and at each sweep, the healer checks each queued request again, in order: still pending, in time, the same plan, its approvals still counting, then the gate. It starts if they pass. It waits while the executor is still busy. It expires at its usual expiry, so nothing runs on an approval past its time. If the gate refuses for another reason (kill switch, frozen, budget, verdict), the request is void, with the reason. Anyone may still deny it. At most 3 queued requests per patient (`max_queued_per_patient`); past that the approval is refused (`409 queue_full`) and nothing is recorded |
| **Audited first** | Every request, answer and state change is an intent log entry written before it takes effect: `approval_requested`, `approval` (one yes: who, channel, steps hash, reason), `approval_queued` (the last yes, waiting for a busy executor), `approved` (all approvers), `approval_denied`, `approval_expired`, `approval_void` |
| **Bounded** | 20 pending requests per patient and executor, 200 per sender, 1000 in all; past that a treatment that needs people is denied `approval_queue_full`, never left waiting unseen. Per executor, so a patient's own app can't fill the room that the operator probe's treatments of it need, and a person's proposals have their own room. A sender's room is shared fairly between its patients, and a patient's between the senders charged: at the cap, a party holding less than the cap divided by the number of parties holding requests is still admitted, up to twice the cap, so the largest holders are refused first |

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
  `lift_freeze`: see the patient's security freeze and lift it, so its
  treatments may run without people again (apart from `approve`: who
  answers one request needn't be who ends the freeze).
  `kill_switch` (scope `*`): turn the healer's kill switch on or off.
- **Relays**: the webhooks allowed to relay this person's answers. Empty by
  default: a webhook can't answer for someone who didn't opt in. A relayed
  approval counts only while the webhook is still in the list and the
  webhook channel is on, so removing a relay voids what it relayed on
  pending requests.
- **Personal tokens**: `heals_<24 hex>_<43 base64url>`, 32 random bytes. The
  healer stores only a PBKDF2-HMAC-SHA-384 hash (16-byte salt, 210,000
  iterations) and compares in constant time. A token is printed once; a new
  one revokes the old; revoking or disabling works on the next request.
  `revoke` and `disable` record the time, and `save` and `oidc` keep it:
  approvals given before it don't count, and OIDC tokens issued before it,
  or within `skew_s` (60 s) after it, are refused, also after the approver
  is restored or relinked: an identity provider's clock may run that far
  ahead of the healer's. A webhook callback counts only if it was signed
  more than the callback skew after that time, also when it arrives after
  the approver is restored. An API approval with no credential (recorded
  by an older healer while the migrations ran) doesn't count; OIDC by email
  records `"email"`. Revoking an id that doesn't exist is refused
  (`not_found`). An upgrade repair sets each approver's time, and its
  credentials', from the newest revoke or disable in the intent log, also
  for one restored before the upgrade.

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
(`:approvals, identities:`) for the approver behind a bearer token: personal
tokens (`Healer.Approvals.Approvers.Token`) and OIDC
(`Healer.Approvals.OIDC`). Each says which credential it was (the rate limit
key) and how the person signed in (what the intent log records). Whatever the
method, the same approver records, roles and rules apply.

### OIDC sign-in

An approver can sign in with the organisation's OpenID provider (Keycloak,
Dex, Entra ID, Okta, Google, Authentik...) instead of a personal token. The
`heals` CLI gets an ID token with `heals login`; the API takes it as the
bearer and verifies it on every request (`Healer.Approvals.OIDC`).

**Turning it on.** One provider from the environment:

```sh
HEALS_OIDC_ISSUER=https://idp.example.com/realms/ops   # turns the method on, next to tokens
HEALS_OIDC_CLIENT_ID=heals-cli                         # the aud of the ID tokens
HEALS_OIDC_CA=/etc/heals/idp-ca.pem                    # optional: pin the provider's CA
HEALS_OIDC_MAP_BY=subject                              # or subject,email
HEALS_OIDC_EMAIL_DOMAINS=example.com                   # required for email
HEALS_OIDC_TOKEN_TYPES=id_token                        # or access_token (RFC 9068) with HEALS_OIDC_AUDIENCE
HEALS_OIDC_GROUP_ROLES='oncall:checkout/*=approve;admins:*=kill_switch'   # off unless set
HEALS_OIDC_GROUPS_CLAIM=groups                         # the default
```

or several in config, with roles from groups:

```elixir
config :healer, :approvals,
  identities: [Healer.Approvals.Approvers.Token, Healer.Approvals.OIDC],
  oidc: [
    providers: [
      [issuer: "https://idp.example.com/realms/ops", client_id: "heals-cli",
       ca_file: "/etc/heals/idp-ca.pem", map_by: [:subject],
       group_roles: [{"oncall-checkout", ["checkout/*=approve"]}]]
    ],
    skew_s: 60, max_age_s: 3_600
  ]
```

A bad provider (an `http` issuer off loopback, `none` or `HS*` in `algs`,
`map_by: [:email]` without domains, a missing CA file, bad group roles)
stops the healer from starting.

**What a token must be.** Every check on every request, in this order:

| Check | Rule |
|---|---|
| Shape | A compact JWS of at most 16 KiB: three base64url segments, no padding. A header with `crit`, `jku`, `jwk`, `x5u` or `x5c` is refused: keys come only from the issuer |
| Algorithm | `RS256/384/512`, `PS256/384/512`, `ES256/384/512` or `EdDSA` (Ed25519, Ed448), narrowed per provider by `algs`. **`none` and every `HS*` are refused**, whatever the configuration: an HMAC "verified" with a public key is a forgery anyone can make |
| Issuer | `iss` is a configured issuer, exactly |
| Kind | ID token: header `typ` absent or `JWT`. A JWT access token (`typ: at+jwt`, RFC 9068) only with `token_types: [:access_token]`; each is refused where the other is expected |
| Key | The key the header's `kid` names in the issuer's JWKS, of the right type and curve (`kty`, `crv`, `alg`, `use`, `key_ops` must fit); RSA at least 2048 bits. Without a `kid`, only if exactly one key fits |
| Signature | Verified with OTP `:public_key`/`:crypto`; a malformed key or signature is a failure, never a crash |
| Audience | ID token: `aud` holds the `client_id`, and `azp`, if present, is the `client_id`. Access token: `aud` holds the configured `audience` |
| Time | `exp` in the future, `nbf` and `iat` not in the future, each within `skew_s` (60 s); `iat` at most `max_age_s` (1 hour) ago, whatever `exp` says |
| Subject | `sub` a string of 1 to 255 bytes |
| Approver | The identity maps to an approver who exists and is enabled (below) |
| Nonce | For a client that sent one (an authorization code flow), the token must carry it, compared in constant time (`OIDC.validate/5`). The device flow has none; the CLI checks a nonce the provider echoes |

**Discovery and keys** (`Healer.Approvals.OIDC.Keys`). The healer reads
`<issuer>/.well-known/openid-configuration` (its `issuer` must be the
configured one exactly) and the `jwks_uri` it names, over TLS 1.3, verified
against `ca_file` if set, else the system's CAs, host name checked; plain
http only to a loopback test provider, and an https issuer's JWKS must be
https too. No redirects, 64 KiB at most, 5 s. Keys are kept in ETS and read
again after `jwks_ttl_ms` (1 hour), or when a token names a `kid` the healer
doesn't hold (the provider rotated), but at most once per
`jwks_min_refresh_ms` (1 minute) per issuer, by one process, so made-up
`kid`s can't make the healer hammer the provider. A JWKS of more than
`max_keys` (32) is refused. If the provider can't be reached, the keys held
keep working for `jwks_max_stale_ms` (24 hours) after they were fetched,
then OIDC sign-in stops (personal tokens still work).

**Mapping to approvers.** An identity never creates an approver, and never
gives roles by itself. `map_by` (default `[:subject]`), tried in order:

- `:subject`: an explicit link from issuer and `sub` to an approver,
  stored as a credential (`method: "oidc"`, `subject: "<issuer>|<sub>"`,
  at most 255 bytes; a `sub` is UTF-8 with no control characters). One
  identity belongs to one approver.
  ```sh
  mix healer.approvers oidc alice --by root --issuer https://idp.example.com/realms/ops --subject 248289761001
  ```
  `revoke` revokes the approver's tokens and links; a new personal token
  revokes only older tokens. A revoked link may be given to someone else.
- `:email`: the approver whose id is the token's `email`, lowercased, only
  when `email_verified` is exactly `true` and the domain is one of the
  provider's `email_domains`. For providers where users can't choose their
  own verified address in those domains.

**Roles from groups.** Off by default. With `group_roles`, an approver signed
in with a token whose `groups_claim` (default `groups`) lists a group also
holds that group's roles (`glob=role`, as for approvers), for that request
only: they are added to the approver's own roles, never stored, and a group
never makes anyone an approver.

**The intent log** records how each answer through the API was signed in:
`auth: {method: "token", credential: <id>}` or `{method: "oidc", issuer,
subject, via: "subject" | "email", credential}`; webhook answers say
`webhook_signature`, IEx `shell`. `GET /v1/whoami` and `heals whoami` show it
too. Rate limits are per credential: every token for the same OIDC identity
shares one bucket. An OIDC sign-in lasts as long as its token: the earlier
of `exp` and `iat` + `max_age_s`, plus the skew. The healer checks it before
the body is read and again after, so a request whose body arrives late can't
use a token, or the group roles it carried, past that time. A refused OIDC token counts as a failed attempt for the
address, like a wrong personal token, and the reason is logged (never the
token).

**`heals login`** uses the OAuth 2.0 device authorization grant (RFC 8628),
made for terminals: no browser or local web server on the machine running
the CLI, which suits jump hosts and air-gapped networks whose provider is
reachable inside them.

```sh
$ heals login --issuer https://idp.example.com/realms/ops --client-id heals-cli [--idp-ca ca.pem]
To sign in, open https://idp.example.com/realms/ops/device?user_code=WDJB-MJHT
and enter the code: WDJB-MJHT
Waiting...
Signed in to https://idp.example.com/realms/ops as alice@example.com. Session saved in ~/.config/heals/login.json (mode 0600).
$ heals approve <id>        # sends the ID token as the bearer
$ heals logout
```

It checks discovery's `issuer`, polls the token endpoint at the provider's
interval (5 s slower after `slow_down`) until the person approves, denies,
or the code expires, checks the ID token it gets as far as a client can
(issuer, audience, an echoed nonce, not expired), and saves the session: a
new file made 0600 before anything is written to it, then renamed (folder
0700). Without a personal token (`HEALS_TOKEN_FILE`, `HEALS_TOKEN`), every
command sends the session's token, refreshed with the refresh token when it
expires within a minute, if the provider gave one; otherwise `heals login`
again. `--send access_token` sends the access token instead (for
`token_types: [:access_token]`). Tokens are never printed. The provider is
reached over TLS 1.3, verified against `--idp-ca`/`HEALS_OIDC_CA` or the
system's CAs; plain http only to loopback. The client is public: no client
secret.

Provider setup: a public client (`heals-cli`) with the device grant on, the
`openid` scope (plus `email` for `map_by: :email`, a groups claim for
`group_roles`), and ID tokens signed with an asymmetric key. Run for real
against Keycloak 26.8 ([17](17-testing.md), "OIDC sign-in, live"): a public
client with `oauth2.device.authorization.grant.enabled`, and a
group-membership mapper with `full.path: false` for `groups`. Keycloak signs
with RS256 by default; set the realm to ES384 or EdDSA if you prefer.

**SAML-only identity providers.** heals speaks OIDC only; SAML is not
planned in heals itself. A broker covers SAML-only organisations: Keycloak
(or Dex with its SAML connector, or Authentik) federates with the SAML IdP
as an identity-provider broker and issues OIDC tokens to heals, mapping SAML
attributes (NameID, email, groups) to the `sub`, `email` and `groups`
claims. Everything above then applies unchanged. Two things to set at the
broker: a stable `sub` (Keycloak's user id for the brokered user, or map a
persistent NameID), and `email_verified` only if the SAML IdP really
verifies addresses, since `map_by: :email` trusts it. This was not run
here; only the OIDC side was.

**Threat model of OIDC sign-in.**

| Threat | What stops it |
|---|---|
| A forged token | Signature by the issuer's published key; `none`, `HS*` and header-supplied keys refused; key type and curve must fit the algorithm |
| A token for another app at the same provider | `aud` must hold heals' client id (and `azp` be it), or the configured audience for access tokens; access and ID tokens can't stand in for each other |
| A token from another provider | `iss` must be a configured issuer exactly; keys are only from that issuer's discovery, which must name itself |
| A stolen ID token | Sent only over TLS (or loopback); at most 1 hour old (`max_age_s`) and unexpired; rate-limited per identity; unlinking or disabling the approver takes effect on the next request. As with a personal token: one approval, within the approver's roles |
| A stolen session file | Mode 0600; the refresh token in it lasts as long as the provider lets it: revoke the session at the provider, and unlink the identity in heals |
| Someone new at the provider | Maps to no approver: refused. Groups add roles only to existing approvers, and only when configured |
| An email someone else can claim | Email mapping is off by default; on, it needs `email_verified: true` and an allowed domain |
| Key rotation, or a flood of made-up `kid`s | One refetch per minute per issuer at most, by one process; bounded JWKS size and count |
| The provider is down | Keys held keep working up to 24 hours; personal tokens always work |
| The provider or its signing key is compromised | It can sign in as any linked identity (as it can for every app it serves): within those approvers' roles, never past the rules (distinct people, exact steps, the proposer can't approve). Keep a personal-token approver for two-person requests, or pin the CA and narrow `algs` |
| A man in the middle on discovery or JWKS | TLS 1.3 verified against a pinned CA or the system's; no redirects; https JWKS for an https issuer |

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
the answer counts. A channel that isn't in `channels` neither sends nor
takes answers: a webhook callback gets `403 unknown_webhook`, the API's
approve and deny `403 channel_off`. The shell always answers, and the kill
switch doesn't depend on `channels`.

| Channel | Reaches people | Answers | Proof | Status |
|---|---|---|---|---|
| **API + `heals` CLI** | People pull pending requests | `heals approve` / `heals deny` | Personal token or OIDC ID token (Bearer; `heals login`) | **Built** |
| **Webhook** | Signed POST of each request and change, and of each freeze and lift | Signed callback relaying a named approver | HMAC-SHA-384 callback signature, fresh, single use; approver opted in | **Built** |
| **Chat notices** (Slack, Mattermost, Rocket.Chat) | A message when a request is made and when it ends, and when a patient is frozen or its freeze lifted | Not in chat: the message gives the `heals` commands | — | **Built** (`format: "chat"` webhooks) |
| **IEx** | — | `Healer.Healing.approve/2`, `deny/2` with `by:` an approver id | Shell access | **Built** |
| Console inbox | Pending requests in the console | Approve or deny after SSO | OIDC | Phase 5 |
| Chat answers (Mattermost, Slack, Teams) | Message with the summary | Buttons; the chat user mapped to an approver | Signed action token + identity mapping | Later |
| Email | Message with the summary | One-time link to a confirmation page behind SSO | Signed action token + SSO | Later |
| FIDO / biometric gate | A prompt on the approver's device | Touch or biometric on a hardware authenticator | WebAuthn assertion (exploring the owner's `human-gate`, github.com/interposed/human-gate) | Later, exploration |

Air-gapped installs: the API, CLI, webhooks to internal endpoints and IEx
need no internet. OIDC needs the provider reachable from the healer and the
CLI, which an internal one (Keycloak, Dex) is. Nothing in the approval path
calls a SaaS.

### The approvals API

A separate listener (`config :healer, :approvals_api`, default
`127.0.0.1:7490`, `Healer.Approvals.Router`):

| Request | What |
|---|---|
| `GET /healthz` | Liveness, no token |
| `GET /v1/whoami` | The approver behind the token, roles, how they signed in (`auth`), kill switch state |
| `GET /v1/approvals[?patient=]` | Pending requests the approver may see: at most 200, each patient's in turn, with `total` and `truncated`; `heals approvals` says when it shows only some |
| `GET /v1/approvals/<id>` | One request; `404` if the approver has no role for its patient |
| `POST /v1/approvals/<id>/approve` | `{"steps_hash", "reason"?}`: the hash is required |
| `POST /v1/approvals/<id>/deny` | `{"reason", "steps_hash"?}`: the reason is required |
| `GET /v1/freezes` | The security freezes in force (`patient`, `incident`, `frozen_at`) of the patients the approver holds `approve`, `deny` or `lift_freeze` for |
| `POST /v1/freezes/<patient>/lift` | `{"reason": "..."}` (required), role `lift_freeze` on the patient; recorded as `security_freeze_lifted` with who and why; `404` if not frozen |
| `GET /v1/grants`, `GET /v1/grants/<id>` | Grants of patients the approver may see; one with its `digest` (the treatments done under it) |
| `POST /v1/grants` | A window grant: `patients`, `remedies`, `max_level`, `forward_only`, `until`, `max_heals`, `proposers`, `reason`; the approve role on each patient; `201`; `awaiting_signer` when it needs two |
| `POST /v1/grants/<id>/sign` | The second signer, another approver |
| `POST /v1/grants/<id>/revoke` | `{"reason": "..."}` (required): ends it at once |
| `POST /v1/approvals/<id>/approve` with `"grant": {"until", "max_heals"}` | This approval asks for a case grant |
| `POST /v1/kill-switch` | `{"on": bool}`, role `kill_switch` |
| `POST /v1/webhooks/<id>/callback` | A webhook's signed callback (no token) |

- **Bearer**: a personal token, or an OIDC ID token when OIDC is on.
- **TLS** with the heals profile (TLS 1.3, AES-256-GCM, hybrid ML-KEM first)
  from `HEALS_APPROVALS_TLS_CERT/KEY`, or the HTTP ingest's certificate.
  Without TLS it only starts on loopback.
- **Limits**: a token bucket per remote address (10/s, burst 30) before
  anything is read, one per token (5/s, burst 20) and per webhook; wrong
  tokens are counted per address and past 10 a minute get `429`. An IPv6
  address counts by its /64 for all of these. When an address's bucket is
  empty, a request with a credential still gets a chance, once the
  credential is shown to be real: an OIDC token whose signature verifies
  against keys the healer already holds (none are fetched on this path),
  charged to its own issuer and subject; a personal token whose id is in
  the healer's in-memory set of active token ids (read at start, at most
  100,000, kept on issue, revoke and disable), so made-up ids drain nothing
  a real token needs; a callback for
  a configured webhook only if its signature holds. Each then spends its
  own bucket and is verified in full. So clients without a credential behind the
  same proxy or NAT can't lock approvers out. Failed OIDC checks past the
  address's limit are charged per approver identity and address for an
  identity that signed in since the start or that an active OIDC link
  names by subject (held in memory with the active token ids), else per
  address (`failed_proofs_per_second`, `failed_proofs_burst`), and always
  for all addresses (`failed_proofs_total_*`). With those buckets empty a
  token is still checked, `unproven_checks_at_once` (1) at a time, each
  waiting at most `unproven_checks_wait_ms` (1 s) before `429`, so forged
  tokens can't lock an approver out of deny and the kill switch; a token
  already proved isn't checked again.
  The issuers' keys are read at start. The API's buckets have a table of
  their own, so ingest senders' keys can't push them out. Bodies at most 16 KiB of JSON,
  and the body must arrive within `request_timeout_ms` (30 s) or the request
  gets `408`. At most 32 connections from one address (an IPv6 /64), at most
  100 requests a connection; an answer sent before the body was read closes
  the connection. Behind a proxy, set `trusted_proxies`
  (`HEALS_APPROVALS_TRUSTED_PROXIES`, CIDRs of addresses only the proxy
  connects from): each request then counts under its client's address from
  the forwarding header (the rightmost that is no trusted proxy), for these
  buckets and for the client's 32, held while the request is handled; the
  proxy's own connections are held only to `max_connections_per_proxy` and
  the listener's total. So one client behind the proxy can't lock
  approvers out of approve, deny and the kill switch. Without it, or behind
  a tunnel that writes no forwarding header, every client shares one
  address's 32: a proxy that less-trusted clients can reach must then limit
  connections per client and buffer each request, or one client can hold
  them all.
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
heals approve <id> [--reason "..."] [--steps-hash <hash from show>] [--full]
heals deny <id> --reason "..."
heals whoami
heals kill-switch on|off
heals freezes                                        # patients a security incident froze
heals lift <patient> --reason "..."                  # role lift_freeze
heals approve <id> --grant-for 8h --grant-heals 3    # and a case grant: act yourself next time
heals grants                                         # grants of patients you may see
heals grant show <id>                                # one, with what was done under it
heals grant create --patients shop-* --remedies restart_rollout --max-level 2 \
  --for 3d --max-heals 10 --reason "..."             # a window grant
heals grant sign <id>                                # the second signer of a risky one
heals grant revoke <id> --reason "..."               # ends it at once
heals login --issuer <url> --client-id <id>          # OIDC instead of a token file
heals logout
```

HTTPS is verified against the pinned CA file only (never the system store),
TLS 1.3, ML-KEM-1024 groups only; plain http only to loopback. The token is
read from a file or the environment, never argv, and a token file others can
read gets a warning. `approve` fetches the request, prints the steps and
their hash, and approves that hash; `--steps-hash` approves only if the
request still has the hash you saw. `--json` prints the API's answers.
Text that a probe, a sender or another approver chose (kind, source,
subject, reasons, advice) is printed quoted and cut short (64 characters,
reasons and advice 160); characters that print as nothing are shown as
`<U+XXXX>` and a run of spaces as `<N spaces>`, so such text can't look
like rows of the view. What an approval binds (patient, executor, steps)
is shown up to 2048 characters a value; `approve` refuses when any of it
would be cut, unless `--full` prints it uncut (with `--steps-hash`,
`--full` says you saw it in full), and `show` notes what it cut.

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
(waiting, in flight or due for a retry), 250 a webhook, 50 a sender within a
webhook and 25 a patient within a webhook; past them new events are dropped
and logged, which never decides anything. A sender's 50 are shared fairly
between its patients and a patient's 25 between executors (a person's
proposals apart), up to twice each, so a patient's own app can't crowd out
the notice of an operator probe's treatment of it. `https` URLs are verified (TLS 1.3,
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
the approver exists, is enabled and lists this webhook in `relays`, and the
callback was signed after the approver's last revocation; then the
usual rules: role for the patient, the patient in the webhook's `patients`,
not the proposer, not twice, the exact steps, and for two or more approvals
at least one direct approver.

**Chat.** A webhook with `"format": "chat"` posts `{"text": "..."}` to an
incoming-webhook URL, which Slack, Mattermost and Rocket.Chat take:

```json
[{"id": "oncall-chat", "format": "chat",
  "url": "https://hooks.slack.com/services/...", "patients": ["*"]}]
```

No `secret` and no callback: the URL is the secret (the file stays mode
0600), and people answer with `heals approve` or `heals deny`, which the
message names with the request id. It posts once when a request is made
(patient, security or not, how many approvals, the runbook's reason, the
incident, each step with its parameters, reversibility and level, the
deadline) and once when it ends (approved by whom, denied by whom,
expired, void), not for each approval in between. Text from outside the
healer's config (incident kind, source and subject, step parameters,
names and reasons people gave) is shown as code, with `&`, `<` and `>`
escaped and backticks replaced, so an alert label like `<!channel>` or a
link can't page a channel or reach the people on call as a link. A
message is at most 3,500 bytes, 8 steps.

**Freezes.** When a security incident freezes a patient, and when a person
lifts the freeze, every webhook covering the patient hears it: a chat
webhook as a message naming the incident and the command to lift
(`heals lift <patient> --reason "..."`), any other as a signed
`dev.heals.patient.frozen` (`patient`, `incident`: `id`, `kind`, `source`,
`subject`) or `dev.heals.patient.lifted` (`patient`, `by`, `reason`).
Receivers ignore types they don't know. Once per freeze: a patient already
frozen isn't announced again. Seen on a pilot: a real first-time egress
froze an app, and its request waited two hours because nothing told
anyone.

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
| A chat webhook's URL leaks | The holder can post to that channel, also messages that look like heals'; it can't answer (chat answers nothing) or see requests. Rotate the URL; trust only what `heals approvals` shows |
| A crafted alert label in a chat message | Quoted as code and escaped: no mention, no link, no breaking out of the quote |

## Deferred

- **OIDC, more**: the authorization code flow with PKCE and a loopback
  redirect (the nonce check is built for it); confidential clients (a client
  secret); token revocation and introspection at the provider; providers
  that only speak TLS 1.2; the kill switch entry recording the sign-in
  method (it records the approver and `api`).
- **Chat** (Mattermost, Slack, Teams) and **email**: channels behind
  `Healer.Approvals.Channel`, with signed action tokens.
- **FIDO / biometric approval** through the owner's human-gate project: an
  exploration.
- **Console inbox** with the console (Phase 5).
- Old requests are kept; a retention job is not built yet.

### Delegated approvals (grants, built 16 Dec)

Two forms of a signed, scoped standing approval: *"act yourself next time"*,
offered while approving (the same patient, trigger and signed steps, for a time
or count the approver picks), and *time-boxed grants* ("until Friday, these
patients, reversible up to level 3, at most 10 heals"). Granting needs the
approvals of the riskiest covered fix; forward-only and level 4 only when named,
with two signers; a hard end and a budget; a failed or flapping fix ends the
grant; revocable at once; no agent can create, widen or extend one; every heal
names its grant in the intent log. A grant's end is a time the signers chose;
it never turns an unanswered request into a yes. How it is built, and what a
grant never covers: [22](22-trust-and-evidence.md#grants).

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
