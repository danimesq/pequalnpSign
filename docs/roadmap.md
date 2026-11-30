# Roadmap

Aspirational roadmap; no feature is considered complete unless implementation and tests exist in the repository.

## P0 — Scope and ecosystem research
- [ ] Confirm three planned variants/editions and define their boundaries and names.
- [ ] Research PQ-PGP-compatible signature workflows and current ecosystem status.
- [ ] Research post-quantum Ethereum signature proposals, integrations, and limitations.
- [ ] Survey standardized PQ signature schemes and vetted Rust providers.
- [ ] Define threat model, trust assumptions, and project license.

## P1 — Multi-signature bundle design
- [ ] Specify versioned bundle/container format.
- [ ] Define artifact/message binding and canonical metadata.
- [ ] Define native signature record representation and ecosystem identifiers.
- [ ] Define policies: all-required, threshold, and explicitly weaker any-accepted.
- [ ] Specify downgrade resistance, strict parsing, limits, and unknown critical fields.
- [ ] Publish format examples and test vectors.

## P2 — Rust foundation
- [ ] Establish workspace, CI, format/lint/test workflow.
- [ ] Implement bundle parser/serializer with strict validation.
- [ ] Implement inspect and verify interfaces with provider/adaptor boundaries.
- [ ] Add tampering, malformed-input, wrong-key, policy, and edge-case tests.

## P3 — Ecosystem adapters
- [ ] First adapter selected based on feasibility, maturity, and test vectors.
- [ ] Research/adapter path for PGP-compatible signatures including PQ variants.
- [ ] Research/adapter path for Ethereum signatures including PQ approaches.
- [ ] Adapter for a standardized PQ signature implementation where suitable.
- [ ] Classical interoperability adapter if justified.
- [ ] Preserve native format objects and provide clear verification reports.

## P4 — Variants and tooling
- [ ] Define and build the three project editions/variants (names and scope TBD).
- [ ] CLI commands for bundle creation/inspection/verification.
- [ ] Signer/key-management interfaces without exposing secrets by default.
- [ ] pequalnpHash digest and signed-manifest integration.
- [ ] Explore WASM and SDK bindings once core format stabilizes.

## P5 — Release readiness
- [ ] Cross-implementation interoperability tests.
- [ ] Independent security review.
- [ ] Reproducible builds and provenance.
- [ ] Document supported ecosystems, security limitations, migration, and key lifecycle.
- [ ] Publish release artifacts and versioned specifications.

## Initial non-goals
- Inventing new signature primitives.
- General-purpose encryption or key exchange.
- Claiming experimental PQ ecosystem integrations are standardized or production-ready.
- Silent fallback, downgrade, or policy weakening.
