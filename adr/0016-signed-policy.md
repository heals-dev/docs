# ADR-0016: The healing policy is a file, signed by the operator

Status: Accepted, 14 Dec 2026.

## Context

What heals may do on its own is its policy: the runbooks, which signals
count as security, each patient's autonomy mode and the quiet period. Until
v0.1.1 these were compiled into the healer, so a released image (Compose,
Helm, the air-gapped bundle) couldn't be given its own runbooks or security
rules without a rebuild. Policy is also the most valuable thing to tamper
with: whoever changes it changes what heals does in production.

## Decision

- **A file.** The healer reads its policy from one JSON file,
  `HEALS_POLICY_FILE` (`/etc/heals/policy.json`), validated as strictly as
  the compiled-in config (same runbook checks, fixed whitelists, unknown
  keys refused). A bad file stops the healer at start. A key the file names
  replaces the compiled-in value; built-ins (the smoke runbook, learned
  runbooks, the kill switch) stay.
- **Signed by the operator.** The healer takes the file only with a valid
  ML-DSA-87 signature (`policy.json.sig`) from the operator's policy key,
  whose public half it pins (`HEALS_POLICY_PUBKEY`). There is no setting
  that accepts an unsigned file. The private half stays with the operator,
  like the CA key (`heals init` makes it in `ca/`), and is never mounted
  into the healer. The signed message carries a context
  (`heals-policy-v1`), and the key is separate from the healer's
  step-signing key, so neither kind of signature passes for the other.
- **Recorded.** Each load writes a `policy_loaded` intent-log entry with
  the file's SHA-256 and the signing key's; `heals doctor` shows both, so
  the record says which policy was in force at every heal.
- **Reloadable.** An approver with the `policy_reload` role can have the
  healer read the file again (`heals policy reload`). It verifies and
  validates first, applies all of it or none, refuses a different key (a
  new key needs a restart), keeps the old policy on any failure, and logs
  both outcomes.

## Consequences

- Compose and Helm users set runbooks and security rules without
  rebuilding; changing them is edit, `heals policy sign`, reload (or
  restart).
- Neither database access nor a write to the healer's configuration is
  enough to change the policy on Kubernetes, where the public key sits in a
  Secret apart from the policy's ConfigMap. On a single Compose host, both
  sit in the same folder: there the signature protects as well as write
  access to that folder is controlled. The docs say so.
- Compose mounts each file on its own, and a replaced file isn't seen
  inside the container, so Compose takes a new policy with a restart.
  Reload works on Kubernetes.
- The playground, the cookbooks and the skills move from config pushed over
  rpc to the signed policy file.
