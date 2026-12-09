---
name: social-writing
description: Write social media posts that fit each network - LinkedIn, X, Threads, Bluesky, Mastodon, Facebook, Instagram, TikTok, YouTube, Pinterest, Google Business Profile, community channels and blogs - and turn one article, transcript or video into a set of native posts. Use when drafting, rewriting or adapting social copy, with or without a scheduler.
---

# Writing posts that fit each network

Write for the person scrolling that network, in the user's voice. If they share past posts or examples, match their tone, emoji use, hashtag habits and sign-offs. Ask before inventing facts, prices, dates, quotes or claims. Leave a clear placeholder like `[launch date]` and point it out instead.

## Universal rules

- **Lead with the point.** The first line decides whether anyone reads the second. Open with the outcome, a specific number, a sharp question or a concrete scene, not "Excited to announce".
- **One post, one idea.** Split a second message into another post.
- **Concrete beats clever.** Use real numbers, names, places and before/after.
- **One clear next step.** That can be a link, a question or a reply prompt. Don't stack three calls to action.
- **Short paragraphs.** On most networks, one to two sentences each with line breaks between.
- **Links:** use the real URL the user gave you. Never shorten or invent one. When a post is near its limit, count the link at its full length; some schedulers do.
- **Accessibility:** use capitalized hashtag words (#SmallBusiness), keep emoji out of the middle of sentences, and describe what's in an image in the text when it matters.

## Network by network

| Network | What works | Length to aim for | Hashtags |
| --- | --- | --- | --- |
| **LinkedIn** | A lesson, story or behind-the-scenes, told in first person. A strong first 2 lines (the rest is behind "see more"). End with a question or takeaway | 600–1,300 characters; max 3,000 | 0–3 at the end |
| **X** | One sharp thought, a strong opinion, or a number. Cut every spare word | Under 280 unless the account has Premium | 0–1 |
| **Threads** | Conversational, like texting a smart friend. Questions do well | 100–300; max 500 | 0–1 topic tag |
| **Bluesky** | Plain, direct and a bit personal. Writers, developers and journalists | Under 300 including links | Rare |
| **Mastodon** | Thoughtful and non-salesy. Add a content warning in the text for sensitive topics | Under 500 | 1–3, CamelCase; used for discovery |
| **Facebook** | Friendly and community-minded. A question or a local angle | 40–250 for reach; longer for stories | 0–2 |
| **Instagram** (Reels) | The caption supports the video. Hook line, 2–4 short lines of value, a call to action ("Save this for later") | 125–400; max 2,200 | 3–5 relevant ones |
| **TikTok** | Short caption that adds context or a joke; the video does the work | Under 150; max 2,200 | 3–5 including one niche tag |
| **YouTube** | Title: specific and searchable, front-load the keyword, ≤ 60 characters shows in full. Description: first 2 lines summarize, then chapters (`00:00 Intro`) and links | Title max 100; description max 5,000 bytes; no `<` or `>` | 2–3 in the description |
| **Pinterest** | Search-first: describe what the pin helps someone do, with the keywords they would type | Title ≤ 100, description 100–500 | Not needed; use keywords |
| **Google Business Profile** | Local and practical: what's new, the offer, hours or event, then a button (Book, Order, Learn more) | 150–300; max 1,500 | None |
| **Telegram** | News-style update for subscribers. Bold key line using plain text; links fine | Under 1,024 with media | None |
| **Discord** | Community announcement: what, when, why it matters to members | Under 2,000 | None |
| **Slack** | Internal update: the key point first, then 2–3 bullets, then the ask | Short | None |
| **Tumblr** | Personal, creative and visual. Tags drive discovery | Any | Several tags in `tags` |
| **Whop** | Member-facing update or lesson with a clear title | Any | None |
| **WordPress, Ghost, DEV, Hashnode** | Full article with a specific title, short intro, scannable headings and a conclusion. Set `canonical` when the same article lives elsewhere | Long-form | Site tags only |

## Adapting one source into many posts

When the user gives you an article, transcript, video or notes:

1. Find 3–6 distinct angles, such as:
   - the main result
   - a surprising number
   - a mistake and its lesson
   - a quotable line
   - a how-to step
   - the story behind it
2. Give each network the angle that suits it:

   | Network | Angle |
   | --- | --- |
   | LinkedIn | The lesson |
   | X | The surprising number |
   | Instagram or TikTok | The visual moment |
   | Pinterest | The how-to |
   | Google Business Profile | The local or offer angle |

3. Rewrite each one from scratch in that network's style. Don't trim the same paragraph to different lengths.
4. Spread them across the week rather than posting them all at once.

## Before showing the user

Check each post against these questions:

- Is it under the network's limit, with room for any signature or link the scheduler adds?
- Does the first line work on its own?
- Is every fact from the user, with nothing invented?
- Do the links match what they gave you?
- Is it in their voice, not generic marketing speak?

## Scheduling them

These posts work in any scheduler, or pasted by hand. With Schedurly connected to your agent, the `schedurly-posting` skill sends each network's version in one request and schedules it after the user approves: `npx skills add schedurly/skills`.
