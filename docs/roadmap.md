# Roadmap

This roadmap is aspirational. Items are not implemented unless explicitly marked complete in repository history.

## P0 — Scope and safety
- [ ] Confirm project scope: digital signatures only.
- [ ] Write threat model and security principles.
- [ ] Define byte-exact signing semantics and structured-data canonicalization policy.
- [ ] Select license.
- [ ] Evaluate maintained Rust crypto crates and provider boundaries.

## P1 — Format and API design
- [ ] Specify versioned signature envelope.
- [ ] Specify algorithm identifiers and key-ID derivation.
- [ ] Define hybrid policy semantics (default: all-required).
- [ ] Define strict parser behavior, limits, and unknown-field handling.
- [ ] Publish illustrative test vectors (not production keys).

## P2 — Minimal Rust implementation
- [ ] Establish crate layout and CI (format, lint, tests).
- [ ] Implement key generation for one approved standardized algorithm.
- [ ] Implement sign / verify and file-safe CLI.
- [ ] Add malformed input, tampering, wrong-key, and boundary tests.
- [ ] Keep secret material out of logs and error messages.

## P3 — Algorithm agility
- [ ] Add a second post-quantum algorithm via a vetted provider.
- [ ] Add classical interoperability algorithm where justified.
- [ ] Implement explicit hybrid all-required verification.
- [ ] Add compatibility and cross-provider vectors.

## P4 — Distribution and integrations
- [ ] Release manifest signing and verification.
- [ ] pequalnpHash digest integration through defined interfaces.
- [ ] WASM bindings after core API stabilizes.
- [ ] External signer / hardware key interfaces.
- [ ] Key rotation and revocation guidance.

## P5 — Release readiness
- [ ] Independent security review.
- [ ] Reproducible builds and provenance.
- [ ] Document supported platforms, limitations, and migration policy.
- [ ] Publish versioned release and API docs.

## Non-goals for initial releases
- Custom cryptographic algorithms.
- Encryption or key exchange.
- A certificate authority or identity provider.
- Silent fallback or downgrade behavior.
