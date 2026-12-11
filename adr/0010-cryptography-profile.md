# ADR-0010: Cryptography profile: TLS 1.3, hybrid post-quantum, ML-DSA-87

- Status: Proposed
- Date: 2026-12-10

## Context

NSA's Cybersecurity Advisory "Immediate Actions to Push Toward Post-Quantum"
(PP-26-4956, December 2026) asks for: a crypto inventory; TLS 1.3 with PQC
settings where available (hybrid key exchange per RFC 10024) and weaker curves
removed; P-384 or RSA-3072 roots; re-signing with approved algorithms; and
CNSA 2.0 (ML-KEM-1024, ML-DSA-87, AES-256, SHA-384) where possible. It names
EdDSA among algorithms not approved.

Before this decision heals used TLS 1.2/1.3 with default groups, P-256 test
certificates, and Ed25519 for treatment signatures.

## Decision

1. **Probe links: TLS 1.3 only**, cipher suite TLS_AES_256_GCM_SHA384 only,
   key exchange `SecP384r1MLKEM1024` first then P-384, ML-DSA-87 certificates
   preferred, ECDSA P-384 / SHA-384 accepted. Defined once in `HealProtocol.TLS` and mirrored in heal-k8s.
2. **Treatment signatures are algorithm-agile** (protocol 1.1 adds
   `SignedEnvelope.algorithm`): ML-DSA-87 by default, ECDSA P-384/SHA-384 as
   the interim. Ed25519 only where a probe explicitly allows it. A pinned key
   carries its algorithm and the envelope must match it.
3. **Plaintext only on loopback**, for the probe link, HTTP ingest and the
   database; the healer refuses to start otherwise. Under TLS, a probe without
   a readable certificate reports for no one.
4. **An OTP security floor**: the healer refuses to start on an Erlang/OTP
   release that lacks a published security fix (`HealProtocol.Runtime`).
5. A **crypto inventory** is kept in `15-cryptography.md` and updated with
   every new use of cryptography.

## Consequences

- heals meets the advisory's TLS and signature actions on all its own links:
  probe link, HTTP ingest and database, with ML-DSA-87 certificates available.
- ML-DSA-87 signatures are 4.6 KB; acceptable for treatments, which are rare.
- Requires Erlang/OTP 28.5.0.10+ (or 27.3.4.21, 29.2) linked with OpenSSL
  3.5+, and Go 1.27+. Go reads only seed-only ML-DSA private keys.
- Classical-only peers can still connect over P-384, but nothing below P-384,
  AES-256 or TLS 1.3. No heals probe or SDK does: they offer only ML-KEM-1024
  groups (amendment of 11 Dec 2026).

## Amendments

- 2026-12-11: ML-DSA-87 certificates (OTP, Go and OpenSSL already supported
  them; the earlier "waiting on TLS stacks" was not checked). TLS for HTTP
  ingest and the database. The OTP security floor, after the Erlang/OTP
  advisories of 24 November and 9 December 2026.

### 11 Dec 2026: ML-KEM-1024 on every SDK

heals is CNSA 2.0 compliant by default on every probe link, the SDKs
included. The healer now also accepts pure `mlkem1024`, after the hybrid,
because rustls has no P-384 + ML-KEM-1024 hybrid; the Rust SDK offers
ML-KEM-1024 alone. The Python SDK moved from grpcio, whose bundled BoringSSL
can't be given groups and settled on P-384, to grpclib over the standard
`ssl` module (Python 3.15+, OpenSSL 3.5+), and offers the hybrid and
ML-KEM-1024. The Go SDK, the Kubernetes operator and BEAM probes offer only
the hybrid. No probe or SDK falls back to P-384; the healer keeps P-384 last
for clients without ML-KEM, such as a database server. Groups below CNSA 2.0
strength (ML-KEM-512, ML-KEM-768, X25519MLKEM768) are refused, with tests.
The opt-in X25519MLKEM768 setting considered for Rust was not built.
