# Skill Card: Posttu Scraper

This card outlines the governance, identity, and risk mitigations for the Posttu scraper skill.

## 1. Identity & Metadata
* **Skill Name**: `posttu-scraper`
* **Version**: `2.0.1`
* **Maintainer / Owner**: Posttu Core Team (`support@posttu.com`)
* **Target Integration**: Posttu MCP Server (`/api/v1/mcp`, Streamable HTTP `2026-07-28` & `2025-11-25`), REST API (`/api/v1/scrape/*`), and `@posttu/sdk`
* **Required Scope**: `scrape:read` (or `mcp:full`)

## 2. Capabilities
This skill enables AI agents to query public social media APIs via Posttu's server proxy (164 tools):
* Scrape creator profiles and account statistics across 27+ platforms.
* Retrieve video feeds, reels, stories, and individual post metrics.
* Extract comments, playlists, and transcript captions.
* Search keywords, hashtags, or creators on supported networks.

## 3. Risks & Mitigations

### Risk A: High API Credit Consumption
* **Description**: The agent issues a large volume of scraping requests or paginates indefinitely, depleting organization credits.
* **Mitigation**:
  - Limit page size and pagination depth on every request.
  - Inform the user before executing high-credit or multi-page scraping loops.
