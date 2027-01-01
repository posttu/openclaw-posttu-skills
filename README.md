# OpenClaw & ClawHub Skills for Posttu

[![ClawHub](https://img.shields.io/badge/ClawHub-posttu-6D28D9?style=flat-square)](https://clawhub.ai)
[![MCP Server](https://img.shields.io/badge/MCP-764_Tools-111827?style=flat-square)](https://docs.posttu.com/mcp-server)
[![Docs](https://img.shields.io/badge/Docs-docs.posttu.com-6D28D9?style=flat-square)](https://docs.posttu.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

First-party modular **OpenClaw** and **ClawHub** agent skills for [Posttu](https://posttu.com) — the unified social media API and remote Streamable HTTP Model Context Protocol (MCP) server spanning **18+ social and creator platforms**.

Each skill uses progressive disclosure (`SKILL.md` + domain-scoped `references/*.md` + `skill-card.md`) so autonomous agents only load the schemas and endpoints required for the user's request.

---

## Included Skills

| Skill | Path | Scope | Description |
| :--- | :--- | :--- | :--- |
| **`posttu`** | [`./posttu`](./posttu) | Core workspace | Clipper, scheduling, drafts, bulk uploads, approvals, calendars, tags, unified inbox, social listening, and DAG automation workflows. |
| **`posttu-platform`** | [`./posttu-platform`](./posttu-platform) | 18+ connected channels (472 tools) | Platform-native actions on connected X, LinkedIn, Instagram, TikTok, YouTube, Threads, Bluesky, Facebook, Reddit, Pinterest, Snapchat, Mastodon, Google Business, OnlyFans, Fansly, Fanvue, and RedGIFs accounts. |
| **`posttu-scraper`** | [`./posttu-scraper`](./posttu-scraper) | 27+ public networks (164 tools) | Unauthenticated public profile, video, post, comment, search, and transcript extraction (requires `scrape:read`). |

---

## Installation

### Option 1: Install via ClawHub CLI

```bash
clawhub install @posttu/posttu
clawhub install @posttu/posttu-platform
clawhub install @posttu/posttu-scraper
```

### Option 2: Install Manually into OpenClaw

```bash
git clone https://github.com/posttu/openclaw-posttu-skills.git
cp -r openclaw-posttu-skills/posttu openclaw-posttu-skills/posttu-platform openclaw-posttu-skills/posttu-scraper ~/.openclaw/workspace/skills/
openclaw skills list
openclaw gateway restart
```

---

## Search the unified inbox

Use `search_inbox` on Simple or Full MCP with the `inbox:read` scope. Try a natural-language query such as `messages from @sam about late deliveries last week`, or combine a sender and a filter with `from:"Sam Lee" is:unread`. Search returns stored inbox items and leaves their read status unchanged. See the [inbox search guide](https://docs.posttu.com/guides/searching-inbox) for filters and pagination.

## Use Clipper with your agent

For the example below, open [Simple MCP](https://posttu.com/dashboard/clipper?agents=simple) and select **Use a key**. For [Full MCP](https://posttu.com/dashboard/clipper?agents=full), choose **Use a key** on that profile and change the server URL below. The [REST key form](https://posttu.com/dashboard/clipper?agents=api) issues keys for REST, the SDK and CLI commands. Each Clipper-only key is tied to the selected endpoint. Request `clipper:read` explicitly. Additional scopes cover transcript excerpts, edits, paid work, private drafts and recurring rules. The [Clipper guide](https://docs.posttu.com/guides/clipper) walks through a private recording, a capped job and a reviewed draft.

| Connection | Remote Streamable HTTP endpoint | Maximum tools | Clipper tools |
| --- | --- | ---: | ---: |
| Simple | `https://posttu.com/api/v1/mcp/simple` | 81 | 28 |
| Full | `https://posttu.com/api/v1/mcp` | 764 | 46 |

The set returned by `tools/list` depends on the client, member and explicit grants. Simple can inspect projects, prepare private drafts and start approved jobs. Full adds file imports, private story assembly, transcript downloads, advanced analysis and opt-in job events. The [REST API](https://docs.posttu.com/api-reference/clipper/overview) also exposes a capabilities request.

## Configure OpenClaw

In [OpenClaw’s MCP settings](https://docs.openclaw.ai/tools/mcp), merge this entry into `~/.openclaw/openclaw.json` and supply `POSTTU_API_KEY` in the gateway environment. Select the endpoint for your grant. Start by asking the agent to list your five most recent Clipper projects.

```json
{
  "mcp": {
    "servers": {
      "posttu": {
        "url": "https://posttu.com/api/v1/mcp/simple",
        "transport": "streamable-http",
        "headers": { "Authorization": "Bearer ${POSTTU_API_KEY}" }
      }
    }
  }
}
```

You can also generate a configuration with `posttu mcp config --client openclaw --profile simple` using [Posttu CLI 2.7](https://docs.posttu.com/cli) or use [OAuth](https://docs.posttu.com/authentication) for a member connection.

---

## Links

- **Posttu Platform**: [https://posttu.com](https://posttu.com)
- **OpenClaw Integration Docs**: [https://docs.posttu.com/openclaw](https://docs.posttu.com/openclaw)
- **MCP Server Reference**: [https://docs.posttu.com/mcp-server](https://docs.posttu.com/mcp-server)
- **MCP Config & Code Examples**: [github.com/posttu/posttu-mcp-examples](https://github.com/posttu/posttu-mcp-examples)

## License

MIT License. See [LICENSE](./LICENSE).
