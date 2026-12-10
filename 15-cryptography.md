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
| TLS key exchange | **P-384 + ML-KEM-1024 hybrid** (`SecP384r1MLKEM1024`, RFC 10024), then P-384 | advisory §2; CNSA 2.0 ML-KEM-1024; CNSA 1.0 P-384 |
| TLS cipher suite | **TLS_AES_256_GCM_SHA384** only | CNSA AES-256, SHA-384 |
| TLS certificates | ECDSA **P-384** with SHA-384 (RSA-3072 allowed) | advisory §3, CNSA 1.0 |
| Treatment signatures | **ML-DSA-87** by default; ECDSA P-384/SHA-384 interim | CNSA 2.0; CNSA 1.0 |
| Probe identity | X.509 client certificates with a SPIFFE URI | — |

Removed from probe links: TLS 1.2, X25519, P-256, finite-field groups,
AES-128, ChaCha20. Ed25519 (EdDSA, not CNSA-approved) is **refused** for
treatments unless a probe explicitly allows it for legacy use.

## Inventory (advisory §1)

| Where | Algorithm today | Status | Next |
|---|---|---|---|
| Probe link (healer ↔ BEAM probe, heal-k8s) | TLS 1.3, hybrid ML-KEM-1024 key exchange, AES-256-GCM, P-384 certs | **Done** | ML-DSA certificates when the TLS stacks support them (advisory §3–4) |
| Treatment signing (healer → probes) | ML-DSA-87 (default), ECDSA P-384 | **Done** in the protocol and conformance vectors | Signing service in the healer (Phase 2) |
| Probe identity | X.509, SPIFFE URI SANs, dev CA on P-384 | **Done** (dev CA) | Bring-your-own CA (cert-manager, SPIRE, Vault PKI); PQC roots |
| HTTP ingest (Alertmanager, OTLP) | Plaintext on loopback, optional bearer token | Gap | TLS 1.3 with the same profile before it binds off-loopback |
| Healer ↔ Postgres | Plaintext on loopback (dev) | Gap | TLS 1.3 to the database in production |
| Signal fingerprints | SHA-256 | Not a security function (grouping only) | none needed |
| Signal ids, nonces | `:crypto.strong_rand_bytes`, Go `crypto/rand` | OK | none |
| Release signing (planned) | not built | — | ML-DSA-87 or LMS for software signing (CNSA 2.0) |
| Licence files (planned) | not built | — | ML-DSA-87 |
| Audit log hash chain (planned) | not built | — | SHA-384, signed checkpoints with ML-DSA-87 |

## Runtimes

- **Erlang/OTP 28** linked against OpenSSL 3.5: `secp384r1mlkem1024` and
  `mlkem1024` TLS groups; `:mldsa87` signatures.
- **Go 1.27**: `tls.SecP384r1MLKEM1024`; `crypto/mldsa`.
- Cross-language check: ML-DSA-87 signatures made by Erlang verify in Go's
  `crypto/mldsa` (`protocol/conformance`).

## How it's verified

- Real TLS handshakes in the healer's tests: TLS 1.2, X25519/P-256-only and
  AES-128-only clients are refused; a hybrid-only client connects.
- Go's test reads the negotiated group from the connection: `SecP384r1MLKEM1024`.
- Conformance vectors cover all three signature algorithms, Ed25519 refusal
  by default, and an envelope that claims a different algorithm than its key.

## Open

- **ML-DSA certificates** for TLS (advisory §3–4) once Erlang's `ssl` and
  Go's `crypto/tls` both support them; the protocol doesn't change.
- **Crypto profile switch** for deployments that need classical-only TLS
  (P-384 without hybrid): already possible by group order; to be made a setting.
- **Weak-crypto detection** in heals itself (advisory §6): heals could report
  TLS endpoints in a customer's estate that still negotiate weak algorithms.
  A good fit for the security packs.
