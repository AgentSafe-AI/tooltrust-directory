# 🟢 ffmpeg-skill

> Video editing for AI agents: say what should change, one call makes it with FFmpeg on your machine and checks the file. Captions, vertical, pauses out, loudness. For Claude Code, Cursor and Codex. No cloud, no API keys.

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `5.1.0` |
| **Vendor** | kajisho5 |
| **Stars** | ⭐ 18744 |
| **Language** | Rust |
| **Source** | [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) |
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
Embedded MCP server detected in rust source, but tool enumeration was not possible. Manual review is required for auth, scope, and input validation.

**Recommendation:**
Source-level MCP SDK usage was detected, but tools could not be enumerated statically. Run a sandboxed live scan if possible and manually review auth, scope, and input validation before trusting this server.

---

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/ffmpeg-skill.json)*
