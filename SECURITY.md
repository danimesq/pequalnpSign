# Security policy

## Project status

pequalnpSign is currently in the design/bootstrap stage and has no production-ready cryptographic implementation. Do not use it for production signatures, security-sensitive authentication, or protecting valuable artifacts.

## Reporting a vulnerability

Please do not publish exploitable details in a public issue. Contact the repository maintainer privately through GitHub's security reporting feature, if enabled, or request a private channel before disclosing details.

Reports should include:
- A concise description and impact.
- Reproduction steps or a proof of concept, where safe.
- Affected commit, version, and environment.

## Scope

Security concerns include signature verification bypass, policy downgrade, parser ambiguity, key handling flaws, secret leakage, incorrect algorithm identifiers, dependency vulnerabilities, and unsafe serialization/canonicalization.

No response time or remediation SLA is promised while the project is experimental.
