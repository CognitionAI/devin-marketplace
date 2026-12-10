---
name: microsoft-365-mail-mcp
description: "Use the Microsoft 365 Mail MCP tools (mail_*) to read Outlook mail, browse folders, send mail, create drafts, archive/move/mark messages, and manage personal contacts. Invoke whenever a task involves the user's mailbox or contacts: it gives exact tool signatures and arguments, how to discover folder/message/contact IDs, paging rules, the preview-then-confirm flow required for every write, and how to interpret confirmed / confirmed_but_unreadable / rejected / indeterminate results."
---

# Microsoft 365 Mail (MCP tools)

Connect to the mail endpoint `/mail/mcp`. It exposes only `mail_*` tools — calendar, files,
Teams, tasks and people lookups live behind separate endpoints.

## Choosing a tool

| You want to…                                      | Call                                          |
| ------------------------------------------------- | --------------------------------------------- |
| Check which account this endpoint is signed in as | `mail_me`                                     |
| See recent or unread messages                     | `mail_list`                                   |
| Read a message body                               | `mail_get`                                    |
| Read several message bodies                       | `mail_get_messages`                           |
| Find a folder id                                  | `mail_folders`                                |
| Send a message now                                | `mail_send_mail`                              |
| Leave a message for the user to send themselves   | `mail_create_draft`                           |
| Tidy the inbox                                    | `mail_archive`, `mail_move`, `mail_mark_read` |
| Look up / edit the user's personal contacts       | `mail_contacts_*`                             |

## Tool signatures

| Tool                                                                                                                                       | Notes                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `mail_me()`                                                                                                                                | Signed-in user (`id`, `display_name`, `mail`, `user_principal_name`) and `tenant_id` for this endpoint's token. Other M365 endpoints have their own tokens and may be signed in as someone else. |
| `mail_list(folder_id?, search?, unread_only=false, limit?, cursor?)`                                                                       | One page. `search` / `unread_only` cannot be combined; both unordered.                                                                                                                           |
| `mail_get(message_id)`                                                                                                                     | Full message including body and `ccRecipients`. Only when the list fields are not enough.                                                                                                        |
| `mail_get_messages(message_ids[])`                                                                                                         | Up to 20 ids in one Graph batch (Graph runs them 4 at a time). Returns `items` in request order, duplicates dropped; each has `message` or `error`.                                              |
| `mail_folders(limit?, cursor?)`                                                                                                            | Folder ids, display names, unread counts.                                                                                                                                                        |
| `mail_send_mail(subject, body, to[], body_type="Text"\|"HTML", cc?, bcc?, save_to_sent_items=true, confirm=false)`                         | Sends only with `confirm=true`.                                                                                                                                                                  |
| `mail_create_draft(subject, body, to[], body_type?, cc?, bcc?, confirm=false)`                                                             | Creates a draft; it is never sent. Recipients are not validated.                                                                                                                                 |
| `mail_archive(message_id, confirm=false)`                                                                                                  | Moves to the well-known archive folder.                                                                                                                                                          |
| `mail_move(message_id, destination_id, confirm=false)`                                                                                     | `destination_id` comes from `mail_folders`.                                                                                                                                                      |
| `mail_mark_read(message_id, confirm=false)`                                                                                                | Marks read.                                                                                                                                                                                      |
| `mail_contacts_list(email_address?, limit?, cursor?)`                                                                                      | Filter is an **exact**, case-insensitive address match, not a name search.                                                                                                                       |
| `mail_contacts_get(contact_id)`                                                                                                            | One contact.                                                                                                                                                                                     |
| `mail_contacts_create(given_name?, surname?, email_addresses?, business_phones?, mobile_phone?, job_title?, company_name?, confirm=false)` | At least one field required. Addresses are not validated.                                                                                                                                        |
| `mail_contacts_update(contact_id, ...same fields, confirm=false)`                                                                          | Omitted fields stay unchanged; at least one field required.                                                                                                                                      |
| `mail_contacts_delete(contact_id, confirm=false)`                                                                                          | Deletes.                                                                                                                                                                                         |

## Discovering ids

- Folder id → `mail_folders`, then pass it as `folder_id` / `destination_id`. The well-known
  names `inbox`, `drafts`, `sentitems`, `deleteditems`, `junkemail` and `archive` are accepted
  too. Never invent any other id; for archiving prefer `mail_archive` over `mail_move`.
- Message id → `mail_list` or `mail_get`. **A move or archive changes the id**: the old id
  returns not found afterwards, so use `body.id` from the `mail_move` / `mail_archive` result
  for any follow-up call.
- Contact id → `mail_contacts_list`.
- Copy every id character for character. A message id can be over 150 characters and repeat a
  long run in the middle, so it is easy to skip one, and a shortened id returns
  `graph_bad_request`. Do not URL-encode an id: the server does. After that error, copy the id
  again from the `mail_list` result instead of editing it.

## Reading and paging

- Always narrow the read: a `folder_id`, a `search` term, or `unread_only: true`. Do not page
  through a mailbox hunting for something.
- `search` + `unread_only` together raises an error; pick one. Without them the page is
  newest first; either one drops that ordering and the page comes in whatever order Graph
  picks. Before reporting "the latest unread", sort the items by `receivedDateTime` yourself,
  and page to `next: null` first if there is a `next` (the newest can be on a later page).
- Every list returns `{ "items": [...], "next": <cursor|null> }`. To get more, repeat the call
  with the **same arguments** (keep `folder_id`, `search`, `unread_only`, `email_address`) plus
  `cursor` set to `next` **verbatim**; a cursor without the `folder_id` it came from is rejected
  as not matching the collection. Never edit or build a cursor URL yourself. A short page does
  not mean the end — only `next: null` does. `limit` defaults to 25; larger values than 200 are
  capped.
- Results are narrow projections in Graph's camelCase (`displayName`, `parentFolderId`,
  `isRead`, `receivedDateTime`); list items carry `body: null` — use `mail_get` for the body.
- List items already carry `subject`, `from`, `toRecipients`, `receivedDateTime`, `isRead`,
  `hasAttachments` and `bodyPreview` (the first 255 characters of the body, as text). Triage,
  summarize and pick messages from those; call `mail_get` only for the messages whose full
  body or `ccRecipients` you actually need.
- A `mail_get_messages` item with `error.error: graph_throttled` → wait its `retry_after`, then
  call again with only the failed ids. Other items in the same result are valid.
- **At most 4 calls in flight per mailbox, in total across `mail_*` (contacts included) and
  `calendar_*`.** Outlook allows only 4 concurrent requests per mailbox, shared by mail,
  calendar and contacts; more fail with `graph_throttled` (429). Never fan out one `mail_get`
  per listed message: put the ids in one `mail_get_messages` call, and run batches one after
  another — one batch already uses the mailbox's 4 slots.

## Writing: preview → approval → confirm

Every write takes `confirm` (default `false`).

1. Call it **without** `confirm`. Nothing is sent; you get a non-PII preview (counts and
   lengths, e.g. `{"to_count": 1, "body_length": 15}`) with `status: rejected` and
   `error.error == "confirmation_required"`.
2. Show the user what will happen — recipients, subject, folder — and get explicit approval.
3. Re-run the **identical** call with `confirm: true`.

Read `status` on the result:

| `status`                   | Meaning                                              | Do                                                                                                                                                            |
| -------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `confirmed`                | It happened.                                         | Report success using `body`.                                                                                                                                  |
| `confirmed_but_unreadable` | **It happened**; only the response was unreadable.   | Treat as success. Do **not** retry. Read back if you need details.                                                                                            |
| `rejected`                 | Nothing happened (no `confirm`, or invalid request). | `error.error == "confirmation_required"`: it was a preview — get approval, retry with `confirm: true`. Any other `error`: fix the arguments and retry safely. |
| `indeterminate`            | It **may** have happened (timeout / server error).   | **Do not resend.** Check Sent Items or the folder with `mail_list`, then tell the user it is unverified.                                                      |

`mail_mark_read`, `mail_archive` and `mail_move` may be retried once after you verify state.
`mail_send_mail` and `mail_create_draft` must never be blindly retried.

## Best practices

- **There is no `mail_send_draft`.** Sending and drafting are separate: if the user wants to
  review before sending, `mail_create_draft` and tell them to send it from Outlook. Never create
  a draft and then also `mail_send_mail` the same content — that leaves two artifacts.
- `mail_send_mail` returns `{recipient_count, saved_to_sent_items}`, not the message; use
  `mail_list` on Sent Items if you need the sent item itself.
- Confirm inferred addresses with the user before sending. `mail_contacts_list` matches an
  address exactly and cannot search by name.
- `body_type` is `"Text"` (default) or `"HTML"`, in any letter case, so the `"text"` / `"html"`
  that reads return in `body.content_type` can be passed back. Markdown is not rendered.
- Only `mail_send_mail` validates addresses (a malformed or empty `to` is `rejected`).
  `mail_create_draft` accepts an empty `to` or `not-an-email` and returns `confirmed`, and
  `mail_contacts_create` stores such an address — check addresses before confirming.
- Never paste the bearer token, and never quote raw Graph error bodies to the user.

## Examples

```jsonc
// Read unread inbox mail, then page
mail_folders { }
mail_list { "folder_id": "AAMk...Inbox", "unread_only": true, "limit": 25 }
mail_list { "folder_id": "AAMk...Inbox", "unread_only": true, "limit": 25, "cursor": "https://graph.microsoft.com/v1.0/me/mailFolders/AAMk.../messages?$skiptoken=..." }

// Send: preview, ask, then confirm
mail_send_mail { "subject": "Q3 review", "body": "Notes attached.", "to": ["ana@contoso.com"] }
//  -> { "status": "rejected", "body": { "to_count": 1, "body_length": 15 }, "error": { "error": "confirmation_required", ... } }   nothing sent
mail_send_mail { "subject": "Q3 review", "body": "Notes attached.", "to": ["ana@contoso.com"], "confirm": true }
//  -> { "status": "confirmed", "body": { "recipient_count": 1, "saved_to_sent_items": true } }

// Tidy up
mail_archive { "message_id": "AAMk...", "confirm": true }
//  -> { "status": "confirmed", "body": { "id": "AAMk...NEW", ... } }   use the new id from now on
```

## Not available — don't promise these

- Sending an existing draft (`mail_send_draft` does not exist).
- Reply / reply-all / forward tools — compose a new message instead.
- Attachments (adding, reading or downloading them).
- Rules, categories, and shared or delegated mailboxes; only the signed-in user's mailbox.
- Deleting messages or marking them unread. To clean up, `mail_move` to `deleteditems`; the
  item stays there until the user empties the folder.

## When something fails

- **A tool named here is missing from `tools/list`** → the user's token lacks its scope. Tell them which to
  add: `Mail.Read` (read messages), `Mail.ReadBasic` (folders), `Mail.Send` (send),
  `Mail.ReadWrite` (draft/move/archive/mark read), `Contacts.Read` / `Contacts.ReadWrite`
  (contacts). Calling it anyway returns `insufficient_scope` with `required_scopes`; do not look
  for a workaround.
  An empty `required_scopes` means the name is not a tool of this server: use a listed name,
  there is no scope to report.
- **`401`** → the token is missing or expired; ask the caller for a fresh one.
- **429 / `graph_throttled`** → wait `retry_after` seconds (back off if it is missing), retry
  reads only, and lower your parallelism to at most 4 calls at a time. Don't retry the other
  parallel calls immediately: they share the same mailbox limit.
- **`graph_unavailable` / `graph_transport`** (Graph 5xx, timeout) → on a read, retry with
  backoff. On a write the result is `indeterminate` and its `error` has `retryable: false`:
  follow the status table above and never resend.
- **`graph_not_found` with `code: MailboxNotEnabledForRESTAPI`** (or
  `MailboxNotSupportedForRESTAPI`) → the signed-in account has no Exchange Online mailbox
  (on-premises, inactive or unlicensed). Every mail and contacts call fails the same way, so
  don't retry or look for another id; tell the user.
- **`invalid_graph_url`** → the cursor was altered; restart from the first page.
- **Validation errors** (`search` + `unread_only`, `limit: 0`) mean nothing was sent; fix the
  arguments. `mail_contacts_create` / `mail_contacts_update` with no fields fail as a tool error
  ("At least one contact field is required.") rather than a `rejected` status — same meaning,
  nothing was written.
- **Ambiguity** (several plausible recipients, unclear folder) → ask the user before writing.

## Golden path

1. Check the tool is listed; if not, report the missing scope.
2. Resolve ids (`mail_folders`, `mail_list`, `mail_contacts_list`) — never guess.
3. Read with explicit filters; page with `cursor` verbatim.
4. Write without `confirm`, show the preview, get approval.
5. Repeat the identical call with `confirm: true`.
6. `confirmed` → done · `confirmed_but_unreadable` → done, no retry · `rejected` → nothing
   happened · `indeterminate` → verify by reading back, never resend.
7. Report the recipients, folder and ids you actually used.
