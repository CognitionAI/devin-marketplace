---
name: schedurly-media
description: Reuse or upload images and video for Schedurly posts, and check that a file suits every network it is going to. Use when a post needs a photo or video, when choosing between files in the user's Schedurly library, or when uploading a new file through prepare_media_upload and complete_media_upload.
---

# Images and video in Schedurly

Needs Schedurly's MCP server (`https://mcp.schedurly.com`). The `schedurly` skill covers setup, the tool list and the approval rules.

A post uses one file from the user's Schedurly library, passed as `mediaId`.

## 1. Reuse before uploading

Call `list_media` first. It returns, newest first:

| Field | Meaning |
| --- | --- |
| `id` | Pass this as `mediaId` |
| `name` | File name |
| `type` | Format, for example `video/mp4` |
| `size` | Bytes |
| `url` | File address |
| `thumbnailUrl` | Preview image |
| `details` | `duration`, `width` and `height` when known |

Page through results with `before` = `nextCursor`.

## 2. Check that the file suits every channel

| Constraint | Rule |
| --- | --- |
| Upload formats | MP4, MOV, JPEG, PNG, WebP |
| Size | Video up to 500 MB and 600 seconds; images up to 20 MB |
| Video only | YouTube, TikTok, Instagram and Pinterest |
| MP4 when mixed | Most other networks treat only `.mp4` as video, so use MP4 whenever the post includes another network |
| Google Business Profile | One JPG or PNG, 10 KB–5 MB; no video |
| Slack | JPG or PNG; no video or WebP |
| Telegram | JPG, PNG or MP4 |
| Discord | JPG, PNG, WebP or MP4, up to 10 MB; no MOV |
| Tumblr | No MOV |
| WordPress, Ghost | One image, used as the featured image; no video |
| DEV, Hashnode | No attached media; use the `cover_image` setting with an HTTPS URL |
| X articles | Images only |
| TikTok | `videoDurationSec` must be within the creator's maximum |

If one file can't serve every channel, for example a video post that should also go to Google Business Profile, split it into two posts.

## 3. Upload a new file

This needs a client that can read the file and make HTTP requests, such as Claude Code, Codex, Cursor or another agent with a shell. In a chat-only client, ask the user to add the file at schedurly.com/app, then pick it from `list_media`.

**Step 1. Measure the file:**
- size in bytes
- base64-encoded SHA-256 checksum
- for video, its duration in seconds

```bash
FILE=launch.mp4
SIZE=$(wc -c < "$FILE" | tr -d ' ')
SHA=$(openssl dgst -sha256 -binary "$FILE" | base64)
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$FILE")   # video only
```

**Step 2.** Call `prepare_media_upload`:

```json
{ "fileName": "launch.mp4", "fileType": "video/mp4", "fileSize": 48213760,
  "checksum": "q1w2e3...=", "duration": 38.4, "width": 1080, "height": 1920 }
```

| Field | Rules |
| --- | --- |
| `fileType` | One of `video/mp4`, `video/quicktime`, `image/jpeg`, `image/png`, `image/webp` |
| `checksum` | 44 characters ending in `=` |
| `duration` | Required for video |
| `width`, `height` | Optional; pass them when known |

It returns `uploadId`, `uploadUrl`, `method: "PUT"`, `headers` and `expiresIn: 900`.

**Step 3.** Send the bytes within 15 minutes, using exactly the returned headers:

```bash
curl -X PUT "$UPLOAD_URL" \
  -H "Content-Type: video/mp4" \
  -H "x-amz-checksum-sha256: $SHA" \
  --data-binary @"$FILE"
```

**Step 4.** Call `complete_media_upload` with `uploadId` within an hour. It checks size, type and checksum, then returns `media.id`, which is the same as `uploadId`. Repeating this call for the same upload is safe.

If completion reports a mismatch, the file changed or the headers were wrong, so start again from `prepare_media_upload`. Upload preparations are limited to 10 per minute.

## Choosing media

- **Vertical 9:16 video** suits TikTok, Reels, YouTube Shorts and Pinterest.
- **Horizontal 16:9** suits a standard YouTube video, LinkedIn and X.
- Put the hook in the first two seconds, and burn in captions. Many people watch muted.
- Send the original export rather than a re-compressed copy.
