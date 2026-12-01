# Moordeck

**Local-First Isolated Browser Workspaces & AI Agent Runtime**

**本地优先的隔离浏览器工作区与 AI Agent 运行时**

---

## Platform Highlights / 核心能力

- **Zero-Login Local Mode (`Moordeck.app`)**: Run 5 isolated browser workspaces and single-window MCP / Local API automation on macOS Apple Silicon (`arm64`) or Linux x64 (`mdkd`) immediately after download, with encrypted local credential storage.
- **Signed Isolated Chromium Kernels**: Per-workspace signed browser kernels aligning device & locale traits, Canvas/WebGL, OS fonts, timezone, and WebRTC/UDP containment.
- **Zero-CDP Native IPC, 12-Tool MCP & `mdk` CLI**: Drive workspaces over kernel-native IPC (zero exposed DevTools ports), Streamable HTTP & stdio MCP (`http://127.0.0.1:9112/mcp` / `mdk mcp`), deterministic zero-LLM Flows, NetTap `curl_cffi` handoff, or Playwright/Puppeteer Local API (`http://127.0.0.1:9112`).
- **Envelope-Encrypted Cloud Sync & Lease Locks**: Optional passwordless team workspaces on [moordeck.com](https://moordeck.com) with multi-device synchronization, 30-day cloud recycle bin, and exclusive workspace lease locks.
- **Open Agent Discovery & Free Diagnostics**: Public Streamable HTTP MCP server at `https://moordeck.com/mcp`, `Accept: text/markdown` content negotiation, OpenAPI 3.1, `SKILL.md`, and stateless environment, IP, and AI region checks.

---

## Quick Links / 快速入口

| Resource | URL |
|---|---|
| **Website (EN / 中文)** | <https://moordeck.com> · <https://moordeck.com/zh> |
| **AI Runtime & Zero-CDP MCP** | <https://moordeck.com/ai> · [moordeck/skills](https://github.com/moordeck/skills) |
| **Download Client & CLI** | <https://moordeck.com/download> |
| **Pricing & Plans** | <https://moordeck.com/pricing> (`Free $0` · `Solo $79` · `Pro $9/mo` · `Team $29/mo`) |
| **Official Documentation Repo** | [moordeck/docs](https://github.com/moordeck/docs) · <https://moordeck.com/docs> |
| **Official Releases & Checksums** | [moordeck/releases](https://github.com/moordeck/releases) |
| **Free Diagnostics** | [/check](https://moordeck.com/check) (82-Vector Environment Audit) · [/ip](https://moordeck.com/ip) (Proxy & Egress Audit) · [/ai-check](https://moordeck.com/ai-check) (AI Region Readiness) |
| **Agent Discovery & MCP** | [llms.txt](https://moordeck.com/llms.txt) · [MCP Endpoint](https://moordeck.com/mcp) · [SKILL.md](https://moordeck.com/skill.md) |
| **Homebrew (macOS)** | `brew install --cask moordeck/tap/moordeck` ([moordeck/homebrew-tap](https://github.com/moordeck/homebrew-tap)) |

<sub>Source code repositories remain private; the `moordeck` organization hosts public documentation, release checksums, issue tracking, Homebrew casks, and agent skills.</sub>
