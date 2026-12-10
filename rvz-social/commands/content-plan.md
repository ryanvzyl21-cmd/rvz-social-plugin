---
description: Plan next week's posts from what performed best, and send them to RVZ Social for approval
argument-hint: "[platform, number of posts or brief, optional]"
---

Use the rvz-social skill and the RVZ Social tools to plan upcoming posts from the user's own results.

Request: $ARGUMENTS (if empty: 3 posts for the platform with the most posts in the last 90 days).

1. Call `list_accounts`. If no organic social account is connected (Instagram, Facebook Pages, TikTok, LinkedIn Pages, Threads, YouTube), say so, share the connect link from `list_connectors`, and stop.
2. Call `get_content_insights` (90 days, filtered to the platform if one was named). Note the best format, weekday, hour (South African time), caption length and hashtag count, and the top posts.
3. Call `list_drafts` with status `PENDING_APPROVAL` and `CHANGES_REQUESTED` so you don't duplicate drafts already waiting, and follow any change request in them.
4. Write each post to match what worked: format, length, hashtags, and a suggested day and time. Explain in one line per post why it should perform, citing the numbers.
5. Show the user the drafts and ask before submitting. When they agree, call `create_draft` once per post (use `replacesDraftId` when revising a draft that has a change request).
6. Finish with the review link the tool returns. Say clearly that nothing is published until they approve it in RVZ Social or with the Telegram bot.

Never invent performance numbers. If there are fewer than 10 posts in the period, say the patterns are early signals.
