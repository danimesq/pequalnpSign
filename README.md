# 🌈 pequalnpSign

Experimental composition of multiple independent digital signatures into one framed representation, with a Rust-first design.

> Early design / repository bootstrap. No signing implementation, composite signature format, PQ-PGP integration, or Ethereum-PQ integration exists yet. This is research software, not a reviewed cryptographic standard. Do not use this repository to protect real artifacts.

## 🌈 A personal note

> Yes, this is overkill. This doesn't mean it shouldn't exist **AND** it won't be needed someday. Let things just exist, just be available!

## 🌈 Project surfaces

- **Project website:** repository root; a dedicated website is not yet published.
- **Rust core:** planned composition format, strict parser, verifier, and signer/provider adapters.
- **Native executable:** CLI commands are planned; no usable CLI is implemented yet.
- **Technical docs:** [docs/](docs/).

## 🌈 References

- [Cryptography Incident Review Group (CIRG)](https://cirg.org/) — an independent group of cryptographers aiming to review cryptanalytic advances and advise on disclosure, communication with affected parties, and cryptographic resilience. This is a contextual reference only; CIRG has not reviewed or endorsed pequalnpSign.

## 🌈 Backup-embedded cryptography

pequalnpSign is the signature/authenticity half of **backup-embedded cryptography**, a shared philosophy with [pequalnpHash](https://github.com/danimesq/pequalnpHash). The artifact carries multiple independent cryptographic components so future verification does not depend exclusively on one algorithm or mathematical assumption. This is resilience through diversity, not a guarantee: it only helps while at least one relevant independent component remains secure and the verifier enforces the declared policy.

See [the shared design rationale](docs/BACKUP_EMBEDDED_CRYPTOGRAPHY.md) for the motivation, including AI-assisted cryptanalysis, quantum computing, and the carefully qualified hypothetical consequences of P = NP.

## 🌈 Vision

- Digital signatures only, with a focused project scope.
- Compose multiple signature records into one composite representation, with unambiguous framing and identifiers.
- Require multiple independent signatures by default for a security claim of composition; no silent fallback.
- Explore three variants/editions, with names and boundaries TBD.
- Support different signature ecosystems and preserve their native signature semantics.
- Research PQ-oriented PGP-compatible workflows and post-quantum Ethereum signing.
- Build Rust-first tooling, with CLI and possible WASM/SDK interfaces.
- Integrate with pequalnpHash and signed artifact/release manifests.

## 🌈 Signature sources (research / planned)

| Signature source | Intended role | Status |
|---|---|---|
| PGP-compatible signatures, including PQ-oriented research | PGP ecosystem signatures | Research |
| Ethereum signatures, including PQ approaches | Ethereum ecosystem / transaction / message signatures | Research |
| Standardized PQ signatures (e.g. ML-DSA, SLH-DSA) | Independent post-quantum signing schemes | Research |
| Classical signatures (e.g. Ed25519) | Compatibility or transition use cases | Research |

“PQ-PGP” and “Ethereum-PQ” are research labels for desired integration areas, not claims of existing standard implementations.

## 🌈 Composite-signature concept

A composite signature is a single pequalnpSign representation containing multiple independently generated signature records. It is not a new cryptographic primitive: each component is created and verified using its original scheme and implementation.

The format must include enough framing to parse safely (version, component identifiers, lengths, key references, and policy) rather than ambiguous raw byte concatenation.

**Proposed default policy: all-required.** All designated component signatures must verify. A verifier must not silently accept a subset. Optional future policies such as threshold or any-accepted must be explicitly requested and clearly labeled.

This provides resilience against an algorithm-level break only if the other required signature scheme remains secure, keys are independent, the signatures bind the same exact artifact/context, and verification policy is enforced. It does not protect against compromise of all signing keys, shared implementation flaws, or a malicious signer.

## 🌈 Planned components

- **Rust core:** composition format, strict parser, verifier, and signer/provider adapters.
- **CLI:** inspect, compose/bundle, verify, and eventually sign/key-management commands.
- **Composite format:** versioned, unambiguous framing, component identifiers, and policy.
- **Adapters:** ecosystem-specific encoding and verification while preserving native semantics.
- **Integrations:** pequalnpHash digest/manifests, software releases, and future ZirohNeth workflows.

## 🌈 Security principles

- Use established schemes and maintained cryptographic implementations; no custom primitives.
- Bind every component signature to the same artifact and defined context.
- Require every component designated by the security policy to verify; fail closed.
- Avoid ambiguous parsing, downgrade, or policy weakening.
- Keep secret material out of logs.
- Test malformed inputs, tampering, wrong keys, policy violations, and cross-format interoperability.
- Document trust and key lifecycle limits. A valid signature alone does not prove identity or benign content.

See [docs/design.md](docs/design.md), [docs/roadmap.md](docs/roadmap.md), [SECURITY.md](SECURITY.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## 🌈 Roadmap

Design-first: research signature sources, define composite representation and policy, then implement and test interoperability. Items are planned until implemented and verified.

## 🌈 Contributing

Documentation, ecosystem research, format proposals, interoperability test vectors, threat modeling, and implementation review are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md).

## 🌈 License

No license has been selected yet. Until a license is added, reuse and redistribution permissions are not granted.
