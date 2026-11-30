# Design notes

This document records an early proposal, not an implemented specification.

## Scope and vision

pequalnpSign focuses on digital signatures and aims to combine signature records from multiple ecosystems, including PGP-compatible workflows (with PQ-oriented research), Ethereum signing (including PQ research/integration), standardized PQ signature schemes, and classical signatures where useful.

Three variants/editions are envisioned; their names and boundaries are not yet defined. This is intentionally left open rather than guessed.

## Multi-ecosystem signature bundle

Conceptual model:

```
Artifact / message (exact bytes or defined canonical representation)
        |
        +--> native signature from ecosystem A
        +--> native signature from ecosystem B
        +--> native signature from ecosystem C
        |
        v
Versioned pequalnpSign bundle
  - artifact binding (digest and/or exact payload, defined by spec)
  - signature records preserving native formats
  - ecosystem and algorithm identifiers
  - key identifiers / public-key references
  - verification policy
  - metadata and format version
```

The bundle should preserve native signature objects and semantics wherever possible. It should not pretend that signatures from different systems are interchangeable or convert them into one custom cryptographic primitive.

## Policy model (proposal)

- **All-required:** all selected signature records must verify.
- **Threshold:** a defined number of distinct keys and/or ecosystems must verify.
- **Any-accepted:** at least one allowed signature validates. This is a weaker policy and must be explicitly requested.

Policy metadata must be authenticated or otherwise bound to the bundle/artifact to prevent an attacker from weakening requirements. Verifiers must fail closed for unsupported critical policies, malformed records, or ambiguous inputs.

## Ecosystem research targets

### PGP and PQ-PGP
Investigate native PGP-compatible signing, format compatibility, key/signature encoding, and post-quantum variants or extensions. Do not claim interoperability before tests against real implementations.

### Ethereum and Ethereum-PQ
Research existing proposals and practical paths for post-quantum signatures in Ethereum-related ecosystems, including wallet/account implications, transaction and message formats, and compatibility limitations. Treat this as exploratory until specific mechanisms and standards are identified.

### Standardized PQ signatures
Evaluate standardized schemes (e.g., ML-DSA and SLH-DSA) and maintained Rust libraries. Select providers only after reviewing maturity, licensing, platform support, and security evidence.

## Three variants

Three editions/variants are part of the project's direction. Names, feature boundaries, distribution, and relationship to each other remain TODOs and must be decided collaboratively. Do not assume they map to algorithm families or ecosystems.

## pequalnpHash integration

A signed artifact manifest could list artifact names/paths, sizes, and digest identifiers produced by pequalnpHash. pequalnpSign would sign the manifest and/or bind native signatures to it. Digest selection and serialization must be unambiguous; standardized signing schemes' internal constructions must not be modified by inserting custom hashes.

## Threat model and limits

Signatures can provide integrity and evidence of key possession, but they do not automatically prove real-world identity, software safety, device integrity, freshness, or revocation. Trust and key lifecycle are separate mechanisms. Define replay/freshness needs for use cases such as transactions or release signing.

## Implementation gates

1. Research actual PQ-PGP and Ethereum-PQ mechanisms; document evidence and caveats.
2. Define bundle format, signature binding, and policy.
3. Select maintained cryptographic providers and adapters.
4. Implement strict parsing, fail-closed verification, and test vectors.
5. Test interoperability against external implementations.
6. Obtain security review before production claims.
