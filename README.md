# OpenClaw & ClawHub Skills for Posttu

[![ClawHub](https://img.shields.io/badge/ClawHub-posttu-6D28D9?style=flat-square)](https://clawhub.ai)
[![MCP Server](https://img.shields.io/badge/MCP-650%2B_Tools-111827?style=flat-square)](https://docs.posttu.com/mcp-server)
[![Docs](https://img.shields.io/badge/Docs-docs.posttu.com-6D28D9?style=flat-square)](https://docs.posttu.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

First-party modular **OpenClaw** and **ClawHub** agent skills for [Posttu](https://posttu.com) — the unified social media API and remote Streamable HTTP Model Context Protocol (MCP) server spanning **18+ social and creator platforms**.

Each skill uses progressive disclosure (`SKILL.md` + domain-scoped `references/*.md` + `skill-card.md`) so autonomous agents only load the schemas and endpoints required for the user's request.

---

## Included Skills

| Skill | Path | Scope | Description |
| :--- | :--- | :--- | :--- |
| **`posttu`** | [`./posttu`](./posttu) | Core workspace | Scheduling, drafts, bulk uploads, approvals, calendars, tags, unified inbox, social listening, and DAG automation workflows. |
| **`posttu-platform`** | [`./posttu-platform`](./posttu-platform) | 18+ connected channels (456 tools) | Platform-native actions on connected X, LinkedIn, Instagram, TikTok, YouTube, Threads, Bluesky, Facebook, Reddit, Pinterest, Snapchat, Mastodon, Google Business, OnlyFans, Fansly, Fanvue, and RedGIFs accounts. |
| **`posttu-scraper`** | [`./posttu-scraper`](./posttu-scraper) | 27+ public networks (164 tools) | Unauthenticated public profile, video, post, comment, search, and transcript extraction (requires `scrape:read`). |

---

## Installation

### Option 1: Install via ClawHub CLI

```bash
clawhub install posttu/posttu
clawhub install posttu/posttu-platform
clawhub install posttu/posttu-scraper
```

### Option 2: Install Manually into OpenClaw

```bash
git clone https://github.com/posttu/openclaw-posttu-skills.git
cp -r openclaw-posttu-skills/posttu openclaw-posttu-skills/posttu-platform openclaw-posttu-skills/posttu-scraper ~/.openclaw/workspace/skills/
openclaw skills list
openclaw gateway restart
```

---

## Configure the Posttu MCP Server

Add Posttu's hosted Streamable HTTP MCP server to `~/.codex/config.toml` (or `.codex/config.toml`):

```toml
[mcp_servers.posttu]
url = "https://posttu.com/api/v1/mcp"
bearer_token_env_var = "POSTTU_API_KEY"
```

Generate a scoped Developer API Key in **Posttu Dashboard → Settings → API Keys**, or authenticate via OAuth 2.1 RFC 9728 discovery (`https://posttu.com/.well-known/oauth-protected-resource/api/v1/mcp`).

---

## Links

- **Posttu Platform**: [https://posttu.com](https://posttu.com)
- **OpenClaw Integration Docs**: [https://docs.posttu.com/openclaw](https://docs.posttu.com/openclaw)
- **MCP Server Reference**: [https://docs.posttu.com/mcp-server](https://docs.posttu.com/mcp-server)
- **MCP Config & Code Examples**: [github.com/posttu/posttu-mcp-examples](https://github.com/posttu/posttu-mcp-examples)

## License

MIT License. See [LICENSE](./LICENSE).
