---
description: Find ad campaigns that spend without results
argument-hint: "[days, default 30]"
---

Use the rvz-social skill and the RVZ Social tools to find wasted ad spend over the last $ARGUMENTS days (30 if no number was given).

1. Call `list_accounts` and keep ad accounts only (Meta Ads, Google Ads, TikTok Ads, LinkedIn Ads, Snapchat Ads). If none, say so and stop.
2. Call `top_campaigns` by `spend` and `get_data` grouped by `["provider","campaign"]` for spend, clicks, conversions and revenue.
3. List campaigns with spend but zero conversions, cost per conversion more than twice the account average, or ROAS below 1. Give the money involved and a suggested action for each (pause, cut budget, fix tracking, test new creative).

Use only numbers the tools returned and say how confident you are where conversion tracking looks missing.
