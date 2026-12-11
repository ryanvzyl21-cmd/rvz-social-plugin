<p align="center">
  <img src="https://web-production-be62416e.up.railway.app/logo-512.png" width="96" alt="RVZ Social logo">
</p>

<h1 align="center">RVZ Social for Claude</h1>

<p align="center">
  <b>Ask Claude about your social media and ad performance, see what content works, and draft posts for your approval.</b><br>
  Facebook, Instagram, Meta Ads, Threads, TikTok, TikTok Ads, LinkedIn, X, YouTube, Pinterest, Snapchat Ads, Google Analytics 4, Google Ads, Search Console and Google Business Profile, in one conversation.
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
  <a href="https://web-production-be62416e.up.railway.app/help">Help</a> ·
  <a href="https://web-production-be62416e.up.railway.app/docs">Docs</a>
</p>

---

![RVZ Social home page](assets/screenshots/home.png)

## What you get

| Part | What it does |
|---|---|
| **Connector** | The RVZ Social remote MCP server (`/api/mcp`). Sign in once with OAuth. Tools below. |
| **Skill** | `rvz-social` teaches Claude good habits: check what is connected and how fresh it is, run the smallest query that answers, never invent numbers, and never submit a draft before you've seen it. |
| **`/weekly-report`** | Last 7 full days against the 7 before, per platform, with best and worst performers and three next steps. |
| **`/wasted-spend`** | Ad campaigns spending without conversions, with ROAS below 1, or costing twice the account average per conversion. |
| **`/content-plan`** | Plans posts from your best performers (format, day, time, caption length, hashtags) and, once you agree, sends them to your approval queue. |

### Connector tools

| Tool | What it does |
|---|---|
| `list_accounts` · `list_connectors` | What's connected, how fresh it is, and links to connect more. |
| `get_summary` · `get_data` · `top_campaigns` | Totals with period comparison, breakdowns by day, platform, account or campaign, and best or worst performers. |
| `get_content_insights` | Your top posts and what drives engagement: format, weekday, hour, caption length and hashtags. |
| `list_drafts` · `create_draft` | Read your content queue and add post or ad-campaign drafts to it. **Drafts are never published**: you approve them in RVZ Social or with the Telegram bot. |
| `sync_account` · `search` · `fetch` | Refresh an account; search and fetch for deep research in ChatGPT and Claude. |

## Get started in 4 steps

1. **[Create a free RVZ Social account](https://web-production-be62416e.up.railway.app/login?mode=signup)**: sign up with Microsoft (work, school or personal), Google or email. The Free plan needs no card.
2. **Connect your platforms** on the Connections page. Each one uses that platform's own sign-in; RVZ Social never sees your passwords.
3. **Install the plugin** and ask Claude, for example *"How did Instagram do last month compared with the month before?"*
4. **Optional:** link the [RVZ Social Telegram bot](https://t.me/RVZSocial_bot) from your Profile page to approve drafts with one tap and get a 07:00 summary.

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

Every plan, Free included, has the Claude and ChatGPT connector and the REST API. Paid plans add more sources, accounts, history and unlimited users. Start on the Free plan, no card needed. Coming from Windsor.ai? See [the price comparison](https://web-production-be62416e.up.railway.app/windsor-ai-alternative).

| Plan | Price (billed yearly) | Data sources | Refresh |
|---|---|---|---|
| Free | $0 | 1 | Daily |
| Basic | $15 / month | 3 | Daily |
| Standard | $79 / month | 8 | Hourly |
| Plus | $199 / month | 12 | Hourly |
| Professional | $399 / month | 16 | Every 15 minutes |
| Enterprise | Custom | Up to 250 | Custom |

**[See full pricing](https://web-production-be62416e.up.railway.app/pricing)** · **[Upgrade now](https://web-production-be62416e.up.railway.app/billing)** · Prices also shown in South African rand.

![RVZ Social pricing](assets/screenshots/pricing.png)

## Screenshots

**Dashboard**: every platform's spend, reach, clicks and conversions against the previous period.

![Dashboard](assets/screenshots/dashboard.png)

**Insights**: which formats, days and hours earn the most engagement, with plain-language findings. Click any row for the detail.

| Insights | Detail for one format |
|---|---|
| ![Insights](assets/screenshots/insights.png) | ![Insights detail](assets/screenshots/insights-detail.png) |

**Content approvals**: drafts from the AI, Claude, ChatGPT or the API wait here until you approve, edit, reject or request changes.

![Content approvals](assets/screenshots/content.png)

| Telegram bot | Website chat |
|---|---|
| ![Telegram settings](assets/screenshots/profile-telegram.png) | ![Website chat](assets/screenshots/chat.png) |

| Connectors | Developer docs | Sign up |
|---|---|---|
| ![Connectors](assets/screenshots/connectors.png) | ![Docs](assets/screenshots/docs.png) | ![Sign up](assets/screenshots/signup.png) |

<sub>Signed-in screenshots use demo data.</sub>

## Example questions

- *"Write my weekly report."* → `/weekly-report`
- *"Where am I wasting ad spend this quarter?"* → `/wasted-spend 90`
- *"Which TikTok posts got the most engagement in November?"*
- *"Compare Meta Ads and Google Ads cost per conversion for the last 30 days."*
- *"What kind of Instagram posts work best for me, and when should I post?"*
- *"Plan three LinkedIn posts for next week."* → `/content-plan linkedin 3`

## Privacy and security

- Read-only access to your platform data, through each platform's official API and OAuth. Nothing is posted to any platform by Claude.
- Tokens are encrypted at rest; the connector uses OAuth 2.1 with PKCE.
- [Privacy policy](https://web-production-be62416e.up.railway.app/privacy) · [Terms](https://web-production-be62416e.up.railway.app/terms) · [Data deletion](https://web-production-be62416e.up.railway.app/data-deletion) · [Security policy](SECURITY.md)

## Repository layout

```
.claude-plugin/marketplace.json   marketplace listing this plugin
rvz-social/
  .claude-plugin/plugin.json      plugin manifest (+ icon.png)
  .mcp.json                       RVZ Social remote MCP server
  skills/rvz-social/SKILL.md      reporting skill
  commands/                       /weekly-report, /wasted-spend, /content-plan
assets/screenshots/               README images
```

## Support

Questions or problems: use the chat on [our website](https://web-production-be62416e.up.railway.app), see [Help](https://web-production-be62416e.up.railway.app/help), email ryan@rvzgroup.co.za, or open an [issue](https://github.com/ryanvzyl21-cmd/rvz-social-plugin/issues).

<p align="center">© 2026 RVZ International Group</p>
