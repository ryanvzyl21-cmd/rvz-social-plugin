# Changelog

## 1.2.0 — 2026-12-11

- New data source: WhatsApp Business (messages sent, delivered and read, template clicks, and what Meta charged).
  The skill explains how these map to the standard metrics. Connecting it needs Meta's approval, which is in progress.
- Drafts can now also be approved in the RVZ Social assistant on WhatsApp, as well as Telegram.

## 1.1.0 — 2026-12-11

- New connector tools: `get_content_insights` (what content works: format, day, hour, caption length, hashtags),
  `list_drafts` and `create_draft` (drafts go to the user's approval queue; nothing is published).
- New `/content-plan` command: plans posts from your best performers and submits them for approval.
- The `rvz-social` skill now covers content insights and the draft approval workflow.
- README: new screenshots (Dashboard, Insights, Content approvals, Telegram, website chat), stored in this repo.
- Removed the 30-day trial claim from the README; the Free plan is the way to try RVZ Social.

## 1.0.0 — 2026-12-10

First release.

- RVZ Social remote MCP connector with OAuth sign-in.
- `rvz-social` reporting skill.
- `/weekly-report` and `/wasted-spend` commands.
- Plugin icon and privacy policy URL in the manifest.
