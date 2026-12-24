---
name: microsoft-365-files-mcp
description: "Use the Microsoft 365 Files MCP tools (files_*) to browse OneDrive/SharePoint folders, stat items, read bounded file content, read a file the user shared as a SharePoint/OneDrive link, upload files, create folders and delete items. Invoke whenever a task involves the user's drive files or a sharing URL they pasted: it gives exact tool signatures, the drive-relative path rules, sharing-link rules, content and upload size limits, paging rules, the preview-then-confirm flow for writes, how to interpret confirmed / confirmed_but_unreadable / rejected / indeterminate results, how to pace bulk calls and recover from graph_throttled, and what a sensitivity_label_blocked refusal means."
---

# Microsoft 365 Files (MCP tools)

Connect to the files endpoint `/files/mcp`. It exposes only `files_*` tools — mail, calendar,
Teams, tasks and people lookups live behind separate endpoints.

## Choosing a tool

| You want to…                                                     | Call                       |
| ---------------------------------------------------------------- | -------------------------- |
| Check which account this endpoint is signed in as                | `files_me`                 |
| Find a SharePoint site                                           | `files_search_sites`       |
| List a site's document libraries                                 | `files_list_drives`        |
| See what is in a folder                                          | `files_list`               |
| Check whether something exists, its size or type                 | `files_stat`               |
| Read a file's content from a drive-relative path                 | `files_get_content`        |
| Read the file behind a SharePoint/OneDrive URL the user gave you | `files_get_shared_content` |
| Write / replace a file                                           | `files_upload`             |
| Create a folder                                                  | `files_mkdir`              |
| Remove a file or folder                                          | `files_delete`             |

## Tool signatures

| Tool                                                                                                                     | Notes                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `files_me()`                                                                                                             | Signed-in user (`id`, `display_name`, `mail`, `user_principal_name`) and `tenant_id` for this endpoint's token. Other M365 endpoints have their own tokens and may be signed in as someone else.                                              |
| `files_search_sites(query, max?, next?)`                                                                                 | Search SharePoint site names/keywords; `query` must be non-empty after trimming and at most 255 characters. `max` defaults to 25 and is capped at 200, like `files_list_drives`.                                                              |
| `files_list_drives(site_id, max?, next?)`                                                                                | List document libraries for the site; `max` defaults to 25 and is capped at 200. Repeat the same `site_id` when paging.                                                                                                                       |
| `files_list(path="", max?, next?, drive_id?)`                                                                            | Children of a folder; `""` or `"/"` is the drive root. Each item carries its drive-relative `path`. Pass a SharePoint library's `drive_id` to use that library instead of the signed-in user's drive.                                         |
| `files_stat(path, drive_id?)`                                                                                            | Metadata: name, size, folder/file, timestamps. `drive_id` selects a SharePoint library.                                                                                                                                                       |
| `files_get_content(path, max_bytes=65536, format?, width?, height?, drive_id?)`                                          | Bounded content; `1 <= max_bytes <= 10485760` (10 MiB). Optional Graph conversion: `format="pdf"` (Office/md/html/rtf…), `"html"` (Loop/Fluid/Whiteboard only), `"jpg"` (requires `width`+`height`, 1..10000). `drive_id` selects a library.  |
| `files_get_shared_content(share_url, max_bytes=65536)`                                                                   | Same bounds and response as `files_get_content`, plus `drive_id` and `item_id`.                                                                                                                                                               |
| `files_upload(path, content, content_encoding="utf-8"\|"base64", confirm=false, if_exists="replace"\|"fail", drive_id?)` | Simple upload. By default **overwrites** an existing file at that path; `if_exists="fail"` rejects with `graph_conflict` instead and leaves the file untouched. `drive_id` selects a SharePoint library.                                      |
| `files_mkdir(path, confirm=false, drive_id?)`                                                                            | Safe if the folder may exist: `confirmed` with `created: true` (new) or `created: false` (already there, untouched). A file at that path is `rejected` / `graph_conflict`. Creates missing intermediate folders (`a/b/c` from nothing works). |
| `files_delete(path, confirm=false, drive_id?)`                                                                           | Deletes a file or folder from the signed-in user's drive or the selected SharePoint library.                                                                                                                                                  |

## Paths (the most common source of errors)

Paths are **relative to the drive root** and validated before anything is sent:

- No leading `/` or `\`, forward slashes only.
- No empty, `.` or `..` segments — you cannot escape the drive root.
- No control characters.
- `""` and `"/"` both mean the drive root, and only `files_list` and `files_stat` accept it;
  no other absolute path is accepted.

Good: `Documents/2026/plan.md`. Rejected: `/Documents/plan.md`, `../other/plan.md`,
`Documents\\2026\\plan.md`.

## Discovering paths

Walk down with `files_list` from `""` or a folder you know, then `files_stat` an existing candidate
before acting on it; a new file name you are about to upload needs no `files_stat`. Every listed item carries its drive-relative `path`: to go deeper, call
`files_list` with a folder item's `path` **verbatim** — never compose `parent + "/" + name`
yourself. Only `item_type: "folder"` items have children (`child_count` says how many); a file
or an `other` item has nothing to list, so do not fan `files_list` out over every item of a
folder, and go down one folder at a time (see [Pacing bulk work](#pacing-bulk-work)). Do not
guess a path from a file name the user mentioned in passing — there is no file search tool, so
confirm the location with the user if listing does not find it.

For a SharePoint library, call `files_search_sites` with a name or keyword, then
`files_list_drives` with the returned site's `id`. Use a returned drive's `id` as `drive_id` on
`files_list`, `files_stat`, `files_get_content`, `files_upload`, `files_mkdir` and `files_delete`.
Copy that `id` exactly: a library id starts with `b!` and is 66 characters, and one that was
shortened or retyped is refused before Graph is called ("drive_id starts with 'b!' but has N
characters"); list the drives again instead of retrying it.
Omit `drive_id` to keep using the signed-in user's drive. If the user pasted a SharePoint file URL,
use `files_get_shared_content` with that URL instead; it does not need site or library discovery.

## Reading content safely

- `files_get_content` returns `content` plus `truncated`, `returned_bytes` and `total_bytes`.
  Always check `truncated` before summarizing — do not present a truncated file as complete.
- `total_bytes` is the size of what was actually read when the whole file fit in `max_bytes`;
  it can differ from the `size` `files_stat` / `files_list` report (SharePoint metadata is not
  always the stream size). That is not an error and not a reason to re-read.
- Default 64 KiB, hard maximum 10 MiB. Use `files_stat` first when size matters; for a bigger
  file, tell the user it cannot be read whole rather than looping.
- Folder/package reads fail with structured `not_a_file`; items whose size Graph did not
  report fail with structured `file_size_unknown`.
- Binary content comes back base64-encoded; do not try to interpret it as text.
- Under an enterprise sensitivity-label policy, `files_get_content` and
  `files_get_shared_content` check the file's label **before** fetching any bytes and refuse
  with structured `sensitivity_label_blocked`; its `reason` is one of `invalid_policy`,
  `label_blocked`, `unlabeled`, `label_unmapped`, `label_check_forbidden`,
  `label_check_locked`, `label_check_failed` or `label_unsupported_file_type`. Nothing was
  read. `files_list` and `files_stat` are not gated, so listing a file does not mean you may
  read it.
- Pass `format` when the bytes you want are a conversion, not the file itself:
  `format="pdf"` renders Office/markdown/rtf and similar documents as a PDF
  (useful for binary formats you cannot parse from raw bytes); `format="jpg"`
  renders a page image and requires `width` and `height`; `format="html"` only
  works on Loop/Fluid/Whiteboard items. Omit `format` for the original bytes.
  The result echoes which `format` was returned (`null` = original bytes).
- What Graph actually returns for a conversion can differ from the request:
  - `format="jpg"` has come back as **PNG** bytes (`\x89PNG`) while still echoing
    `format: "jpg"`; check the magic bytes before naming or decoding the file.
  - `width`/`height` are a **bounding box**, not the output size: a small image is
    not upscaled (an 8x8 PNG stayed 8x8 at 200x100) and the aspect ratio is kept.
  - `format="html"` also renders Markdown files (`<h1>`, `<strong>`…); on an
    `.html` file it returns the original bytes.
  - Formats Graph cannot convert (e.g. csv or png to `pdf`) fail with
    `graph_invalid_response` and a generic `The preauthenticated file download
endpoint rejected the request.` (`retryable: false`): do not retry, treat it
    as "conversion not supported" and fall back to the original bytes.
  - A download host that is throttling or failing answers `graph_throttled` or
    `graph_unavailable` (`retryable: true`, with `retry_after` when it sent one),
    for original bytes too: retry once, and if a conversion fails again fall back
    to the original bytes.
  - `width`/`height` are rejected unless `format="jpg"`.
- A converted result larger than `max_bytes` fails with structured `content_too_large`
  instead of truncating — a truncated PDF/JPG is unusable. Its size is unknown, so raise
  `max_bytes` up to 10 MiB or omit `format` to read the original bytes.

## Sharing links (a URL the user pasted)

When the user gives a SharePoint or OneDrive **URL** instead of a path, call
`files_get_shared_content` with that URL verbatim — do not try to turn it into a drive-relative
path, and never fetch or browse the URL yourself. The tool resolves it through Graph's `/shares`
mechanism and returns the same content fields plus `drive_id` and `item_id`; reuse those
identifiers if you need a follow-up call instead of passing the link again.

- Only worldwide-cloud sharing hosts are accepted: `*.sharepoint.com`, `1drv.ms`,
  `onedrive.live.com`. Anything else (http, another domain, a URL with `user@`) is rejected
  without any request.
- Pass the link exactly as received, query string included — the `?e=...` parameters are part of
  the link. Do not shorten, unshorten or rewrite it.
- Treat the URL as a credential: never echo it back in full and never put it in a file you write.
- The link only works if the signed-in account can access it. If Graph refuses to open it with
  `graph_forbidden`, use `files_me` to check which account is connected; if it lacks access, ask
  the user to re-share with that account. On `graph_not_found`, ask for a fresh link. Don't
  retry the same link unchanged.
- Shared Office/PDF files are usually over the 64 KiB default, so when the user's link is a
  document pass a bigger `max_bytes` up front (e.g. `10485760`) or retry with `total_bytes`.
- Folders/packages fail with `not_a_file`; oversized files fail with `content_too_large` before
  any download and include `total_bytes` plus the used `max_bytes`. Files above the 10 MiB hard
  maximum cannot be read through this tool; ask for a specific file or a smaller export.

## Paging

`files_list` returns `{ "items": [...], "next": <cursor|null> }`. For more, repeat the call with
`next` set to that value **verbatim** and the **same `path`** as the first call (a `next` without
its `path` is rejected as not matching the collection). When listing a SharePoint library, repeat
the same `drive_id` too. Site-search cursors are only valid for `files_search_sites`; drive-list
cursors are bound to the original `site_id`. Never edit or build the URL. Only `next: null` means
the collection is exhausted; `max` defaults to 25, max 200.

## Pacing bulk work

This server never retries: each Graph 429 comes straight back as a failed call with
`graph_throttled`. Microsoft's limits for OneDrive and SharePoint count requests per signed-in user
and per app across the tenant, not per drive, so walking several drives or folders in parallel
uses up the same budget faster.

- Walk folders and drives, and read or write many items, **one `files_*` call at a time**. Finish
  one drive before starting the next. Parallel tool calls and sub-agents on the same account share
  the same limits.
- Make fewer calls: pass `max: 200` when walking a tree and list only the folders the task needs.
- If the task needs a whole drive or several libraries, tell the user it will be slow rather than
  speeding it up with parallel calls.

## Writing: preview → approval → confirm

Every write takes `confirm` (default `false`).

1. Call it **without** `confirm`. Nothing is written; you get a preview such as
   `{"operation": "upload", "bytes": 8, "max_bytes": 52428800}`.
2. Show the user the path and the effect — **especially that an upload replaces any existing
   file at that path** — and get explicit approval.
3. Re-run the **identical** call with `confirm: true`.

Read `status` on the result:

| `status`                   | Meaning                                                  | Do                                                                                                                                                                                                                                                                                                                                                                               |
| -------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `confirmed`                | It happened.                                             | Report success using `body`: it already has what `files_stat` returns. Do **not** `files_stat` to verify (see [Best practices](#best-practices)).                                                                                                                                                                                                                                |
| `confirmed_but_unreadable` | **It happened**; only the response was unreadable.       | Treat as success. Do **not** retry. `files_stat` if you need the metadata.                                                                                                                                                                                                                                                                                                       |
| `rejected`                 | Nothing happened (no `confirm`, invalid path, or a 4xx). | `error.error == "confirmation_required"`: it was a preview — get approval, retry with `confirm: true`. HTTP 409 / `graph_conflict` after `if_exists: "fail"`: the path is taken, done. HTTP 423 / `graph_locked`: resolve the lock before retrying. `graph_throttled`: see [When something fails](#when-something-fails). Any other `error`: fix the arguments and retry safely. |
| `indeterminate`            | It **may** have happened (timeout / server error).       | **Do not re-upload.** `files_stat` the path and compare size/timestamp first, then tell the user it is unverified.                                                                                                                                                                                                                                                               |

Uploading to a path that is an existing **folder** currently comes back as `indeterminate`
(`graph_unavailable`), although nothing was written. `files_stat` the target first only if it could
be a folder, such as a path the user typed; a new file name in a folder you just listed or created
needs no check.

`files_mkdir` needs no `files_stat` first and can be repeated: an existing folder comes back as
`confirmed` with `created: false`. `files_delete` at the same path may be retried once after
verifying state; an upload must not be blindly repeated.

## Best practices

- To create a file only if nothing is there, pass `if_exists: "fail"` to `files_upload`. Do not
  `files_stat` first and upload on "not found": another writer can create the file in between
  and it gets overwritten. A `rejected` outcome with HTTP 409 / `graph_conflict` is the
  expected answer when the path is taken: nothing was written and the existing file is untouched,
  so do not `files_stat` it, delete it or upload again. Retry with `replace` only if the user
  wants to overwrite.
- HTTP 423 / `graph_locked` is not a name collision. Ask the user to resolve the lock before
  retrying with the same `if_exists` setting.
- When overwriting is intended, `files_stat` before `files_upload` and warn the user about what
  you are about to replace.
- A `confirmed` upload needs no `files_stat`, for one file or a batch. Its `body` is the uploaded
  item with the same fields as `files_stat` (`id`, `name`, `size`, `item_type`, `mime_type`,
  `created_at`, `modified_at`, `e_tag`, `c_tag`, `web_url`), except `path`, which is `null` on write
  results: use the path you sent. To check a batch, read each result's `status` and `body.size`.
- Uploads are **simple uploads of files under 3 MiB**. The whole `files_upload` call, content
  included, must fit in a 4 MiB request: just under 3 MiB of file as base64, just under 4 MiB as
  utf-8 text. A larger call, preview or confirmed, fails with HTTP 413 and no tool result (your
  client may only say the server returned an error): nothing was written, and repeating the call
  does not help. Chunked upload sessions are not available, so do not attempt to split a large
  file; tell the user it is too large to upload here.
- Binary payloads must be base64 with `content_encoding: "base64"`; text defaults to `"utf-8"`.
- `files_delete` on a folder removes its contents — always confirm the exact path with the user.
- Never paste the bearer token, and never quote raw Graph error bodies to the user.

## Examples

```jsonc
// Browse, then read
files_list { "path": "Documents/2026" }
//  -> { "items": [ { "name": "plan.md", "path": "Documents/2026/plan.md", "item_type": "file", ... },
//                  { "name": "Q3", "path": "Documents/2026/Q3", "item_type": "folder", "child_count": 4, ... } ], "next": null }
files_list { "path": "Documents/2026/Q3" }  // recurse with the folder item's path verbatim
files_list { "path": "Documents/2026", "next": "https://graph.microsoft.com/v1.0/me/drive/items/01ABC.../children?$skiptoken=..." }
files_stat { "path": "Documents/2026/plan.md" }
files_get_content { "path": "Documents/2026/plan.md", "max_bytes": 65536 }
//  -> { "content": "# Plan\n", "truncated": false, "returned_bytes": 7, "total_bytes": 7 }

// The user pasted a link instead of a path
files_get_shared_content { "share_url": "https://contoso.sharepoint.com/:w:/g/personal/alex/..." }
//  -> { "content": "# Plan\n", "drive_id": "b!...", "item_id": "01ABC...", "item": { "name": "plan.md" } }

// Write: preview, warn about overwrite, confirm
files_upload { "path": "Documents/2026/plan.md", "content": "# Plan\n" }
//  -> { "status": "rejected", "preview": { "operation": "upload", "bytes": 7, "max_bytes": 52428800 }, "error": { "error": "confirmation_required", ... } }
files_upload { "path": "Documents/2026/plan.md", "content": "# Plan\n", "confirm": true }
//  -> { "status": "confirmed", "http_status": 200, "body": { "id": "01ABC...", "name": "plan.md", "path": null, "size": 7, "item_type": "file", "e_tag": "...", ... } }  // done; no files_stat

// Write only if the path is free (no files_stat needed): preview, get approval, confirm
files_upload { "path": "Documents/2026/notes.md", "content": "# Notes\n", "if_exists": "fail" }
//  -> { "status": "rejected", "preview": { "operation": "upload", "if_exists": "fail", ... }, "error": { "error": "confirmation_required", ... } }
files_upload { "path": "Documents/2026/notes.md", "content": "# Notes\n", "if_exists": "fail", "confirm": true }
//  -> created: { "status": "confirmed", ... }
//  -> already there: { "status": "rejected", "error": { "error": "graph_conflict", ... } }  // done; no files_stat, no re-upload

files_mkdir { "path": "Documents/2026/archive", "confirm": true }
```

## Not available — don't promise these

- Uploading files of 3 MiB or more: no large-file upload sessions, no resumable/chunked uploads.
- Search across files, move, copy, rename and version history.
- Creating sharing links, and permissions / sharing management (reading a link the user already
  has is supported via `files_get_shared_content`).
- Selecting other users' drives.

## When something fails

- **A tool named here is missing from `tools/list`** → the user's token lacks its scope. Reads accept
  `Files.Read`, `Files.ReadWrite`, `Files.Read.All`, `Files.ReadWrite.All`, `Sites.Read.All` or
  `Sites.ReadWrite.All`; `files_search_sites` requires `Sites.Read.All` or `Sites.ReadWrite.All`.
  Writes accept `Files.ReadWrite`, `Files.ReadWrite.All` or `Sites.ReadWrite.All`, and
  `files_get_shared_content` accepts those same scopes (Graph documents `Files.ReadWrite` as the
  least privileged delegated permission for `/shares`, so a `Files.Read`-only token cannot use it).
  `Files.Read` and `Files.ReadWrite` cover only the user's own files; SharePoint libraries need
  `Files.Read.All` or `Sites.Read.All` (or a ReadWrite variant). Calling a hidden tool anyway
  returns `insufficient_scope` with `required_scopes`; report it rather than working around it.
  An empty `required_scopes` means the name is not a tool of this server: use a listed name,
  there is no scope to report.
- **`401`** → the token is missing or expired; ask the caller for a fresh one.
- **429 / `graph_throttled`** → nothing happened. A read returns the error with `retry_after`; a
  write returns `rejected` with `error.retry_after`. Pause **all** `files_*` calls, not just the
  failed one, and wait that many seconds; back off exponentially if it is missing. Never retry
  sooner: throttled calls still count against the limit and prolong the throttle. Then repeat the
  failed call, a write included, and carry on one call at a time. If the wait is too long for the
  task, stop and tell the user which paths are done and which are not; never report a partial
  walk or upload as complete.
- **`graph_unavailable` or another `retryable` error** → wait `retry_after` (back off if it is
  missing) and retry reads only. On a write, follow `status` in the table above: `indeterminate`
  must not be repeated blindly.
- **`content_too_large`** → nothing was downloaded. If `total_bytes <= max_allowed_bytes`, retry
  once with `max_bytes = total_bytes`; for a conversion (no `total_bytes`) below the limit,
  follow the hint to retry once with a larger `max_bytes` or omit `format`. If it is bigger than
  10 MiB (or a conversion with no `total_bytes` is already at 10 MiB), tell the user it cannot be
  read through this tool and ask for a smaller file/export. Do not loop.
- **`conversion_refused`** → Microsoft did not convert the file to the requested `format`
  (status 4xx from its download host). Retry once at most; if it fails again, omit `format`
  (and `width`/`height`) to read the original bytes, or tell the user the file cannot be converted. Do not loop.
- **`not_a_file`** → the path/link is a folder or package (e.g. a OneNote notebook); `files_list`
  the folder or ask the user for a link to a specific file.
- **`file_size_unknown`** → Graph reported no size, so the file cannot be read with a bound; tell
  the user.
- **`invalid_graph_url`** → the `next` cursor was altered, or you passed it without the `path` it
  came from (or with a different one); restart from the first page.
- **Validation errors** (bad path, `max_bytes` out of range) mean nothing was sent; fix the
  arguments.
- **HTTP 413 on `files_upload`**, with no tool result → the call was over 4 MiB (a file of about
  3 MiB or more). Nothing was written; do not retry.
- **Not found** → re-`files_list` the parent folder and use the `path` it returns; do not guess a
  neighbouring path, and do not list a file's path (only folders have children).
- **`graph_forbidden` on a SharePoint site or library** → do not retry it: `retryable` is false.
  If you found the site with `files_search_sites` (which needs `Sites.Read.All` or
  `Sites.ReadWrite.All`), or other sites or libraries work, the scopes are fine: the signed-in user
  has no access to this one, or it is protected, and reconnecting will not help. Skip it, carry on
  with the rest and tell the user which site you could not read, so they can ask its owner or an
  admin. Ask the user to reconnect with `Files.Read.All` or `Sites.Read.All` only if
  `files_search_sites` is not listed and no site or library works.
- **`sensitivity_label_blocked`** → the organization's policy stopped the read; nothing was
  downloaded. Relay the `hint` to the user and stop: do not retry the same file through another
  path, `drive_id`, `format` or `files_get_shared_content`. `label_check_forbidden` means the
  token lacks `Files.Read.All` / `Sites.Read.All`, which the label check needs even for the
  user's own files — ask the user to reconnect with one of them. Only `label_check_failed` may be
  retried once, later.

## Golden path

1. Check the tool is listed; if not, report the missing scope.
2. `files_list` / `files_stat` to establish the exact drive-relative path — or, when the user gave
   a sharing URL, `files_get_shared_content` with that URL as-is.
3. Read with a bounded `max_bytes` and check `truncated`; page with `next` verbatim.
4. Write without `confirm`, show the path and the overwrite risk, get approval.
5. Repeat the identical call with `confirm: true`.
6. `confirmed` → done, no `files_stat` · `confirmed_but_unreadable` → done, no retry · `rejected` →
   nothing happened · `indeterminate` → `files_stat` to verify, never re-upload blindly.
7. Report the exact paths you touched.
