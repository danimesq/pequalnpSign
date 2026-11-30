# Contributing

Thank you for helping shape pequalnpSign!

## Before contributing

- The project is currently design-first; no production cryptographic implementation exists.
- Do not introduce custom cryptographic primitives or claim security without evidence.
- Prefer small, focused pull requests and document design tradeoffs.
- For cryptographic dependencies, include crate maintenance status, algorithm standard, licensing, platform support, and relevant audit/review information.
- Do not submit private keys, real secrets, or sensitive signing material.

## Changes

- Documentation and design proposals are welcome.
- Implementation PRs should include tests, including negative/tampering tests.
- Security-sensitive changes should explain threat assumptions and fail-closed behavior.
- Keep TODOs explicit; do not imply features exist when they are only planned.

## Development conventions

Once the Rust workspace is established, CI should run formatting, linting, and tests. Proposed commands will be documented when the code scaffold is added.
