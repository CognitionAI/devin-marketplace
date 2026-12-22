---
name: schedurly
description: Connect an AI agent to Schedurly and use its MCP tools safely. Use whenever a task touches someone's Schedurly account - finding their connected social channels, saving or scheduling a post, cancelling a queued post, uploading media or reading performance - and before using the other schedurly-* skills.
---

# Schedurly

Schedurly is the social media scheduler built for AI agents. Its MCP server lets you read the user's connected channels, save and schedule posts once the user approves, upload media and read channel performance.

## Setup

| Need | Details |
| --- | --- |
| MCP server | `https://mcp.schedurly.com` (streamable HTTP). Sign-in is OAuth: the first call opens a browser where the user approves access |
| Account | An active Schedurly plan and at least one connected channel |
| Channels | Connected only in the app at https://schedurly.com/app. You cannot connect, disconnect or reconnect a channel for the user |

If a write tool returns `insufficient_scope`, this connection was granted read-only access. Call `get_account` to see what was granted. The user disconnects Schedurly in their AI client, connects again and approves posting, media and analytics access.

## Related skills

| Skill | Use it for |
| --- | --- |
| `schedurly-posting` | The `create_post` format, per-network settings and examples |
| `schedurly-media` | Uploading or reusing images and video |
| `schedurly-campaigns` | A week of content, a launch, repurposing long content |
| `schedurly-analytics` | Reading channel performance and writing reports |
| `social-writing` | Writing copy that fits each network |

Install the set with `npx skills add schedurly/skills`. If one isn't installed, follow this skill and ask the user before guessing a setting.

## Tools

| Tool | Purpose | Changes data |
| --- | --- | --- |
| `get_account` | Plan name and the permissions this connection was granted | No |
| `list_channels` | Connected channels: `id`, `platform`, `name`, `username`, `status`, `analyticsSupported` | No |
| `get_channel_options` | Required settings for one channel, destination IDs for Slack, Discord and Hashnode, and creator limits for TikTok | No |
| `list_pinterest_boards` | Boards for a Pinterest channel: `{ boards: [{ value, label }] }`, where `value` is the `boardId` | No |
| `list_posts` | Drafts, scheduled and finished posts, **newest created first** (not by date). `limit` 1–100 (default 25); page with `before` = `nextCursor` | No |
| `get_post` | One post's status and, once published, each network's result and live URL. Accepts the post ID or a webhook's log ID | No |
| `list_media` | Images and videos already in the library, newest first | No |
| `prepare_media_upload` / `complete_media_upload` | Two-step upload of a new file | Yes |
| `create_post` | Save a draft, update a draft, or schedule a post | Yes |
| `cancel_post` | **Permanently deletes** a draft or scheduled post, before publishing starts | Yes, cannot be undone |
| `get_channel_analytics` | One channel's metrics for the last 7, 30 or 90 days | No |

## The workflow

1. **Find the channels.** Call `list_channels` at the start of every task; never reuse IDs from memory. Match what the user said ("my LinkedIn", "the company page") by `platform` and `name`.
   - No match: tell the user that channel isn't connected and send them to schedurly.com/app. Never post to a different account instead.
   - Several matches, such as two X accounts: ask which one.
   - `status` is `reconnect`: it can't be scheduled until the user reconnects it in the app. Drafts still work.
2. **Read the channel options.** Call `get_channel_options` for every channel you will post to. It lists what that network needs, such as a Slack channel ID, a Pinterest board or TikTok consent.
3. **Write a version for each network,** not one caption pasted everywhere. One `create_post` call can carry different text per channel.
4. **Add media if needed.** A post carries at most one file (`mediaId`). Check `list_media` before uploading.
5. **Save a draft, or schedule with approval.**
   - **Draft:** call `create_post` without `scheduleDate`. Default to a draft whenever the user hasn't clearly asked for a time.
   - **Schedule:** first show the user, in one message, the exact text per channel, the media, the channels by name, the date and time in their timezone, and every setting you chose. Wait for a clear yes, then call `create_post` with `confirmPublish: true` and an ISO 8601 `scheduleDate` with an offset, such as `2026-12-14T09:00:00-05:00`.
   - **Change a scheduled post:** there is no edit or reschedule. Show the change, `cancel_post` the old one (which deletes it), then create the new version.
6. **Confirm.** Report the post ID, its status (`draft` or `readyToPublish`) and the scheduled time. After the time passes, `get_post` shows each network's result and live URL.

## Rules you must keep

1. **Never schedule without explicit approval** of the exact content, channels, time and settings. "Post this every day next week" approves the plan only after you have shown the filled-in posts.
2. **Never choose consent or disclosure settings for the user.** TikTok visibility, interactions, commercial disclosure and publishing consent, and YouTube visibility, made-for-kids, synthetic-media and paid-promotion settings are their decision. Ask, offering only the options the channel allows.
3. **Never invent numbers.** If analytics are `unsupported`, `empty` or `null`, say so. Don't estimate reach, followers or engagement.
4. **One idempotency key per new post** (16–128 characters: letters, digits, `-` and `_`). See the retry table below.
5. **Cancelling deletes.** Confirm before cancelling anything the user didn't name. `cancel_post` can't remove a post that's already live; the user deletes that on the network.
6. **Stay inside what was asked.** Don't add channels, hashtags, links or media without saying so in your review message.

## Retries

| What happened | What to do |
| --- | --- |
| Timeout, or no response | Retry once with the same key and body. A finished request returns its result, with no duplicate |
| `request_in_progress` (409) or `server_error` (500) | Don't reuse that key. Check `list_posts`; send again with a **new** key only if the post isn't there |
| Validation error (4xx) | The same key returns the same error. Fix the input and use a **new** key |
| `idempotency_conflict` (409) | The key was used with a different body. Use a new key |

Every error message and its fix: [references/errors.md](references/errors.md).

## Limits

| Limit | Value |
| --- | --- |
| Requests | 120 a minute per account, counting every MCP call; within that, 20 analytics calls and 10 upload preparations |
| Channels per post | Up to 30, each once. Only one YouTube, TikTok, Instagram and Pinterest account per post |
| Text | `content` up to 10,000 characters; the whole request up to 100,000 bytes; tighter per network |
| Video | Up to 500 MB and 600 seconds |
| Images | Up to 20 MB |
