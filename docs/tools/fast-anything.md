# 🟢 fast-anything

> Fix the 5% that's slow. Give it the command that feels slow: it profiles the run, tries changes in a private copy and proves the time saved, with the diff and the memory cost. CLI, MCP server and plugin for coding agents.

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `3.1.0` |
| **Vendor** | EL4CTEO |
| **Stars** | ⭐ 7794 |
| **npm Package** | `@el4cteo/fast-anything` |
| **npm Downloads (30d)** | 14.3k |
| **Language** | Rust |
| **Source** | [fast-anything](https://github.com/EL4CTEO/fast-anything) |
| **Scan Date** | 2026-12-18 |
| **Scanner** | tooltrust-scanner/v0.3.20 |

---

## Findings Summary

| Severity | Count |
|----------|:-----:|
| Critical | 0 |
| High     | 0 |
| Medium   | 0 |
| Low      | 0 |
| Info     | 1 |

## Detailed Findings

### ⚪ `AS-018` — Embedded MCP Server Detected

**Severity:** Info

**Description:**
Embedded MCP server detected in rust source, but tool enumeration was not possible. Manual review is required for auth, scope, and input validation.

**Recommendation:**
Source-level MCP SDK usage was detected, but tools could not be enumerated statically. Run a sandboxed live scan if possible and manually review auth, scope, and input validation before trusting this server.

---

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/fast-anything.json)*
