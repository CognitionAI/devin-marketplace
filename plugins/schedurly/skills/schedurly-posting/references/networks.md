# Network rules

`get_channel_options` is the live source of truth for a channel. It returns:

| Network | What it returns |
| --- | --- |
| YouTube, Pinterest, Instagram | A `settings.required` list |
| TikTok | `creator` plus `settings.required` and `settings.directPostRequired` |
| Every other network | A JSON `schema` of its settings, plus `destinations` for Slack, Discord and Hashnode |

The rules below are what Schedurly enforces when a post is **scheduled**.

## What drafts still check

Drafts skip most rules but still fail on:
- unknown channel or media IDs
- a Pinterest post without a board
- more than one YouTube, TikTok, Instagram or Pinterest account in one post
- a YouTube, TikTok, Instagram or Pinterest caption pushed over its limit by the user's auto-append

## Two things that affect every network

**Auto-append.** The user may have saved text in the app, such as a signature, link or hashtags. It is added after a blank line to their posts, sometimes only on certain channels, and you can't turn it off through the MCP server. Leave room for it. For YouTube, TikTok, Instagram and Pinterest, the caption is trimmed to the limit first and the append is added after, so an overflow causes an error. After saving, read `post.destinations` in the response to see the final text.

**Length.** Schedurly measures the raw text, so a link counts at its full length even where the network itself shortens links. Every post needs text or media. A post carries at most one media file (`mediaId`).

## Quick table

| Network (`platform`) | Text limit | Media through Schedurly | Required settings |
| --- | --- | --- | --- |
| X (`x`) | 280, or 4,000 for X Premium | Image, or MP4 video | None |
| LinkedIn (`linkedin`, `linkedin-page`) | 3,000 | Image, or MP4 video | None |
| Facebook (`facebook`) | 63,206 | Image, or MP4 video; stories need media | None |
| Threads (`threads`) | 500 | Image, or MP4 video | None |
| Bluesky (`bluesky`) | 300 | Image, or MP4 video | None |
| Mastodon (`mastodon`) | 500 | Image, or MP4 video | None |
| Telegram (`telegram`) | 4,096; 1,024 with media | JPG, PNG or MP4 | None |
| Discord (`discord`) | 2,000 | JPG, PNG, GIF, WebP, MP4 or WebM, 10 MB or less | None |
| Slack (`slack`) | 4,000 | JPG, PNG or GIF; no video | `channel` |
| Whop (`whop`) | 50,000 | Image up to 25 MB, or video up to 1 GB | `company`, `experience` |
| Tumblr (`tumblr`) | 32,768 | Image, or video (not MOV) | None |
| Google Business Profile (`gmb`) | 1,500; text required | One JPG or PNG, 10 KB–5 MB; no video | None |
| WordPress (`wordpress`) | Long-form | One image, used as the featured image; no video | `title`, `type`, `status` |
| Ghost (`ghost`) | Long-form | One image, used as the feature image; no video | `title` |
| DEV (`devto`) | Long-form | **No `mediaId`**; use `cover_image` | `title` |
| Hashnode (`hashnode`) | Long-form | **No `mediaId`**; use `cover_image` | `title`, `publication` |
| YouTube (`youtube`) | Title 100 characters, description 5,000 bytes | **Video required** | Title and four choices from the user |
| TikTok (`tiktok`) | 2,200 | **Video required** | Choices from the user |
| Instagram (`instagram`) | 2,200 | **Video required**; publishes as a Reel shared to the feed | Caption |
| Pinterest (`pinterest`) | Description 500, title 100 | **Video required** | `boardId`, caption |

**Video format.** Use MP4 when any channel in the post isn't YouTube, TikTok, Instagram or Pinterest. Several networks treat anything that isn't `.mp4` as an image. YouTube, TikTok, Instagram and Pinterest also accept MOV, WebM and M4V.

**Request size.** The whole request to the MCP server is capped at 100,000 bytes. `content` is capped at 10,000 characters. Long articles in `__content` count toward the request cap and the network's own limit.

## Settings for other networks: `socialSettings["<channel id>"]`

Add `__content` to give that channel its own text.

### X
| Setting | Values |
| --- | --- |
| `post_type` | `post` (default) or `article` |
| `who_can_reply_post` | `everyone` (default), `following`, `mentionedUsers`, `subscribers`, `verified` |
| `community` | `https://x.com/i/communities/<id>` |
| `made_with_ai` | Boolean |
| `paid_partnership` | Boolean |

**Articles:** set `post_type: "article"` and `article_title`.
- Write the content as HTML using `p`, `h1`–`h3`, `ul`, `ol`, `li`, `strong`, `u` and `a`.
- Articles accept images only.
- `article_status` is `draft` (the default) or `published`. Ask before `published`.

When you don't know whether the account has Premium, stay under 280 characters.

### LinkedIn
Personal profiles are `linkedin`; company pages are `linkedin-page`. Leave `post_as_images_carousel` off: a carousel needs two or more images, and an MCP post carries one file.

### Facebook
| Setting | Values |
| --- | --- |
| `post_type` | `post` or `story` |
| `url` | Link |
| `title` | Title for a non-story video |
| `text_format_preset_id` | Colored background, for text-only posts |

### Slack
`channel` is required and must be an **ID** from `get_channel_options` → `destinations`. Match the user's "#announcements" to a destination's `name`.

### Discord
Each Discord connection posts to the one channel picked when it was connected. No setting is needed. If you set `channel`, it must equal the single destination ID from `get_channel_options`. To post in another Discord channel, the user connects that channel in the app.

### Whop
| Setting | Values |
| --- | --- |
| `company` | Required ID |
| `experience` | Required forum ID |
| `title` | Optional, up to 255 characters |

The MCP server can't list Whop companies or forums. Without the IDs, save a **draft** and ask the user to pick the forum and schedule it in the app. Up to 10 attachments per post.

### Tumblr
| Setting | Values |
| --- | --- |
| `title` | Optional |
| `link` | Optional URL |
| `sourceUrl` | Optional URL |
| `tags` | Optional, comma-separated |

### Google Business Profile
| Setting | Values |
| --- | --- |
| `topicType` | `STANDARD` (default), `EVENT` or `OFFER` |
| `callToActionType` | `NONE`, `BOOK`, `ORDER`, `SHOP`, `LEARN_MORE`, `SIGN_UP`, `CALL` |
| `callToActionUrl` | HTTPS link; not used with `CALL` |

**Events and offers** need:
- `eventTitle`, up to 58 characters
- `eventStartDate` and `eventEndDate`, as `YYYY-MM-DD` in the business's timezone; the end must come after the start
- optionally `eventStartTime` and `eventEndTime`, as `HH:MM`; set both or neither

**Offers** have their own button, so leave `callToActionType` out or set it to `NONE`. They can also have `offerCouponCode` (up to 58 characters), `offerRedeemUrl` and `offerTerms` (up to 5,000 characters).

### WordPress
| Setting | Values |
| --- | --- |
| `title` | Required, 2–200 characters |
| `type` | Required: `posts` for blog posts |
| `status` | Required: `draft`, `pending`, `publish` or `private`. Ask before `publish` |
| `categories`, `tags` | Arrays of numeric IDs |

### Ghost
| Setting | Values |
| --- | --- |
| `title` | Required, 2–255 characters |
| `excerpt` | Up to 300 characters |
| `tags` | Up to 10 |
| `canonical` | URL |
| `visibility` | `public` (default), `members` or `paid` |
| `status` | `published` (default) or `draft` |

**`status` defaults to `published`.** Ask the user which they want.

### DEV
| Setting | Values |
| --- | --- |
| `title` | Required, 2–250 characters |
| `tags` | Up to 4, letters and numbers only, 30 characters each |
| `canonical` | HTTPS URL; set it when cross-posting from a blog |
| `cover_image` | HTTPS URL |

### Hashnode
| Setting | Values |
| --- | --- |
| `title` | Required, 6–250 characters |
| `publication` | Required: the 24-character ID from `get_channel_options` → `destinations` |
| `subtitle` | Optional |
| `tags` | Up to 5, 50 characters each |
| `canonical`, `cover_image` | HTTPS URLs |

### Threads, Bluesky, Mastodon, Telegram
No settings.

## Video networks: `perPlatform.<platform>`

### YouTube
| Field | Rules |
| --- | --- |
| `title` | Required, 1–100 characters, no `<` or `>` |
| `description` | Up to 5,000 **bytes**, no `<` or `>`. YouTube ignores `content`, so put the text here. Emoji and accented letters take more than one byte. Text that's too long is rejected, not trimmed |
| `privacyLevel` | `public`, `unlisted` or `private` |
| `madeForKids` | Boolean |
| `containsSyntheticMedia` | Boolean: realistic content made or altered with AI |
| `hasPaidProductPlacement` | Boolean |

The last four are required to schedule, and you must ask the user for each.

### TikTok
| Field | Rules |
| --- | --- |
| `description` | Caption, up to 2,200 characters (trimmed if longer); falls back to `content`. Required unless `sendAsDraft` |
| `privacyLevel` | One of the creator's `privacy_level_options` |
| `allowComments`, `allowDuets`, `allowStitches` | Booleans. **Left out means off.** Always ask, and never turn on one the creator has disabled |
| `discloseVideoContent` | Boolean |
| `promotionTypes` | `YOUR_BRAND`, `BRANDED_CONTENT`, or both, when disclosing; empty otherwise |
| `videoDurationSec` | Seconds, within the creator's maximum. Required unless `sendAsDraft` |
| `publishingConsent` | Must be `true`, and only from the user |
| `sendAsDraft` | `true` sends the video to the user's TikTok inbox to finish there |

Branded content can't be private (`SELF_ONLY`). The full example is in [examples.md](examples.md#tiktok).

### Instagram
| Field | Rules |
| --- | --- |
| `description` | The caption, up to 2,200 characters (trimmed if longer). Falls back to `content`; one of the two must have text |

A video is required.

### Pinterest
| Field | Rules |
| --- | --- |
| `boardId` | Required: the `value` of a board from `list_pinterest_boards`, which returns `{ boards: [{ value, label, description, privacy }] }` |
| `boardName` | Optional: the board's `label` |
| `title` | Up to 100 characters. If omitted, it becomes the first 100 characters of `content`, or "Post". Set it explicitly |
| `description` | Up to 500 characters (trimmed if longer). Falls back to `content`; one must have text |
