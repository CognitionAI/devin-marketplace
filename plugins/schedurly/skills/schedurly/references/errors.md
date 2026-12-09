# When a call fails

Errors come back as `{"error": {"code": "...", "message": "..."}}`. Messages are written for people, so pass them on in plain words along with what the user can do.

Retries and idempotency keys are covered in the `schedurly` skill.

## Errors and fixes

| Code or message | Meaning | What to do |
| --- | --- | --- |
| `invalid_request` with a field path | The input failed validation, for example `post.scheduleDate: Invalid ISO datetime` | Fix that field. Common causes: a missing timezone offset, a malformed 24-character ID, `confirmPublish` missing, an unknown field |
| "Confirm publishing before scheduling this post" | `scheduleDate` was sent without `confirmPublish: true` | Get the user's approval, then set it |
| "Schedule date must be in the future" | The time has passed, or the timezone is wrong | Recompute in the user's timezone |
| `insufficient_scope` (403) | This connection lacks the permission, such as `posts:write`, `media:write` or `analytics:read` | Call `get_account` to see what was granted. Some clients start with read-only access. The user disconnects Schedurly in their AI client, connects again, and approves the missing permission |
| `plan_required` (403) | No active Schedurly plan | The user needs a plan at schedurly.com |
| "No valid connected accounts for the selected channels" | A channel ID isn't in this account or workspace | Call `list_channels` again and use current IDs |
| "Channel not found" | Unknown channel in `get_channel_options` or analytics | Same as above |
| "Media not found. Upload it to your Schedurly library first." | Unknown `mediaId` | Call `list_media`, or upload the file |
| "This media must be uploaded again before it can be used through the API" | An older library file isn't usable through the API | Upload it again |
| "Post not found" | Unknown ID in `get_post` | Call `list_posts`. Note that `cancel_post` with an unknown ID returns `canceled: true`, not an error |
| "This draft is unavailable or already scheduled" (409) | `draftId` points to a post that is no longer a draft, or doesn't exist | Call `get_post` or `list_posts` for its state. To change a scheduled post, cancel it and create the new version |
| "Reconnect this account before scheduling" | The channel's `status` is `reconnect` | The user reconnects it at schedurly.com/app. You can still save a draft |
| "…exceeds the platform character limit" / "…caption exceeds N characters after Auto-append…" | That network's text is too long, possibly after the user's saved auto-append | Shorten that network's version, and leave room for the auto-append |
| "Select one youtube account per post…" (or tiktok, instagram, pinterest) | Two accounts on the same video network | Split into separate posts |
| "Select a Pinterest board before saving this post." | `perPlatform.pinterest.boardId` is missing | Call `list_pinterest_boards` and ask which board |
| "Incomplete Instagram / Pinterest / TikTok account data" | Empty caption, or missing required fields | Add a caption in `perPlatform.<platform>.description` or `content`, plus the required fields |
| "Add a video for YouTube, TikTok, Instagram or Pinterest…" / "Choose an HTTPS video file…" | Those networks need a video | Attach a video, or move those channels to another post |
| "Choose YouTube privacy, audience, synthetic media disclosure, and paid promotion settings before scheduling." | YouTube choices are missing | Ask the user for all four |
| "Enter a YouTube title." / "YouTube titles cannot contain < or >." / "Your description is too long for YouTube…" | YouTube text rules | Fix the title or description. The description limit is 5,000 bytes |
| TikTok messages ("Confirm your consent…", "Choose a TikTok visibility", "…no longer available", "TikTok has disabled one of the selected interactions…") | TikTok rules weren't met, or the creator's settings changed | Call `get_channel_options` again and ask the user to choose |
| "TikTok could not confirm your publishing permissions…" (422) | TikTok refused the creator lookup | The user checks the TikTok connection in the app |
| Slack `channel` errors | The setting is missing or is a name, not an ID | Use an `id` from `get_channel_options` → `destinations` |
| "This Discord connection can only publish to its authorized channel." | `channel` was set to another Discord channel | Remove `channel`, or connect that other channel in the app |
| "…articles do not use attached media…" | `mediaId` was sent to DEV or Hashnode | Remove `mediaId`; use `cover_image` |
| "Reconnect this channel in Schedurly to list its destinations" (409) | The stored connection can't list channels | The user reconnects it in the app |
| "Publishing has already started. This post cannot be canceled." (409) | Too late to cancel | Tell the user. Once it's live, they delete it on the network |
| "Upload must be … MB or smaller" | The file is too large | Use a smaller export |
| "The uploaded file does not match…" | The size, type or checksum changed | Recompute and run `prepare_media_upload` again |
| "Upload not found or expired" | More than an hour since preparing | Start the upload again |
| `rate_limited` (429) | Over 120 requests a minute (every MCP call counts), 20 analytics calls, or 10 upload preparations | Wait a minute, then continue |
| 413 with no body | The request was over 100,000 bytes | Shorten long-form `__content`, or split the post |
| "Analytics timed out. Try again." (504), or a 502 from analytics or destinations | The network didn't answer in time | Try once more later. If it repeats, the user should check the channel in the app |

## After the scheduled time

`get_post` takes either the post ID or the publishing-log ID that webhooks report. It returns:

- `post.status`
- `publishingStatus`, one of `readyToPublish`, `processing`, `pending`, `published`, `success`, `delivered`, `failure` or `failed`
- `results[]`, with each network's `status`, its own `postId`, and the live `url` once published

If a network failed, tell the user which one and suggest they open the post in the Schedurly app, where the full error and a retry are available.
