---
name: schedurly-campaigns
description: Plan and schedule a series of social media posts with Schedurly - a week of content, a product launch or a repurposing run from one article or video. Use when someone wants a content calendar, a posting cadence, a launch sequence, or many posts scheduled at once.
---

# Campaigns and content calendars in Schedurly

Needs Schedurly's MCP server (`https://mcp.schedurly.com`). The `schedurly` skill covers setup, the tool list and the approval rules.

## Before you write anything

1. **Read what's already scheduled.** `list_posts` sorts by when a post was created, not when it goes out. Page through with `nextCursor`, keep the posts with status `readyToPublish`, and sort them by `scheduleDate` yourself. Avoid stacking two posts on the same channel within a few hours, and fill gaps rather than crowding busy days.
2. **Learn what has worked.** If `analyticsSupported` is true, call `get_channel_analytics` with range 30 for the main channels. Note which channels are growing and what they respond to. Base your advice only on numbers that were returned.
3. **Confirm the basics with the user** if they haven't said:
   - their timezone
   - which channels to use
   - the goal (traffic, signups, awareness, an event)
   - any dates that can't move

## Cadence that is easy to sustain

| Network | Suggested frequency |
| --- | --- |
| LinkedIn | 2–4 a week |
| X, Threads, Bluesky | 1–3 a day |
| Instagram Reels, TikTok | 3–5 a week |
| YouTube | Weekly or every two weeks |
| Pinterest | 3–10 a week |
| Google Business Profile | Weekly |
| Facebook | 3–5 a week |
| Community channels (Discord, Slack, Telegram, Whop) | When there is news |

Treat these as starting points and defer to the user's own data and capacity. Good default times are weekday mornings and lunchtime in the audience's timezone. Suggest testing two time slots, not one "perfect" time.

## A launch

| Timing | What to post |
| --- | --- |
| **T-7 to T-3 days** | Teaser: the problem, behind the scenes |
| **T-1** | "Tomorrow" post on the main channels; heads-up in community channels |
| **Launch day** | Main announcement everywhere, staggered by an hour or two. Community channels at the same minute as the public posts |
| **T+1 to T+3** | Proof: first results, customer quote, demo clip, FAQ |
| **T+7** | Recap or lessons learned |

Save the whole sequence as drafts first. Show the user the calendar as a table (date, time, channel, first line). Once they approve, schedule each draft with its `draftId` and a new idempotency key. Scheduled posts can't be edited later, only cancelled and recreated, so make the corrections while they are drafts.

## Repurposing long content

From one article or video, a week can look like:

| Day | Post |
| --- | --- |
| Mon | LinkedIn: the core lesson; X: the key number |
| Tue | Short vertical clip to Reels and TikTok, if a video exists |
| Wed | Pinterest how-to pin; Bluesky or Threads: a quotable line |
| Thu | LinkedIn: the story behind it, or a mistake |
| Fri | X or Threads: a question to the audience; newsletter or community post with the link |

Each post gets its own angle. The `social-writing` skill covers how to write each one.

## Scheduling many posts

- Each `create_post` is a separate request with its own idempotency key. A readable key works well, for example `launch-2026-03-18-linkedin-0900`.
- Group channels that share the same time into one post, with per-channel text in `socialSettings` and `perPlatform`.
- Mind the rate limit of 120 requests a minute. A week of content fits easily, but don't loop analytics calls.
- After scheduling, list the results back to the user:

  | Date | Time | Channels | Post ID |
  | --- | --- | --- | --- |

  Tell them they can change anything in the app.

## Checking results afterwards

A few days after the posts go out:
- `get_post` shows each network's status and live URL.
- `get_channel_analytics` shows the channel trend.

Summarize what moved and suggest one change for next time.
