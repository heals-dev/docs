# 15 — Cryptography: inventory and profile

Measured against NSA's Cybersecurity Advisory **"Immediate Actions to Push
Toward Post-Quantum"** (PP-26-4956, December 2026) and the CNSA 2.0 / 1.0
suites it lists. Decision: [ADR-0010](adr/0010-cryptography-profile.md).

heals sells to regulated, sovereign and air-gapped buyers, and holds the keys
to production, so its own cryptography has to be the strongest thing in the
estate, not an exception in the customer's inventory.

## The profile

| Use | heals uses | Standard |
|---|---|---|
| TLS version | **TLS 1.3 only** | advisory §2 (1.2 only where 1.3 is impossible; both ends are ours) |
| TLS key exchange | **ML-KEM-1024** on every probe and SDK link. The healer offers the P-384 + ML-KEM-1024 hybrid (`SecP384r1MLKEM1024`, RFC 10024), then ML-KEM-1024 alone, then P-384 for clients without ML-KEM (such as a database server). Probes and SDKs offer only ML-KEM-1024 groups and never fall back to P-384 | advisory §2; CNSA 2.0 ML-KEM-1024; CNSA 1.0 P-384 |
| TLS cipher suite | **TLS_AES_256_GCM_SHA384** only | CNSA AES-256, SHA-384 |
| TLS certificates | **ML-DSA-87**, or ECDSA P-384 with SHA-384 (RSA-3072 allowed) while a PKI can't issue ML-DSA | advisory §3–4, CNSA 2.0; CNSA 1.0 |
| Treatment signatures | **ML-DSA-87** by default; ECDSA P-384/SHA-384 interim | CNSA 2.0; CNSA 1.0 |
| Probe identity | X.509 client certificates with a SPIFFE URI | — |

Removed from probe links: TLS 1.2, X25519, P-256, finite-field groups,
AES-128, ChaCha20. Ed25519 (EdDSA, not CNSA-approved) is **refused** for
treatments unless a probe explicitly allows it for legacy use.

## Inventory (advisory §1)

| Where | Algorithm today | Status | Next |
|---|---|---|---|
| Probe link (healer ↔ BEAM probe, heal-k8s) | TLS 1.3, P-384 + ML-KEM-1024 hybrid only, AES-256-GCM, ML-DSA-87 or P-384 certs | **Done** | — |
| Go SDK (`sdk-go`) | TLS 1.3, P-384 + ML-KEM-1024 hybrid only (Go `crypto/tls`) | **Done**; a server without it is refused | — |
| Python SDK (`sdk-py`) | TLS 1.3, P-384 + ML-KEM-1024 hybrid or ML-KEM-1024 (grpclib over the standard `ssl` module; Python 3.15+, OpenSSL 3.5+) | **Done**; a server without them is refused, and an older Python is an error, never a downgrade | — |
| Rust SDK (`sdk-rs`) | TLS 1.3, ML-KEM-1024 only (rustls on aws-lc-rs, which has no P-384 hybrid) | **Done**; a server without it is refused | — |
| Treatment signing (healer → probes) | ML-DSA-87 (default), ECDSA P-384 | **Done**: the healer signs every treatment step (`Healer.Healing.Signer`, key file from `HEALS_SIGNING_KEY`, mode 0600); probes pin public key files (`HealProtocol.Keys`) and refuse anything else | Key rotation with overlapping keys; keys in an HSM or KMS |
| Intent log | SHA-384 hash chain | **Done** (`Healer.Healing.IntentLog`, `verify/0`) | Signed checkpoints with ML-DSA-87 |
| Approvals API and `heals` CLI | HTTPS with the heals profile (TLS 1.3, AES-256-GCM, hybrid ML-KEM-1024 first); plaintext only on loopback. The CLI verifies against a pinned CA and offers only ML-KEM-1024 groups | **Done** | mTLS for approvers |
| Approver OIDC tokens | JWS verified on OTP `:public_key`/`:crypto`: RS256/384/512, PS256/384/512 (RSA 2048+), ES256/384/512, EdDSA (Ed25519, Ed448); `none` and HS* refused. Discovery and JWKS over TLS 1.3, pinned CA optional. `heals login` reaches the provider over TLS 1.3 with OTP's default groups (hybrid ML-KEM first) | **Done** (`Healer.Approvals.OIDC`, `heals login`) | The algorithms are the provider's: ES384 or EdDSA preferred; ML-DSA when providers sign with it |
| Approver tokens | 32 random bytes; stored as PBKDF2-HMAC-SHA-384 (16-byte salt, 210,000 iterations), compared in constant time | **Done** (`Healer.Approvals.Approvers`) | — |
| Approval binding | SHA-384 over the treatment's canonical steps | **Done** (`Healer.Approvals.steps_hash/1`) | — |
| Approval webhooks | HMAC-SHA-384 on each delivery and on each callback (separate secrets, 32+ bytes), timestamps within 5 min, single-use nonces; deliveries over verified TLS 1.3 | **Done** (`Healer.Approvals.Webhook`) | — |
| Probe identity | X.509, SPIFFE URI SANs, dev CA on P-384 or ML-DSA-87 (`HEALS_CERT_ALG=mldsa87`) | **Done** (dev CA); fails closed: under TLS a stream without a readable certificate reports for no one | Bring-your-own CA (cert-manager, SPIRE, Vault PKI) |
| HTTP ingest (Alertmanager, OTLP) | HTTPS with the same profile (`HEALS_INGEST_TLS_CERT/KEY`), bearer token; plaintext only on loopback, the healer refuses to start otherwise | **Done** | mTLS for senders that support it |
| Healer ↔ Postgres | Verified TLS (`HEALS_DB_CA`, TLS 1.3, AES-256-GCM) for any non-loopback host; the healer refuses to start otherwise | **Done** | Client certificates for the database |
| Signal fingerprints | SHA-256 | Not a security function (grouping only) | none needed |
| Signal ids, nonces | `:crypto.strong_rand_bytes`, Go `crypto/rand` | OK | none |
| Release signing (planned) | not built | — | ML-DSA-87 or LMS for software signing (CNSA 2.0) |
| Licence files (planned) | not built | — | ML-DSA-87 |
| Audit log for other events (planned) | not built | — | Same chain as the intent log, signed checkpoints with ML-DSA-87 |

## Runtimes

- **Erlang/OTP 28.5.0.10 or later** (or 27.3.4.21, 29.2), linked against
  OpenSSL 3.5: `secp384r1mlkem1024` and `mlkem1024` TLS groups; `:mldsa87`
  for signatures and TLS 1.3 certificates.
- **Go 1.27** (toolchain pinned at 1.27.5): `tls.SecP384r1MLKEM1024`; `crypto/mldsa`; ML-DSA in
  `crypto/x509` and `crypto/tls`. Go reads only **seed-only** ML-DSA private
  keys (`openssl genpkey ... -provparam ml-dsa.output_formats=seed-only`).
- **OpenSSL 3.5+** to issue ML-DSA certificates.

### The OTP security floor

The healer refuses to start on an Erlang/OTP release that lacks a known
security fix (`HealProtocol.Runtime`; override: `HEALS_ALLOW_VULNERABLE_OTP=1`).
A BEAM probe only logs a warning: it runs inside someone else's app.
The floor is the release with the fixes published 24 November and
9 December 2026, among them:

| Advisory | What | Why it matters to heals |
|---|---|---|
| [GHSA-7mff-v332-665j](https://github.com/erlang/otp/security/advisories/GHSA-7mff-v332-665j) (critical) | TLS 1.2 client completes a handshake without a server certificate | Not reachable through the probe link (TLS 1.3 only), but any TLS 1.2 client in the healer would be |
| [GHSA-c27v-55x7-wfvf](https://github.com/erlang/otp/security/advisories/GHSA-c27v-55x7-wfvf) (critical) | Name constraints of a subordinate CA not enforced | For mTLS it's the only name-scoping control: relevant to bring-your-own CAs |
| [GHSA-89j7-9chq-5cc9](https://github.com/erlang/otp/security/advisories/GHSA-89j7-9chq-5cc9) | Certificate signature algorithm read from an unsigned label | Lets an ML-DSA-44 certificate pass as ML-DSA-87: it would defeat the profile's ML-DSA-87 requirement |
| [GHSA-2h93-86rm-vw2c](https://github.com/erlang/otp/security/advisories/GHSA-2h93-86rm-vw2c) | Unordered certificate chains cost quadratic CPU before any trust decision | Any client can load the healer's TLS listeners |
| [GHSA-jg9p-6p65-g6mj](https://github.com/erlang/otp/security/advisories/GHSA-jg9p-6p65-g6mj) | `{packet, 4}` length wrap exposes VM memory | Socket code with huge packet sizes |
| [GHSA-r7pf-rpq8-5pf4](https://github.com/erlang/otp/security/advisories/GHSA-r7pf-rpq8-5pf4), [GHSA-8575-6vgw-5v3c](https://github.com/erlang/otp/security/advisories/GHSA-8575-6vgw-5v3c) | `binary_to_term` can abort the VM | heals never decodes external terms from the network; still in the floor |

CI runs the Elixir checks in a pinned image (`tools/ci-container.sh`: OTP
28.5.0.10 linked against OpenSSL 3.5; the GitHub runner's OpenSSL 3.0 has no
ML-KEM or ML-DSA), audits Elixir dependencies against the GitHub advisory
database (`mix deps.audit`) and retired packages (`mix hex.audit`), and scans
every Go binary with `govulncheck`.
- Cross-language check: ML-DSA-87 signatures made by Erlang verify in Go's
  `crypto/mldsa` (`protocol/conformance`).

## How it's verified

- Real TLS handshakes in the healer's tests: TLS 1.2, X25519/P-256-only and
  AES-128-only clients are refused; ML-KEM-512, ML-KEM-768 and
  X25519MLKEM768 clients are refused; a hybrid-only client and a pure
  ML-KEM-1024 client connect.
- Each SDK's tests: a server that offers only P-384 is refused (Go, Python,
  Rust); Python and Rust negotiate `MLKEM1024` against an ML-KEM-1024-only
  server. Checked live against the healer's Erlang TLS: the Rust and Python
  probes complete the handshake with a server offering only `mlkem1024`.
- Go's test reads the negotiated group from the connection: `SecP384r1MLKEM1024`,
  with P-384 and with ML-DSA-87 certificates on both sides.
- ML-DSA-87 mutual TLS in Erlang (`HealProtocol.TLSTest`); a peer that only
  allows ECDSA can't verify an ML-DSA certificate.
- Checked live: the Go operator and a BEAM probe connect to the healer with
  ML-DSA-87 certificates (hybrid group, AES-256-GCM); a certificate for
  another patient is refused with `not_authorized`.
- HTTP ingest and the database connection: handshake tests with the profile;
  the database checked against a TLS 1.3-only Postgres.
- Conformance vectors cover all three signature algorithms, Ed25519 refusal
  by default, and an envelope that claims a different algorithm than its key.

## Open

- **Weak-crypto detection** in heals itself (advisory §6): heals could report
  TLS endpoints in a customer's estate that still negotiate weak algorithms.
  A good fit for the security packs.
