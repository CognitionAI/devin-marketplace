---
name: fal-media
description: Generate or edit images, video, audio, speech, and 3D assets with the fal.ai MCP tools. Use when the user asks for generated media and fal.ai is connected, or names fal.ai or a model hosted there. Covers model choice, cost approval, what data leaves for fal.ai, uploads, long-running jobs, and saving results.
---

# Generate media with fal.ai

Each run sends the prompt and input files to fal.ai and spends the user's fal
credits. If the user chose another provider, use that one instead.

If the fal.ai tools report that sign-in is required, ask the user to sign in
from the plugin's connection card. Never ask for an API key or token in chat.

## 1. Choose a model

1. If the user named a model, keep it. Find its exact ID with `search_models`.
2. Otherwise start from [references/models.md](references/models.md), which lists
   a draft and a final model for each task, and check it against
   `recommend_model`. The order of its results is not a quality score, so
   compare candidates on fit and price.
3. Call `get_model_schema` for the chosen model. Never guess a model ID, field,
   or allowed value.
4. For work that will be published or sold, check the license on the model's
   page. Some models are for research only.

## 2. Plan the work and write the prompt

- If the request is vague, ask at most one question, about what would change the
  result most: where it will be used, its shape or length, or its style. State
  your assumptions for the rest.
- Draft with a cheap model until the composition is right, then make the final
  with a better one. Skip the draft for a single inexpensive image.
- For video, make and approve a still first, then animate it. A still costs less
  to fix than a clip.
- For a series, reuse one approved image as the reference for every item, and
  repeat the same description of the character, palette, and lighting.
- Write the prompt with the guide for the medium:
  [images](references/prompt-images.md), [video](references/prompt-video.md), or
  [audio](references/prompt-audio.md).

## 3. Get approval before the first run

Call `get_pricing`, then tell the user in one message:

- the models, the number of drafts, finals, and possible fixes, and their size or
  length;
- the estimated cost, or that no price is available;
- what will be sent to fal.ai: the prompt, and each input file by name.

Wait for a yes. fal.ai has no approval step of its own, so this is the only one.
One yes covers that batch and anything else the user clearly included, such as a
budget. Ask again before you go over the estimate, change to a more expensive
model, or send a file you did not list.

Before you send anything:

- Do not send credentials, customer data, or private repository content unless
  the user explicitly approves that exact content.
- Ask for confirmation of consent before you use a real person's face or voice.
- By default, fal.ai keeps request inputs and outputs for 90 days, and anyone
  who has a file's URL can open it. For sensitive work, tell the user this and
  set `store_payload: false` and a short `expiration_seconds`. These settings
  do not guarantee zero retention: they do not control logging by the model's
  owner, and `expiration_seconds` covers generated files, not uploaded inputs.

## 4. Upload input files

fal.ai cannot read a path on this machine. For a local file up to 90 MB:

1. Call `upload_file` with `prepare_upload: true`, `file_name`, and `file_size`
   in bytes.
2. Send the raw bytes to `upload_url` with HTTP PUT and exactly the headers that
   were returned. Do not add an `Authorization` header or follow redirects.

   ```bash
   curl --fail-with-body -sS -X PUT -H "<returned header>" \
     --data-binary @input.png "<upload_url>"
   ```

3. After a 2xx response, use `file_url` as the model input.

Keep `upload_url` out of messages, commits, and logs. For a file that is already
public, pass its `url` to `upload_file` and use the returned `cdn_url`.

## 5. Run the job once

- Images and other short jobs: `run_model`. It waits about 45 seconds, then
  returns either the result or `processing` with a `request_id`.
- Video, 3D, and other long jobs: `submit_job`.

Record the `request_id`, `status_url`, and `response_url` at once. Poll with
`check_job`, wait `poll_after_seconds` between calls when it is given, and call
`get_job_result` when the status is `COMPLETED`.

**Every `run_model` or `submit_job` call is a new charge.** Never resubmit to
check progress. If a submission response is lost, tell the user that the job may
have started and ask before you submit again.

For a set of outputs, run one first and check it before you run the rest. Use
`cancel_job` for work that is no longer needed.

## 6. Save, check, and fix

1. Download each output now. Result URLs expire, after 7 days or more by default
   and sooner if you set `expiration_seconds`.
2. Open the file and check it against each point of the request: subject, count,
   exact text, hands and faces, size, length, motion, and sound. For video, look
   at frames from the start, middle, and end. Say what you could not check.
3. If something is wrong, name the one fault and fix only that. Prefer an edit
   model with the current result as input to a new generation, and change one
   thing in the prompt at a time.
4. Stop after two fixes, or sooner if the approved budget would be exceeded. Show
   the best result, say what is still wrong, and ask how to continue.
5. Give the user the file itself, the model used, and the estimated cost. For
   work they may repeat, include the prompt and the seed if one was returned.

## Errors

| Problem | What to do |
| - | - |
| Invalid input (422) | Read the schema again and fix the field. It may still be charged. |
| `content_policy_violation` | Do not retry or reword the prompt to avoid the filter. Tell the user. |
| Throttled | Wait `retry_after_seconds`. |
| Account locked or out of credits | Stop. Link https://fal.ai/dashboard/billing. |
| Wrong account charged | The user picks the active MCP account at https://fal.ai/dashboard/ai-tools. |

For anything else, use `search_docs`.
