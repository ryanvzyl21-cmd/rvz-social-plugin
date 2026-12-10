---
description: Weekly performance report across every connected social and ad account
argument-hint: "[platform or account, optional]"
---

Use the rvz-social skill and the RVZ Social tools to write a weekly report for the last 7 full days compared with the 7 days before.

Scope: $ARGUMENTS (if empty, cover every connected account).

1. Call `list_accounts`. If nothing relevant is connected, say so and share the connect link from `list_connectors`; stop.
2. Call `get_summary` for the period, then `get_data` grouped by `provider` for the per-platform table.
3. Call `top_campaigns` for the best and worst 5 by the metric that matters for each platform type (engagements for organic, spend and ROAS for ads).
4. Write: a three-line headline, a per-platform table (metric, this week, last week, change %), the top and bottom performers, and three concrete next steps. Flag stale or errored accounts.

Use only numbers the tools returned. Show currency as returned.
