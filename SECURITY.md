# Security Policy — MONAA Systems & Research

This org-wide policy applies to all public repositories and hosted endpoints maintained by **MONAA Systems & Research** (`monaa-research`), unless a repository specifies additional rules in its own `SECURITY.md`.

## Security Principles

- **100% BYOK Key Custody:** Our open-source local tooling (including [`monaa-guard`](https://github.com/monaa-research/monaa-guard)) never reads, escrows, or transmits user LLM API keys.
- **Least-Privilege & Fail-Closed Defaults:** Local MCP checks and hosted endpoints (`https://monaa.dev/mcp`, `https://monaa.tech/mcp`) are designed around deterministic validation and minimal data retention.
- **Pure Safe Rust Core:** Core security crates enforce `#![forbid(unsafe_code)]`, `#![deny(clippy::unwrap_used)]`, and `#![deny(clippy::expect_used)]`.

---

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities, firewall bypasses, or exploit proofs-of-concept in public GitHub issues or pull requests.

Report privately via either channel:

1. **GitHub Private Vulnerability Reporting:** Open an advisory on the affected repository (for `monaa-guard`: [https://github.com/monaa-research/monaa-guard/security/advisories/new](https://github.com/monaa-research/monaa-guard/security/advisories/new)).
2. **Email:** **`security@monaa.tech`** (or **`contact@monaa.tech`**)

Include:

- Affected repository, version, or endpoint (`https://monaa.dev/mcp`, `https://monaa.tech/mcp`, CLI release, or SDK)
- Minimal reproduction steps or redacted JSON-RPC/wire trace
- Never attach live API keys, `.env` secrets, or real customer data

We aim to acknowledge reports within **48 hours** and coordinate remediation before public disclosure.
