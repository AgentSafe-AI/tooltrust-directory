# 🟢 mroffice

> MR Office is now part of MRNote → github.com/mrnote-ai/MRNote. The open-source editors closest to Microsoft Office (documents, spreadsheets, presentations, PDF, code) continue there with the MRNote AI workspace: notebooks, canvas, databases, calendar. Copilot edits real Word, Excel and PowerPoint files; MCP for Claude, ChatGPT, Codex.

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `0.1.12` |
| **Vendor** | XinaTian |
| **Stars** | ⭐ 5105 |
| **npm Package** | `mrnote-editors` |
| **Language** | TypeScript |
| **Source** | [mroffice](https://github.com/XinaTian/MROffice) |
| **Scan Date** | 2026-12-08 |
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

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/mroffice.json)*
