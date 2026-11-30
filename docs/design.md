# Design notes

This document describes a proposed architecture. It is not a specification and should not be treated as implemented behavior.

## Scope

pequalnpSign is a signing and verification project, not a general encryption toolkit. It aims to authenticate data and signer-controlled key material. Encryption, key exchange, certificates, and identity registries are out of scope unless a future proposal explicitly adds them.

## Architecture

```
Input bytes / defined canonical document
        |
        v
Signing API (sign / verify)
        |
        +--> vetted algorithm provider(s)
        |
        v
Versioned signature envelope
        |
        +--> format version
        +--> signature policy
        +--> algorithm identifier(s)
        +--> public key or key reference
        +--> signature bytes
        +--> optional payload digest / metadata
```

Keep the format layer independent of cryptographic providers. Provider APIs should be isolated behind typed interfaces, making dependency changes and algorithm migrations testable.

## Message handling

- Default operation signs the exact input byte sequence.
- Structured formats may be supported only with a separately documented canonicalization rule.
- Pre-hash signing, if supported, must use an explicitly identified mode and must not be presented as equivalent to ordinary signing.
- Envelope metadata should not ambiguously alter what was signed. The format must define which fields are authenticated and how.

## Hybrid policy

Hybrid signatures are intended to provide defense in depth across distinct algorithm families. The verifier must receive an explicit policy, for example:

- `all-required`: every listed signature must validate.
- `one-of`: at least one listed signature validates; this is weaker and must be clearly labeled.
- `named-policy`: a versioned policy identifier with defined semantics.

The default for a hybrid security claim should be `all-required`. Do not permit silent downgrade from all-required to one-of.

## Envelope format requirements

Before implementation, select and specify serialization. Requirements:

- Versioned schema and explicit algorithm identifiers.
- Canonical or deterministic serialization for signed envelope fields.
- Length limits and rejection of unknown critical fields.
- Explicit signature policy and key identifiers.
- Defined treatment of duplicate fields, malformed encodings, and unknown versions.
- Interoperability test vectors.

A JSON representation may be useful for inspection, but a future binary representation could be considered for compactness. Avoid relying on incidental serializer ordering.

## Key handling

Key generation, import/export, and storage are separate interfaces. Private-key export should be opt-in and clearly documented. Future support for hardware-backed or external signers should not require the core API to expose private key bytes.

Key IDs may be derived from a documented hash of a canonical public-key encoding. They are identifiers, not proof of identity or trust.

## pequalnpHash integration

The signing API may offer a digest-based workflow for large artifacts, but only through provider-supported, formally defined pre-hash modes or a separate manifest-signing design. Do not substitute a custom digest into a standardized algorithm's internal construction.

For distribution manifests, one possible approach is to sign a canonical manifest that records artifact paths, sizes, and independently computed digest identifiers. Verification checks both the manifest signature and the content digests.

## Threat model (initial)

The project intends to help detect unauthorized modification and establish possession of a signing key. It does not automatically establish who owns a key, protect a compromised device, guarantee software is benign, prevent replay, or provide revocation. Those require separate trust, lifecycle, and policy mechanisms.

## Implementation gates

1. Publish a threat model and envelope specification.
2. Choose maintained cryptographic providers and inspect platform support.
3. Build test vectors and fail-closed verification policy.
4. Implement with strict parsing and comprehensive negative tests.
5. Review security-sensitive code and dependency updates before release.
