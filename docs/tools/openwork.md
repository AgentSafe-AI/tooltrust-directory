# 🟢 openwork

> The open-source alternative to Anthropic Work Suite (Claude Cowork, Duet, Claude Tag)

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `win-smoke-dev-28911386222` |
| **Vendor** | different-ai |
| **Stars** | ⭐ 24885 |
| **npm Package** | `@different-ai/openwork-workspace` |
| **Language** | TypeScript |
| **Source** | [openwork](https://github.com/different-ai/openwork) |
| **Scan Date** | 2026-12-26 |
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
Embedded MCP server detected in typescript source, but tool enumeration was not possible. Manual review is required for auth, scope, and input validation.

**Recommendation:**
Source-level MCP SDK usage was detected, but tools could not be enumerated statically. Run a sandboxed live scan if possible and manually review auth, scope, and input validation before trusting this server.

---

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/openwork.json)*
