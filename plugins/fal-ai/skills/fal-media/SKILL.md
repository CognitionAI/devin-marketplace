---
name: fal-media
description: Generate or edit images, video, speech, music, sound effects, sprites and 3D assets when fal.ai is connected. Use for fal model comparisons, price estimates and resuming fal jobs too.
argument-hint: "[asset or task] [size or duration] [budget or quote only]"
---

# Generate media with fal.ai

Respect the user's choice of provider. For an exact operation like "use this
logo as-is", resize, crop, conversion or packing frames, use local tools
instead of uploading the file and paying to recreate it.

- **Check the connection:** call `search_models` with `category: "text-to-image"`
  and `limit: 1`. Stop there. If sign-in is required, use the plugin's connection
  card. Never request keys or tokens in chat.
- **Quote or compare:** check models and prices, then stop. Do not upload files
  or run samples unless the user wants generations and approves them.
- **Resume a job:** go straight to [job status](#5-run-or-resume-a-job).
  Never start another generation to recover the first.

## 1. Understand the target

Check the intended use, size or duration, format, and what must stay unchanged.
For [project assets](references/project-assets.md), inspect the consuming code
and nearby files locally. For sprites, tiles and loops, use the
[game asset guide](references/game-assets.md). Ask only about missing details
that materially affect the result, cost or permission to proceed.

## 2. Choose a model and plan the work

1. Use generic task descriptions for discovery, not the user's private prompt,
   files or project details. Resolve a named model with `search_models`; do not
   silently substitute another. Otherwise compare [starting models](references/models.md)
   with `recommend_model`. Its order is not a quality ranking.
2. Check `get_model_schema` for each candidate's inputs, outputs and constraints.
   For commercial use, check the model's license. Use the connected server's
   tool list and `search_docs` if a tool or parameter differs from this guide.
3. Read the relevant guide: [images](references/prompt-images.md),
   [video](references/prompt-video.md), [audio](references/prompt-audio.md)
   or [3D](references/prompt-3d.md). Prefer one run for a simple request.
   For a series or an expensive clip, consider a single proof first. Reuse an
   approved reference rather than letting the style drift from output to output.

## 3. Price the batch before uploading or generating

Call `get_pricing` with the shortlisted IDs in one comma-separated `endpoint_id`.
Use the model's billing units (e.g. images, megapixels, seconds or characters)
and requested settings. Include drafts, variants, finals and any planned fixes.
Separate optional work from the base estimate. Never treat missing prices as
zero or present an estimate as a guaranteed charge.

For a budget, reserve enough for the final first. Track submitted jobs, including
pending ones, against the limit. If the next run could exceed it or its cost
cannot be bounded, stop and offer a cheaper or smaller plan. A quote or a budget
alone is not permission to submit.

For generation, ask once for the batch. Name the models, counts, size or length,
estimated total (or unknowns), prompt content and each input file going to fal.
Remind the user that fal charges the [active MCP account](https://fal.ai/dashboard/ai-tools),
personal by default, independent of the website account switcher.
Wait for an explicit yes. Ask again for new inputs, extra runs or higher costs.

Never send credentials. Get specific approval for private content and confirm
consent for real faces or voices. By default, fal keeps request history for
90 days and anyone with a media URL can open it. Explain this before sending
sensitive content. Use `store_payload: false` for request history and a short
`expiration_seconds` for generated files in that case. Neither deletes uploaded
inputs nor guarantees zero retention.

## 4. Upload input files

fal cannot read local paths. For a nonempty local file up to 90 MB:

1. Call `upload_file` with `prepare_upload: true`, the basename as `file_name`
   and the byte count as `file_size`.
2. Send the raw bytes to `upload_url` with HTTP PUT and exactly the headers that
   were returned. Do not add an `Authorization` header or follow redirects.
3. After a 2xx response, use `file_url` as the model input.

Keep signed URLs out of messages, command logs and commits. For an approved
public file, pass its `url` to `upload_file` and use the returned CDN URL.
If a file is too large, offer a smaller local copy or ask for a suitable input;
don't publish it elsewhere.

## 5. Run or resume a job

Use `run_model` for short jobs. If it returns `completed`, use the result
directly. Use `submit_job` for video, 3D and other long jobs.

For a submitted or `processing` job, keep the `endpoint_id`, `request_id` and
returned URLs in session. On resume, recover the IDs or ask for missing ones.
Pass both IDs on each call, plus the corresponding URL when available:

| State | Action |
| - | - |
| Queued or running | Poll `check_job` with `status_url`. Respect `poll_after_seconds`. |
| `COMPLETED` | Fetch `get_job_result` with `response_url`. Check for errors before saving. |
| User requests cancellation | Call `cancel_job` with `cancel_url` and report the outcome. |
| Failed or cancelled | Stop polling and explain what happened. |

Each submission starts a new billable job. Retry a status check or download,
not the submission. If the submission response was lost, warn that the job
may be running and get approval before risking a duplicate charge.

## 6. Save, check, and fix

1. Download results promptly; fal URLs expire. For a batch, check one output
   before spending the rest. Keep originals intact and avoid overwriting files.
2. Open the file and check it against each point of the request: subject, count,
   exact text, hands and faces, size, length, motion, and sound. For video, look
   at frames from the start, middle, and end. Say what you could not check.
3. Fix export or layout issues locally. For creative fixes, edit just the fault,
   within the approved scope and budget. Stop after two attempts or sooner if
   the next run isn't covered. Show the best version and name any remaining issue.
4. Deliver the files, model, estimated spend and checks performed. If integration
   was requested, verify the asset in the running project. For repeatable work
   share the non-sensitive recipe and seed if available, not temporary URLs.

## Errors

| Problem | What to do |
| - | - |
| Invalid input (422) | Read the schema again and fix the field. It may still be charged. |
| `content_policy_violation` | Do not retry or reword the prompt to avoid the filter. Tell the user. |
| Throttled | Wait `retry_after_seconds`. |
| Account locked or out of credits | Stop. Link https://fal.ai/dashboard/billing. |
| Wrong account charged | The user picks the active MCP account at https://fal.ai/dashboard/ai-tools. |

For anything else, use `search_docs`.
