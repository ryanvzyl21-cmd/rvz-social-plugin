<p align="center">
  <img src="https://web-production-be62416e.up.railway.app/logo-512.png" width="96" alt="RVZ Social logo">
</p>

<h1 align="center">RVZ Social for Claude</h1>

<p align="center">
  <b>Ask Claude about your social media and ad performance.</b><br>
  Facebook, Instagram, Meta Ads, Threads, TikTok, LinkedIn, YouTube, Snapchat Ads, Google Analytics 4, Google Ads, Search Console and Google Business Profile — in one conversation.
</p>

<p align="center">
  <a href="https://github.com/ryanvzyl21-cmd/rvz-social-plugin/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ryanvzyl21-cmd/rvz-social-plugin?color=4f46e5"></a>
  <img alt="Claude plugin" src="https://img.shields.io/badge/Claude-plugin-db2777">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-remote%20HTTP%20%2B%20OAuth-4f46e5">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-proprietary-555"></a>
</p>

<p align="center">
  <a href="https://web-production-be62416e.up.railway.app/login?mode=signup"><b>Create a free account</b></a> ·
  <a href="https://web-production-be62416e.up.railway.app/login">Sign in</a> ·
  <a href="https://web-production-be62416e.up.railway.app/pricing">Pricing</a> ·
  <a href="https://web-production-be62416e.up.railway.app/billing">Upgrade to a paid plan</a> ·
  <a href="https://web-production-be62416e.up.railway.app/docs">Docs</a>
</p>

---

![RVZ Social home page](https://web-production-be62416e.up.railway.app/screenshots/home.png)

## What you get

| Part | What it does |
|---|---|
| **Connector** | The RVZ Social remote MCP server (`/api/mcp`). Tools: `list_accounts`, `list_connectors`, `get_data`, `get_summary`, `top_campaigns`, `sync_account`, `search`, `fetch`. Sign in once with OAuth. |
| **Skill** | `rvz-social` teaches Claude good reporting habits: check what is connected and how fresh it is, run the smallest query that answers, never invent numbers. |
| **`/weekly-report`** | Last 7 full days against the 7 before, per platform, with best and worst performers and three next steps. |
| **`/wasted-spend`** | Ad campaigns spending without conversions, with ROAS below 1, or costing twice the account average per conversion. |

## Get started in 3 steps

1. **[Create a free RVZ Social account](https://web-production-be62416e.up.railway.app/login?mode=signup)** — sign up with Microsoft, Google or email.
2. **Connect your platforms** on the Connections page. Each one uses that platform's own sign-in; RVZ Social never sees your passwords.
3. **Install the plugin** and ask Claude, for example *"How did Instagram do last month compared with the month before?"*

### Install in Claude Code

```
/plugin marketplace add ryanvzyl21-cmd/rvz-social-plugin
/plugin install rvz-social@rvz-social
```

### Use in Claude.ai or ChatGPT without the plugin

Add a custom connector with this URL and sign in when asked:

```
https://web-production-be62416e.up.railway.app/api/mcp
```

## Plans

Every plan includes every connector, the REST API and the Claude and ChatGPT connector. New accounts get a 30-day trial of paid features.

| Plan | Price (billed yearly) | Data sources | Refresh |
|---|---|---|---|
| Free | $0 | 1 | Daily |
| Basic | $15 / month | 3 | Daily |
| Standard | $79 / month | 8 | Hourly |
| Plus | $199 / month | 12 | Hourly |
| Professional | $399 / month | 16 | Every 15 minutes |
| Enterprise | Custom | Up to 250 | Custom |

**[See full pricing](https://web-production-be62416e.up.railway.app/pricing)** · **[Upgrade now](https://web-production-be62416e.up.railway.app/billing)** · Prices also shown in South African rand.

![RVZ Social pricing](https://web-production-be62416e.up.railway.app/screenshots/pricing.png)

## Screenshots

| Connectors | Docs |
|---|---|
| ![Connectors](https://web-production-be62416e.up.railway.app/screenshots/connectors.png) | ![Docs](https://web-production-be62416e.up.railway.app/screenshots/docs.png) |

| Sign up |
|---|
| ![Sign up](https://web-production-be62416e.up.railway.app/screenshots/signup.png) |

## Example questions

- *"Write my weekly report."* → `/weekly-report`
- *"Where am I wasting ad spend this quarter?"* → `/wasted-spend 90`
- *"Which TikTok posts got the most engagement in November?"*
- *"Compare Meta Ads and Google Ads cost per conversion for the last 30 days."*

## Privacy and security

- Read-only access to your platform data, through each platform's official API and OAuth.
- Tokens are encrypted at rest; the connector uses OAuth 2.1 with PKCE.
- [Privacy policy](https://web-production-be62416e.up.railway.app/privacy) · [Terms](https://web-production-be62416e.up.railway.app/terms) · [Data deletion](https://web-production-be62416e.up.railway.app/data-deletion) · [Security policy](SECURITY.md)

## Repository layout

```
.claude-plugin/marketplace.json   marketplace listing this plugin
rvz-social/
  .claude-plugin/plugin.json      plugin manifest (+ icon.png)
  .mcp.json                       RVZ Social remote MCP server
  skills/rvz-social/SKILL.md      reporting skill
  commands/                       /weekly-report, /wasted-spend
```

## Support

Questions or problems: open an [issue](https://github.com/ryanvzyl21-cmd/rvz-social-plugin/issues) or see the [docs](https://web-production-be62416e.up.railway.app/docs).

<p align="center">© 2026 RVZ International Group</p>
