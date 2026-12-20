# Accessibility Statement — MONAA Systems & Research

**MONAA Systems & Research** works to make all `monaa-research` tools, documentation, and web surfaces usable with keyboards, screen readers, high-contrast displays, and plain-text terminals.

## Conformance Status

Our active accessibility target is **WCAG 2.2 Level AA** across **`monaa.tech`**, **`monaa.dev`**, **`monaa.tech/workbench/`**, and our open-source documentation.

**This is an active target, not a certified or formally audited conformance claim.** Independent third-party WCAG 2.2 Level AA audits have not yet been completed.

---

## Our Approach Across Surfaces

- **CLI & Terminal Output:** Tools such as `monaa-guard` honor `NO_COLOR`, strip ANSI color codes automatically on non-TTY pipes, and emit plain-text statuses (`PASS`/`FAIL`) or structured JSON (`monaa-guard doctor`) rather than relying solely on color or emoji.
- **Web Surfaces (`monaa.tech`, `monaa.dev`, `monaa.tech/workbench/`):** Designed for keyboard navigation, visible focus states, and high-contrast anti-halation dark surfaces aimed at reducing glare and improving readability.
- **AI Coding Agents & MCP Clients:** Deterministic plain-text error messages paired with stable JSON-RPC error codes help both assistive technologies and autonomous agents interpret tool outcomes reliably.

Where graphical exports (such as SVG cards or interactive HTML topologies) are offered, we continue improving screen-reader labels and keyboard flows alongside plain-text and JSON alternatives.

---

## Report an Accessibility Barrier

No screenshots, recordings, or disability disclosure are required.

- **Email (private):** **`contact@monaa.tech`** with subject line **`Accessibility feedback — monaa-research`**
- **GitHub Issue (public):** Open an issue on the affected repository.

If helpful (all optional), mention which page or command you used, what got in the way, and your browser, OS, terminal, or assistive workflow.
