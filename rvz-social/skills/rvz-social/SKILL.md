---
name: rvz-social
description: Analyse the user's social media and advertising performance through the RVZ Social connector (Facebook, Instagram, Meta Ads, Threads, TikTok, TikTok Ads, LinkedIn, LinkedIn Ads, X, YouTube, Pinterest, Snapchat Ads, Google Analytics 4, Google Ads, Search Console, Google Business Profile). Use when the user asks how their posts, pages, channels, campaigns or ad spend are doing, wants a weekly or monthly report, wants to compare platforms or periods, or asks where budget is wasted.
---

# RVZ Social reporting

The RVZ Social connector exposes these tools: `list_accounts`, `list_connectors`, `get_data`, `get_summary`,
`top_campaigns`, `sync_account`, `search` and `fetch`. Data is daily, one row per account, day and campaign (or post).

## Workflow

1. **Know what's connected.** Call `list_accounts` first. If nothing is connected, or the platform the user asked about
   is missing, say so and give them the connect link from `list_connectors`. Never invent numbers.
2. **Check freshness.** If an account's `lastSyncAt` is older than a day, or `status` is `ERROR`/`EXPIRED`, tell the user.
   For `ERROR` you may call `sync_account` once. For `EXPIRED` the user must reconnect at the Connections page.
3. **Pick the smallest query that answers the question.**
   - Headline "how are we doing": `get_summary` (it already compares with the previous period).
   - Breakdowns and trends: `get_data` with `groupBy` such as `["date"]`, `["provider"]`, `["provider","campaign"]`.
   - Best or worst campaigns or posts: `top_campaigns` with the metric that matters (`spend`, `roas`, `engagements`…).
4. **Report.** Lead with the answer in one or two sentences, then a compact table, then two or three specific,
   actionable observations. State the date range used.

## Interpreting the numbers

- `spend`, `revenue`: in each account's own currency. Never add amounts across accounts with different `currency`
  values without saying so.
- `ctr`, `cpc`, `cpm`, `roas` are recomputed from sums, so they're correct after grouping. Ignore them when the
  denominator is 0.
- `followers` is **net new** followers per day, not the total audience.
- Organic TikTok and X rows are grouped by the day a post was published, with lifetime counts for that post.
  Recent posts keep growing, so don't compare a 2-day-old post with a 2-week-old one as if equal.
- Meta, TikTok Ads and Google Ads revise recent conversions for several days. Flag the last 3 days as provisional.
- `impressions` means "views" for organic Instagram, Facebook and Threads, and "page views" for Google Analytics 4.
- `reach` for GA4 is total users.

## Good defaults

- Default period: last 30 days, compared with the 30 days before.
- Weekly report: last 7 full days (exclude today), by platform, plus top 5 campaigns by spend and top 5 posts by engagements.
- Wasted spend: campaigns with spend > 0 and conversions = 0 in the period, sorted by spend.
- Keep tables under 15 rows. Offer the rest as CSV via the REST API (`/api/v1/data?format=csv`).

## Don't

- Don't claim data exists for platforms that aren't connected.
- Don't call `sync_account` repeatedly in a loop; one call per account per question at most.
- Don't present estimated or provisional numbers as final.
