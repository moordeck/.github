# Moordeck

**Local-First Isolated Browser Workspaces & AI Agent Runtime**

**本地优先的隔离浏览器工作区与 AI Agent 运行时**

[![Moordeck MCP connector](https://glama.ai/mcp/connectors/com.moordeck/moordeck/badges/score.svg)](https://glama.ai/mcp/connectors/com.moordeck/moordeck)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.jiangqizheng%2Fmoordeck-0A66C2?style=flat&logo=modelcontextprotocol&logoColor=white)](https://registry.modelcontextprotocol.io/v0/servers?search=moordeck)
[![Context7](https://img.shields.io/badge/Context7-moordeck%2Fdocs-10B981?style=flat)](https://context7.com/moordeck/docs)
[![skills.sh](https://img.shields.io/badge/skills.sh-moordeck-111827?style=flat)](https://skills.sh/moordeck/skills/moordeck)
[![ClawHub](https://img.shields.io/badge/ClawHub-v0.2.17-6366F1?style=flat)](https://clawhub.ai/jiangqizheng/skills/moordeck)
[![Peerlist](https://img.shields.io/badge/Peerlist-Moordeck-00AA45?style=flat)](https://peerlist.io/jqzcore/project/moordeck)
[![Homebrew Cask](https://img.shields.io/badge/Homebrew-moordeck%2Ftap%2Fmoordeck-FBB040?style=flat&logo=homebrew&logoColor=white)](https://github.com/moordeck/homebrew-tap)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20arm64%20%7C%20Linux%20x64-475569?style=flat)](https://moordeck.com/download)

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
