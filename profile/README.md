# MONAA Systems & Research

**Sovereign Reasoning & Deterministic Risk Infrastructure**

[![Jsonry Score](https://jsonry.com/badge/io.github.monaa-research/monaa-guard.svg)](https://jsonry.com/s/io.github.monaa-research/monaa-guard)

[![MONAA-Guard Status on Jsonry](https://jsonry.com/status/io.github.monaa-research/monaa-guard.svg)](https://jsonry.com/s/io.github.monaa-research/monaa-guard)

We build fast, verifiable, Pure Safe Rust infrastructure that protects AI coding agents, cuts token waste, and keeps credentials on your own machine (`100% BYOK` — zero LLM API keys escrowed).

---

## Flagship Open Source: [`monaa-guard`](https://github.com/monaa-research/monaa-guard) (`v0.3.4` · `Apache-2.0`)

A zero-unsafe Rust MCP wire firewall, local token compactor, and BYOK security shim (`#![forbid(unsafe_code)]`, `#![deny(clippy::unwrap_used)]`, `#![deny(clippy::expect_used)]`).

- **Token Compaction (Free Forever Locally):** **`80.1%`** clean `o200k_base` input compaction, **`-67.9%`** across 20 verbatim multi-turn artifacts, and **`-87.9%`** Closed-Loop Effective Tokens (`15/15` unit-test `pass@1`), plus TypeScript (`monaa-guard/sdk`), Python (`python/monaa_guard`), and offline `.wasm` builds.
- **Deterministic Wire-Shield:** **`8–12 µs` p50 (`~10 µs`)** in-memory policy checks with **`0.0%` benign false positives** (blocks `.env` leaks, secret files, and destructive shell commands before execution; CLI subprocess hooks measured separately in milliseconds).
- **Supply-Chain & Skill Graph Safety:** Built-in **`--seatbelt graphify`** wrapper and **3-hop `SKILL.md` ToxicSkill DAG scanner** (`monaa-guard skill-graph`).
- **36 Auto-Wired Agents + Multi-Region Hosted MCP:** Wires local IDE/terminal agents (Antigravity, Claude Code, Cursor, VS Code, Codex CLI, and more), or connects with zero install via Streamable HTTP MCP (US / EU / IN) at **`https://monaa.dev/mcp`** and **`https://monaa.tech/mcp`**.

### 1-Line Quickstart

```sh
npx -y monaa-guard doctor && npx -y monaa-guard setup --project --seatbelt graphify
```

---

## Explore & Connect

| Resource | Link |
| --- | --- |
| **Live MCP Workbench (0-install)** | [monaa.tech/workbench](https://monaa.tech/workbench/) |
| **Sovereign Reasoning Dispatch** | [monaa.dev](https://monaa.dev/) |
| **Documentation & Enterprise Policies** | [monaa.tech](https://monaa.tech/) |
| **Remote Streamable HTTP MCP** | `https://monaa.dev/mcp` · `https://monaa.tech/mcp` |
| **Flagship Repository** | [github.com/monaa-research/monaa-guard](https://github.com/monaa-research/monaa-guard) |
| **X / Research Updates** | [@MONAAResearch](https://x.com/MONAAResearch) |
| **Private Security Reports** | [Security Advisories](https://github.com/monaa-research/monaa-guard/security/advisories/new) · `security@monaa.tech` |
| **General, Support & Partnerships** | `contact@monaa.tech` |

---

<sub>&copy; 2026 MONAA Systems &amp; Research · Open-source local software licensed under Apache-2.0. Optional hosted cloud services are separately governed.</sub>
