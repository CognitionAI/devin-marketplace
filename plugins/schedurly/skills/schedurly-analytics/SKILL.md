---
name: schedurly-analytics
description: Read social media performance from Schedurly and turn it into an honest report. Use when someone asks how their channels are doing, wants a weekly or monthly social report, wants to compare channels or periods, or wants to know which network to focus on - using only the numbers Schedurly returns.
---

# Channel performance in Schedurly

Needs Schedurly's MCP server (`https://mcp.schedurly.com`) and the `analytics:read` permission. The `schedurly` skill covers setup.

## Which channels report

Call `list_channels` and use channels where `analyticsSupported` is `true`. Networks that report through Schedurly:

| Reports | No analytics through Schedurly |
| --- | --- |
| X, LinkedIn profiles and pages, Facebook, Instagram, Threads, Bluesky, TikTok, YouTube, Pinterest, Google Business Profile, Telegram, Tumblr, WordPress | Mastodon, Discord, Slack, Whop, Ghost, DEV, Hashnode |

Each network reports its own set of metrics. Report what exists and name what doesn't; never fill a gap with an estimate.

## The call

`get_channel_analytics` takes a channel ID and `range`: `7`, `30` or `90` days. It returns:

| Field | Meaning |
| --- | --- |
| `status` | `ready`, `empty` (connected, but no data for the period) or `unsupported` |
| `fetchedAt` | When the numbers were read from the network |
| `metrics[]` | One entry per metric, below |

| Metric field | Meaning |
| --- | --- |
| `label` | The metric's name, such as "Impressions" or "Followers" |
| `total` | The value for the period, or `null` when the network gave none |
| `unit` | `number`, `percent`, `seconds` or `minutes` |
| `aggregation` | How `total` was made: `sum` of the days, `average` of the days, `snapshot` (the latest value, such as a follower count) or `period` (one value the network reports for the whole range) |
| `change` | Percent change against the previous period of the same length, or `null` |
| `points[]` | Daily values: `{ date, value }` |
| `note` | Optional explanation from the network |

`range` defaults to 7. Analytics calls are limited to 20 a minute. For a whole account, call each channel once and summarize; don't loop.

| Error | What to do |
| --- | --- |
| "Analytics timed out. Try again." (504) | The network was slow. Try once more later |
| "Could not load analytics…" (502) | The connection may need attention. The user checks or reconnects the channel at schedurly.com/app |
| `insufficient_scope` (403) | This connection wasn't granted analytics. The user reconnects Schedurly in their AI client and approves it |

## Reading the numbers correctly

- **Don't add snapshots.** A follower count of 1,200 on Monday and 1,210 on Sunday is growth of 10, not 8,000 followers.
- **Don't add averages or percents across channels.** Report engagement rates per channel.
- **Compare like with like.** `change` already compares equal-length periods. Don't compare a 7-day total with a 30-day total.
- **Small numbers swing.** A move from 4 to 8 is +100%. Say the raw numbers alongside the percent.
- **`null` is not zero.** It means the network didn't report that value.
- **Timing.** Networks finalize recent days late, so the last day or two may rise later. Mention `fetchedAt`.

## A report that helps

1. **One line per channel:** the two or three metrics that matter for the user's goal, with the change.
2. **What moved:** the biggest rise and the biggest drop, in plain words.
3. **Why, carefully:** connect a change to what was posted only when the timing lines up. Use `list_posts` and `get_post` to see what went out and when. Say "likely" unless the cause is certain.
4. **One suggestion:** a single change to try next period, such as moving a posting time or repeating a format that worked.

Keep it short. A table for the numbers and a few sentences for the meaning work better than a long narrative.

## Example

> **Last 30 days (read Dec 9, 10:40 AM)**
>
> | Channel | Impressions | Followers | Engagement rate |
> | --- | --- | --- | --- |
> | LinkedIn page | 18,420 (+22%) | 1,310 (+46) | 3.1% |
> | Instagram | 9,880 (−8%) | 2,045 (+12) | Not reported |
>
> LinkedIn grew most after the two behind-the-scenes posts on Dec 2 and Dec 5. Instagram reach dipped in a week with no new Reels. Try one Reel a week before changing anything else.

Every number in a report must come from the response. If the user asks for something Schedurly doesn't return, such as revenue or link clicks on a network that doesn't report them, say so and suggest where they can find it.
