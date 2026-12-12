# 🟢 lobsterai

> Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.

| Field | Value |
|-------|-------|
| **Grade** | **I** |
| **Risk Score** | 0 |
| **Version** | `0.2.4` |
| **Vendor** | netease-youdao |
| **Stars** | ⭐ 6600 |
| **npm Package** | `lobsterai` |
| **npm Downloads (30d)** | 52 |
| **Language** | TypeScript |
| **Source** | [lobsterai](https://github.com/netease-youdao/LobsterAI) |
| **Scan Date** | 2026-12-12 |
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

*Scored using [ToolTrust methodology](../methodology.md) · [Raw JSON report](../../data/reports/lobsterai.json)*
