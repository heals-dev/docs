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
   key exchange `SecP384r1MLKEM1024` first then P-384, ECDSA P-384 / SHA-384
   certificates. Defined once in `HealProtocol.TLS` and mirrored in heal-k8s.
2. **Treatment signatures are algorithm-agile** (protocol 1.1 adds
   `SignedEnvelope.algorithm`): ML-DSA-87 by default, ECDSA P-384/SHA-384 as
   the interim. Ed25519 only where a probe explicitly allows it. A pinned key
   carries its algorithm and the envelope must match it.
3. **Plaintext probe links only on loopback**; the healer refuses to start
   otherwise.
4. A **crypto inventory** is kept in `15-cryptography.md` and updated with
   every new use of cryptography.

## Consequences

- heals meets the advisory's TLS and signature actions on its own links today;
  remaining gaps (HTTP ingest, database TLS, PQC certificates) are listed.
- ML-DSA-87 signatures are 4.6 KB; acceptable for treatments, which are rare.
- Requires Erlang/OTP linked with OpenSSL 3.5+ and Go 1.27+.
- Classical-only peers can still connect over P-384, but nothing below P-384,
  AES-256 or TLS 1.3.
