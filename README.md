# pequalnpSign

**A Rust-first digital-signature toolkit focused on interoperable, modern, and post-quantum-ready signing.**

Inspired by [pequalnpHash](https://github.com/danimesq/pequalnpHash), pequalnpSign is a project to make signing and verifying files, messages, releases, and artifacts straightforward, reproducible, and algorithm-agile.

> **Status: early design / repository bootstrap.** No cryptographic implementation is available yet. Do not use it to protect real data or authenticate production artifacts.

## Project goals

- Sign and verify files, messages, and canonicalized manifests.
- Support standardized signature algorithms through vetted implementations.
- Prioritize post-quantum signatures, with optional classical interoperability.
- Make hybrid signatures explicit: policies can require all configured signatures to verify.
- Provide a stable, versioned signature-envelope format that records algorithms and key identifiers.
- Build a Rust library and CLI, with future WASM and language bindings.
- Support reproducible verification and clear, machine-readable output.
- Avoid custom cryptographic primitives and unsafe algorithm substitutions.

## Planned algorithm support

| Algorithm | Role | Status |
|---|---|---|
| ML-DSA (FIPS 204) | Primary post-quantum signature family | Planned |
| SLH-DSA (FIPS 205) | Hash-based post-quantum alternative | Planned |
| Ed25519 | Classical interoperability | Planned |
| Hybrid signatures | Require multiple independent signatures according to policy | Design stage |

Algorithm availability will depend on audited, maintained dependencies and their platform support. No algorithm is enabled by this README alone.

## Intended workflow

1. Generate or import a key pair.
2. Sign a file or message, optionally using a defined pre-hash mode.
3. Export a versioned signature envelope with algorithm identifiers and public-key information or references.
4. Verify the signature and report the exact policy and algorithms used.

## Planned components

- **Library:** typed APIs for key generation, signing, verification, and envelopes.
- **CLI:** commands such as `keygen`, `sign`, `verify`, and `inspect`.
- **Envelope format:** versioned, unambiguous, canonical serialization.
- **Policy layer:** single signature, required hybrid signatures, algorithm allowlists, and key rotation metadata.
- **Integrations:** pequalnpHash digests, release manifests, and future ZirohNeth workflows.

## Security principles

- Prefer standardized algorithms and established cryptographic libraries.
- Never invent signature schemes, parameter sets, or cryptographic constructions for production.
- Keep signing and verification inputs byte-exact; define canonicalization separately for structured data.
- Make downgrade behavior explicit; hybrid verification must not silently accept only one signature when policy requires both.
- Do not log private keys, secret material, or sensitive signing inputs.
- Include negative tests, malformed-input tests, known-answer vectors, and dependency review.
- Document threat model, limitations, and algorithm migration guidance.

See [SECURITY.md](SECURITY.md) for responsible disclosure guidance and [docs/design.md](docs/design.md) for the proposed envelope and architecture.

## Roadmap

See [docs/roadmap.md](docs/roadmap.md). Work is planned in small, reviewable stages, beginning with design, format specification, and dependency evaluation before implementing cryptographic operations.

## Contributing

Contributions to documentation, threat modeling, interoperability research, test vectors, and implementation review are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

## License

A license has not been selected yet. Until one is added, reuse and redistribution permissions are not granted by this repository.
