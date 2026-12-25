# 🟢 api-anything

> Turn any website into an API your agent can call. Learns from the site's own frontend, heals itself when the site changes.

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `0.12.0` |
| **Vendor** | goodnight000 |
| **Stars** | ⭐ 4679 |
| **npm Package** | `api-anything` |
| **npm Downloads (30d)** | 42.8k |
| **Language** | TypeScript |
| **Source** | [api-anything](https://github.com/goodnight000/api-anything) |
| **Scan Date** | 2026-12-25 |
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

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/api-anything.json)*
