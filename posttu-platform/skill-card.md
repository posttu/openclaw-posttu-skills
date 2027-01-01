# Skill Card: Posttu Platform APIs

This card outlines the governance, identity, and risk mitigations for the Posttu platform APIs skill.

## 1. Identity & Metadata
* **Skill Name**: `posttu-platform`
* **Version**: `2.3.1`
* **Maintainer / Owner**: Posttu Core Team (`support@posttu.com`)
* **Target Integration**: Posttu MCP Server (`/api/v1/mcp`, MCP `2026-07-28` & `2025-11-25` Streamable HTTP)

## 2. Capabilities
This skill enables AI agents to operate connected platform channels via Posttu's v1 platform API:
* Read platform-native posts, comments, DMs, followers and analytics for connected channels.
* Publish, update or delete platform-native content on behalf of the connected account.
* Send and manage direct messages, conversations, moderation (block/mute) and fans/subscribers.
* Manage monetization surfaces (vaults, walls, lists, wallets, tiers, subscriptions) on fan platforms.

## 3. Risks & Mitigations

### Risk A: Destructive or Public Actions
* **Description**: Tools can delete posts, hide comments, block users or send public content on the connected account.
* **Mitigation**:
  - Confirm the action, channel and target with the user before deleting, publishing, sending or changing access.
  - Use read-scoped credentials for lookups. Never use moderation actions to check account status.
  - Prefer draft/approval flows in the `posttu` workspace skill when scheduling content.

### Risk B: Scope Exceedance
* **Description**: Calls fail with `insufficient_scope` when the token lacks `<platform>:read`/`<platform>:write`.
* **Mitigation**:
  - Check the required scope in the platform reference before calling.
  - Surface the missing scope to the user instead of retrying.

### Risk C: Disconnected or Expired Channels
* **Description**: Operations target channels whose upstream token may be expired or revoked.
* **Mitigation**:
  - On upstream auth errors, advise reconnecting the channel in the Posttu dashboard.
