# RVZ Social plugin for Claude

Connects Claude to [RVZ Social](https://web-production-be62416e.up.railway.app), which gathers your social media and advertising data in one place.

**Includes**
- The RVZ Social connector (remote MCP server, sign in with OAuth): `list_accounts`, `list_connectors`, `get_data`, `get_summary`, `top_campaigns`, `sync_account`, `search`, `fetch`, `get_content_insights`, `list_drafts`, `create_draft`.
- The `rvz-social` skill, which teaches Claude good reporting habits (check freshness, smallest query, never invent numbers).
- Commands: `/weekly-report`, `/wasted-spend` and `/content-plan`.
- Drafts Claude writes are never published by the plugin: they wait for your approval in RVZ Social or the RVZ Social Telegram bot.

**Setup**
1. Create a free RVZ Social account and connect your platforms on the Connections page.
2. Install this plugin. The first time Claude uses a tool, you'll be asked to sign in to RVZ Social.

**Install in Claude Code**
```
/plugin marketplace add ryanvzyl21-cmd/rvz-social-plugin
/plugin install rvz-social@rvz-social
```

Help: https://web-production-be62416e.up.railway.app/help · Docs: https://web-production-be62416e.up.railway.app/docs · Privacy: https://web-production-be62416e.up.railway.app/privacy
