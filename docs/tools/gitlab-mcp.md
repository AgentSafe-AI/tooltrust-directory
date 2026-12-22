# 🟢 gitlab-mcp

> MCP server for GitLab: 294 tools for projects, MRs, issues, pipelines, wikis and more via the GitLab REST/GraphQL API

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `3.4.2` |
| **Vendor** | zereight |
| **Stars** | ⭐ 2164 |
| **npm Package** | `@zereight/mcp-gitlab` |
| **npm Downloads (30d)** | 770.8k |
| **Language** | TypeScript |
| **Source** | [gitlab-mcp](https://github.com/zereight/gitlab-mcp) |
| **Scan Date** | 2026-12-22 |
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

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/gitlab-mcp.json)*
