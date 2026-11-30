# Design notes

Early design proposal only; this is not an implemented format or specification.

## Shared philosophy: backup-embedded cryptography

pequalnpSign is the authenticity/signature component of **backup-embedded cryptography**, a family philosophy shared with pequalnpHash. The idea is to embed multiple independent cryptographic representations of the same artifact or statement so long-lived verification does not depend on a single algorithm. pequalnpHash applies this to integrity/content identity with multiple hashes; pequalnpSign applies it to authenticity with multiple native signatures.

The motivation includes uncertain future cryptanalytic capabilities: AI-assisted attack development, cryptographically relevant quantum computers, and the hypothetical possibility of P = NP. P = NP alone does not automatically imply that every deployed cryptographic primitive is practically broken. The severe scenario requires practical efficient algorithms for the concrete hard problems on which those constructions rely. The shared rationale and limitations are documented in [Backup-embedded cryptography](BACKUP_EMBEDDED_CRYPTOGRAPHY.md).

## Scope and vision

pequalnpSign focuses on **composing multiple independent digital signatures into one composite signature representation**, following the multi-checksum philosophy of pequalnpHash. The goal is resilience and crypto-agility if one signature algorithm becomes compromised or unsuitable, assuming other independent components remain secure and policy is enforced.

Three project variants/editions are envisioned; names and boundaries remain undecided.

## Composite signature representation

Conceptually, one artifact/message receives independent native signatures from multiple schemes:

```
Exact artifact bytes / defined canonical input
        |
        +--> signature component A (e.g. PGP ecosystem)
        +--> signature component B (e.g. Ethereum/PQ research)
        +--> signature component C (e.g. standardized PQ scheme)
        |
        v
One pequalnpSign composite representation
  - format/version and unambiguous framing
  - component scheme/ecosystem identifiers
  - component lengths and signature payloads
  - key IDs / public-key references
  - shared artifact/context binding
  - explicit verification policy
```

The output may be one file or byte representation, but must not be raw, unframed concatenation. Lengths, identifiers, versioning, and policy are required to avoid ambiguity and unsafe parser behavior. Preserve native signature semantics; pequalnpSign composes them rather than inventing a new primitive.

## Security policy

**Default proposal: all-required.** Each signature component designated as required must verify for the composite to be accepted. A verifier must not silently accept a valid subset or downgrade policy.

Optional policies (e.g. threshold or any-accepted) should only be supported if explicitly defined and selected. Any-accepted is not equivalent to all-required and offers a different, generally weaker assurance model.

This composition can mitigate a break of one algorithm only when:
- the other required signature algorithm remains secure;
- signing keys are independently protected and not jointly compromised;
- all signatures authenticate the same exact message/artifact and context;
- the verifier enforces the composition policy;
- the schemes do not share a relevant vulnerability or common implementation failure.

It does not protect against compromise of all keys, a malicious authorized signer, common software defects, or failures in the bundle/parser/policy itself.

## Signature ecosystem research targets

### PGP / PQ-PGP
Research native PGP-compatible signature workflows and PQ-oriented extensions/variants. Validate actual implementations and interoperability; do not claim compatibility based on names.

### Ethereum / Ethereum-PQ
Investigate post-quantum signature research and integration paths relevant to Ethereum, including wallet/account and transaction/message semantics. Treat as exploratory until mechanisms and interoperability are confirmed.

### Standardized post-quantum signatures
Evaluate standardized algorithms (e.g. ML-DSA and SLH-DSA) and vetted Rust providers, including maintenance, licenses, platform support, and security review evidence.

### Classical signatures
Consider classical schemes for compatibility/transition scenarios, with explicit policy and migration documentation.

## Three variants

Three editions/variants are part of the direction. Their names, boundaries, and relationships are TODO; do not assume they map to particular ecosystems or algorithms.

## pequalnpHash integration

The signing composition may authenticate manifests that include pequalnpHash digest identifiers for files and releases. The manifest must be canonical or byte-exact under a documented rule. Do not modify standardized signature algorithms by inserting custom hash constructions into their internals.

## Threat model and limitations

Signatures can detect unauthorized modification and provide evidence of key possession. They do not inherently prove real-world identity, software safety, device integrity, freshness, or revocation. Define replay/freshness needs for transactions and release artifacts separately.

## Implementation gates

1. Research actual PQ-PGP and Ethereum-PQ mechanisms and document their status.
2. Specify the composite format, framing, artifact binding, and all-required policy.
3. Select maintained providers and adapter interfaces.
4. Implement strict parsing, fail-closed verification, and test vectors.
5. Test cross-implementation interoperability.
6. Obtain independent security review before production claims.
