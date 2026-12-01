# 🟢 tradingview-mcp

> AI-assisted TradingView chart analysis — connect Claude Code to your TradingView Desktop for personal workflow automation

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `1.0.0` |
| **Vendor** | tradesdontlie |
| **Stars** | ⭐ 7367 |
| **npm Package** | `tradingview-mcp` |
| **npm Downloads (30d)** | 356 |
| **Language** | JavaScript |
| **Source** | [tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) |
| **Scan Date** | 2026-12-01 |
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

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/tradingview-mcp.json)*
