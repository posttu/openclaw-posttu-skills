---
name: posttu-scraper
description: "Scrape public social media data at scale without requiring OAuth channel connections. Use this skill when the user wants to fetch public profile details, videos, comments, posts, followers, transcripts, or search results from TikTok, Instagram, YouTube, X (Twitter), LinkedIn, Facebook, Reddit, and other supported platforms."
---

# Posttu Scraper Unified Skill

This skill teaches the agent how to retrieve public social media information using Posttu's 164 public scraper MCP tools (`scrape_*`) at `https://posttu.com/api/v1/mcp` or REST endpoints (`https://posttu.com/api/v1/scrape/*`). Full docs: [docs.posttu.com](https://docs.posttu.com/mcp-reference/scrapers/overview).

## Prerequisites & Scopes

- Requires the `scrape:read` scope (or `mcp:full`) on the Posttu Developer API Key or OAuth 2.1 access token.
- No OAuth social channel connection is required; all endpoints query public social data.
- Scraper calls consume organization scrape credits — bound pagination depth and page sizes, and confirm with the user before running high-volume loops.

## References

For detailed instructions, tool names, and parameter examples, refer to the reference guide:
- **[scrape.md](references/scrape.md)**
