# Contributing to `monaa-research` Repositories

Thank you for contributing to projects maintained by **MONAA Systems & Research**.

## Start With the Repository's Own Guide

Each repository sets its own language rules, compiler lints, and test commands (for example, [`monaa-guard/CONTRIBUTING.md`](https://github.com/monaa-research/monaa-guard/blob/main/CONTRIBUTING.md) documents Pure Safe Rust guardrails, `cargo clippy`, `cargo test`, and benchmark gates). Always check the target repository's `CONTRIBUTING.md` first.

## Baseline Expectations Across All Repos

- **Licensing:** Open-source contributions default to the license declared in the target repository (for flagship open-source repos such as `monaa-guard`, **Apache-2.0**). Optional hosted cloud services are separately governed.
- **Secret Hygiene:** Never commit or paste real `.env` files, API keys, bearer tokens, private SSH keys, or proprietary source code in PRs, issues, or test fixtures.
- **Security Issues:** Report vulnerabilities or live bypasses privately via GitHub Private Vulnerability Reporting or **`security@monaa.tech`** (see [SECURITY.md](./SECURITY.md))—never in public PRs or issues.
- **Quality & Safety:** Keep pull requests focused, add regression tests covering both expected and edge cases, and pass the repository's CI checks before requesting review.
- **Conduct:** Participation across all `monaa-research` repositories follows our [Code of Conduct](./CODE_OF_CONDUCT.md).

## Try Before You Contribute

- Live MCP Workbench: **[https://monaa.tech/workbench/](https://monaa.tech/workbench/)**
- Remote Streamable HTTP MCP: **`https://monaa.dev/mcp`** / **`https://monaa.tech/mcp`**
- Local `monaa-guard` setup: `npx -y monaa-guard doctor && npx -y monaa-guard setup --project --seatbelt graphify`

For custom policies, partnerships, or sovereign reasoning early access, visit **[https://monaa.dev/](https://monaa.dev/)**, **[https://monaa.tech/](https://monaa.tech/)**, or email **`contact@monaa.tech`**.
