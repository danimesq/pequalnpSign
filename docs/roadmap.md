# Roadmap

Aspirational roadmap; no feature is considered complete unless implementation and tests exist in the repository.

## P0 — Research and scope
- [ ] Define three variants/editions (names and boundaries TBD).
- [ ] Research PGP-compatible signatures and PQ-oriented workflows.
- [ ] Research post-quantum Ethereum signature proposals/integrations and limitations.
- [ ] Survey standardized PQ signature schemes and vetted Rust implementations.
- [ ] Threat model, trust assumptions, license selection.

## P1 — Composite signature format
- [ ] Specify one composite signature representation with versioned framing.
- [ ] Define component identifiers, lengths, key references, and signature payload representation.
- [ ] Bind all component signatures to the same exact artifact and context.
- [ ] Specify default all-required verification policy and downgrade resistance.
- [ ] Define strict parser behavior, size limits, and unknown critical fields.
- [ ] Publish format examples and test vectors.

## P2 — Rust foundation
- [ ] Workspace, CI, format/lint/test workflow.
- [ ] Strict composite parser/serializer.
- [ ] Inspect and verify APIs, with provider/adaptor interfaces.
- [ ] Tampering, malformed input, wrong-key, policy and edge-case tests.

## P3 — Signature adapters
- [ ] Choose first ecosystem adapter based on maturity and interoperability evidence.
- [ ] Research and implement PGP-compatible adapter, including PQ variant if practical.
- [ ] Research Ethereum-PQ mechanisms and adapter feasibility.
- [ ] Add standardized PQ signature provider where appropriate.
- [ ] Add classical signature adapter if justified.
- [ ] Cross-provider interoperability tests.

## P4 — Variants and integrations
- [ ] Implement the three variants once scope is defined.
- [ ] CLI compose/inspect/verify and signer/key-management operations.
- [ ] pequalnpHash digest and signed-manifest integration.
- [ ] Explore WASM and SDK bindings.

## P5 — Release readiness
- [ ] Independent security review.
- [ ] Reproducible builds/provenance and cross-implementation vectors.
- [ ] Document threat model, supported algorithms, key lifecycle, and limitations.
- [ ] Version specification and release artifacts.

## Initial non-goals
- Custom signature primitives.
- Encryption or key exchange.
- Claiming experimental PQ integrations are standardized.
- Silent subset acceptance or policy downgrade.
