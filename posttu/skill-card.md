# Skill Card: Posttu Workspace

This card outlines the governance, identity, and risk mitigations for the Posttu workspace skill.

## 1. Identity & Metadata
* **Skill Name**: `posttu`
* **Version**: `2.3.0`
* **Maintainer / Owner**: Posttu Core Team (`support@posttu.com`)
* **Target Integration**: Posttu MCP Server (`/api/v1/mcp`, MCP `2026-07-28` & `2025-11-25` Streamable HTTP), REST API (`/api/v1/*`), and `@posttu/sdk`

## 2. Capabilities
This skill enables AI agents to interact with the Posttu workspace API to:
* Discover connected channels, finalize uploaded media, and draft, schedule, update, delete, approve, reject, or bulk-upload social media content.
* Reconcile post receipts by ID and stop one automatic retry sequence after confirmation.
* Query chronological publishing schedules and manage workspace tags.
* Read, triage, moderate, and reply to direct messages, comments, mentions, and social listening monitors in the unified inbox.
* Create, configure, dry-run, attach, activate, convert, and monitor Simple Automations (`/api/v1/automations/*`) and DAG automation workflows (`/api/v1/workflow/*`).

## 3. Risks & Mitigations

### Risk A: Unauthorized or Unintended Public Posting
* **Description**: The agent schedules or immediately publishes incorrect or unapproved content to public social channels.
* **Mitigation**:
  - Prefer `isDraft: true` or `postDetails.base.assignedApprovers` when preparing sensitive or unreviewed content.
  - Require explicit user confirmation before invoking `create_post` with `isDraft: false` (especially when `shouldPostImmediately: true`) or `bulk_upload_posts`.

### Risk B: Unintended Direct Messages, Comments, or Mass Broadcasts
* **Description**: The agent sends public comments, private DMs, or bulk creator broadcasts to customers/fans.
* **Mitigation**:
  - Keep a strict human-in-the-loop review before calling `send_message`, `send_comment`, or `send_mass_message` (all marked `destructiveHint` / `openWorldHint` in MCP tool annotations).
  - Verify `platform`, `channelId`, and target `chatId` / `inboxItemId` via `list_channels` and `list_inbox` before sending.

### Risk C: Accidental Deletion or Irreversible Moderation
* **Description**: The agent deletes posts, tags, inbox items, workflows, or workflow steps, or hides/reports comments upstream.
* **Mitigation**:
  - Verify exact target IDs before invoking destructive tools (`delete_post`, `delete_tag`, `delete_inbox_item`, `delete_automation`, `delete_workflow`, `delete_workflow_step`, `reject_posts`, `cancel_workflow_run`).
  - Confirm destructive actions with the user prior to execution.

Webhook destinations can receive sensitive workspace data. Confirm the destination and filters before creating or changing a subscription. Treat delivery samples as private.
