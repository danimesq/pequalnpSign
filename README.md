# pequalnpSign

**A multi-format digital-signature project inspired by pequalnpHash.**

pequalnpSign aims to bring together digital signatures from different cryptographic ecosystems into a versioned, inspectable, interoperable signing workflow, with a focus on post-quantum (PQ) readiness.

The vision includes multiple variants (three editions are envisioned, details TBD) and signature bundles combining distinct ecosystems or formats, such as PQ-PGP-style signatures, post-quantum Ethereum signatures, and other signing mechanisms as they mature.

> **Status: early design / repository bootstrap.** No signing implementation, PQ-PGP integration, Ethereum-PQ integration, or signature-bundle format exists yet. Do not use this repository to protect real artifacts.

## Vision

- Focus on digital signatures, not a general cryptography suite.
- Develop three project variants/editions, with names and boundaries to be defined.
- Combine signatures from different ecosystems and implementations into a unified bundle/container.
- Explore PQ-oriented PGP-compatible workflows and post-quantum Ethereum signing research/integration.
- Preserve algorithm and format identifiers, signer/key identifiers, signature bytes, and verification outcomes.
- Make verification policies explicit and fail closed when a policy requires multiple signatures.
- Build Rust-first tooling and consider CLI, WASM, and SDK interfaces.
- Integrate with pequalnpHash digests and signed artifact/release manifests.

## Signature ecosystem targets (research / planned)

| Ecosystem or signature type | Purpose | Status |
|---|---|---|
| PGP-compatible signing, including PQ-oriented variants | File/message signatures and familiar key/signature workflows | Research |
| Ethereum signatures, including post-quantum proposals or integrations | Blockchain transaction / message / ecosystem signing | Research |
| Standardized PQ signatures (e.g. ML-DSA, SLH-DSA) | Native PQ signing and verification options | Research |
| Classical signatures (e.g. Ed25519) | Compatibility and transition use cases | Research |
| Signature bundles / multi-signature policy | Package signatures from multiple ecosystems in one verifiable container | Design |

Names such as “PQ-PGP” and “Ethereum-PQ” here describe research directions and desired integration categories, not claims that a specific standardized or interoperable implementation currently exists.

## Signature bundle concept

A bundle may carry multiple independent signature records, each with its own ecosystem, algorithm, format version, public-key material or reference, signature payload, and verification metadata. The bundle should preserve native signature objects where feasible rather than flattening them into an invented common signature primitive.

Verification policy could specify:
- **All required:** every designated signature must verify.
- **Threshold:** a defined number of signatures from distinct keys or ecosystems must verify.
- **Any accepted:** at least one allowed signature verifies (explicitly weaker; never silently substitute for stricter policy).

The container must bind signatures to the same exact artifact/message and prevent ambiguous or downgradeable policy interpretation.

## Planned components

- **Rust core:** typed abstractions and provider adapters for signature formats.
- **CLI:** inspect, bundle, verify, and eventually sign/key-management commands.
- **Bundle format:** versioned, deterministic metadata and explicit policy.
- **Adapters:** ecosystem-specific signature encoding/verification, retaining native format semantics.
- **Integrations:** pequalnpHash digests, software release manifests, and future ZirohNeth workflows.

## Security principles

- Reuse established algorithms and maintained cryptographic implementations.
- Never invent cryptographic primitives or misrepresent experimental PQ integrations as standardized.
- Bind every signature to the precise artifact and bundle context defined by its format.
- Avoid silent downgrade or policy changes; verification must be fail-closed.
- Keep secret material out of logs and error messages.
- Test malformed input, tampering, wrong keys, policy violations, and cross-format interoperability.
- Document trust, key lifecycle, revocation, and limitations; a valid signature alone does not prove identity or benign content.

See [docs/design.md](docs/design.md), [docs/roadmap.md](docs/roadmap.md), [SECURITY.md](SECURITY.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

This repository is design-first. The roadmap tracks research, bundle specification, ecosystem adapters, implementation, interoperability, and security review. Items remain planned until implemented and verified.

## Contributing

Documentation, ecosystem research, format proposals, interoperability test vectors, threat modeling, and implementation review are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

No license has been selected yet. Until a license is added, reuse and redistribution permissions are not granted.
