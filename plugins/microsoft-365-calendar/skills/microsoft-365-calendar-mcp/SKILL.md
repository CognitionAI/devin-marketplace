---
name: microsoft-365-calendar-mcp
description: "Use the Microsoft 365 Calendar MCP tools (calendar_*) to list events in a date range, read an event, and create, update or delete events and meetings with attendees. Invoke whenever a task involves the user's calendar: it gives exact tool signatures, how to express start/end times and time zones, how to find event IDs, paging rules, the preview-then-confirm flow required before invitations or cancellations go out, and how to interpret confirmed / confirmed_but_unreadable / rejected / indeterminate results."
---

# Microsoft 365 Calendar (MCP tools)

Connect to the calendar endpoint `/calendar/mcp`. It exposes only `calendar_*` tools — mail,
files, Teams, tasks and people lookups live behind separate endpoints.

## Choosing a tool

| You want to…                                      | Call                    |
| ------------------------------------------------- | ----------------------- |
| Check which account this endpoint is signed in as | `calendar_me`           |
| See what is on the calendar in a period           | `calendar_list_events`  |
| Read one event's details                          | `calendar_get_event`    |
| Book a meeting or block time                      | `calendar_create_event` |
| Change time, subject, location or attendees       | `calendar_update_event` |
| Cancel / remove an event                          | `calendar_delete_event` |

## Tool signatures

| Tool                                                                                                                                                                                       | Notes                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `calendar_me()`                                                                                                                                                                            | Signed-in user (`id`, `display_name`, `mail`, `user_principal_name`) and `tenant_id` for this endpoint's token. Other M365 endpoints have their own tokens and may be signed in as someone else. |
| `calendar_list_events(start, end, limit?, cursor?)`                                                                                                                                        | ISO 8601 `start` (inclusive) / `end` (exclusive). Recurring series are expanded into occurrences; times come back in **UTC**.                                                                    |
| `calendar_get_event(event_id)`                                                                                                                                                             | One event.                                                                                                                                                                                       |
| `calendar_create_event(subject, start, end, body?, body_html=false, location?, attendees?, is_all_day?, is_reminder_on?, reminder_minutes_before_start?, show_as?, confirm=false)`         | **With attendees this sends invitations.**                                                                                                                                                       |
| `calendar_update_event(event_id, subject?, start?, end?, body?, body_html?, location?, attendees?, is_all_day?, is_reminder_on?, reminder_minutes_before_start?, show_as?, confirm=false)` | Omitted properties are untouched; at least one change required.                                                                                                                                  |
| `calendar_delete_event(event_id, confirm=false)`                                                                                                                                           | Deletes from the signed-in calendar; only the organizer's deletion sends cancellations.                                                                                                          |

## Times and time zones (get this right)

- Write times are `{"date_time": "2026-09-02T10:00:00", "time_zone": "Europe/Madrid"}`: a
  **naive local timestamp** plus an IANA or Windows zone. Do not put a `Z` or an offset inside
  `date_time`: the server does not reject it, and combined with a non-UTC `time_zone` the result
  is ambiguous. Omitting `time_zone` means UTC. An ISO 8601 string with an explicit offset
  (`"2026-09-02T10:00:00Z"`) is accepted too and read as that UTC instant; a string without
  an offset is rejected rather than guessed.
- `list_events` `start`/`end` are ISO 8601 instants with an explicit offset
  (`"2026-09-01T00:00:00Z"`, `"2026-09-01T00:00:00-07:00"`). A value without an offset
  (`"2026-09-01T00:00:00"`, `"2026-09-01"`) is rejected rather than read as UTC, so for "today"
  in the user's zone send local midnight with that zone's offset. Returned event times are
  UTC — convert before showing them to the user.
- Always tell the user which time zone you used when you book something.
- All-day events: set `is_all_day: true` with midnight-to-midnight local times.

## Discovering ids

- Event id → `calendar_list_events` over the relevant range (or `calendar_get_event` if you
  already have one). Never guess an id.
- Attendee addresses → use what the user gave you. If you had to infer who a person is, confirm
  with the user first; you can optionally resolve them with the Directory MCP
  (`directory_search_users`) if that endpoint is also connected.

## Reading and paging

- Always pass a real range; do not sweep a whole calendar to find one meeting.
- Lists return `{ "items": [...], "next": <cursor|null> }`. For more, repeat the call with
  `cursor` set to `next` **verbatim**, changing nothing else. Never edit or build a cursor URL.
  Only `next: null` means the range is exhausted. `limit` defaults to 25, max 200.
- Results are narrow projections; use the fields returned. `body_preview` is a short plain-text
  excerpt of the description; no tool returns the full body.

## Writing: preview → approval → confirm

Every write takes `confirm` (default `false`).

1. Call it **without** `confirm`. Nothing reaches the calendar; you get `rejected` with a
   `confirmation_required` error. There is no rich preview body here — restate the change
   yourself: subject, start/end with time zone, attendees, location.
2. Get explicit approval. Creating or updating an event with attendees **emails invitations**.
   Before deleting a meeting, check `is_organizer` in the event: `true` means Graph
   sends attendees a cancellation; `false` means removing the event from the signed-in
   calendar does not cancel it for everyone. If `null`, read it with `calendar_get_event`;
   if still unknown, don't promise either outcome.
3. Re-run the **identical** call with `confirm: true`.

Read `status` on the result:

| `status`                   | Meaning                                              | Do                                                                                                                                                                                       |
| -------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `confirmed`                | It happened.                                         | Report success using `body` (contains the event id).                                                                                                                                     |
| `confirmed_but_unreadable` | **It happened**; only the response was unreadable.   | Treat as success. Do **not** retry. `calendar_list_events` to recover the event.                                                                                                         |
| `rejected`                 | Nothing happened (no `confirm`, or invalid request). | `error.error == "confirmation_required"`: it was a preview — get approval, retry with `confirm: true`. Any other `error` (`invalid_request`, a 4xx): fix the arguments and retry safely. |
| `indeterminate`            | It **may** have happened (timeout / server error).   | **Do not re-create the event** — you would duplicate invitations. List the range, then tell the user it is unverified.                                                                   |

`calendar_delete_event` may be retried once after verifying state. `calendar_create_event` must
never be blindly retried.

## Best practices

- `attendees` is a list of
  `{"address": "ana@contoso.com", "name"?: "Ana", "kind": "required"|"optional"|"resource"}`;
  `kind` defaults to `required`. Addresses are **not validated**: a malformed one (`not-an-email`)
  is saved as-is and the call still returns `confirmed`, so check every address before
  confirming.
- `update_event` **replaces** the attendee list you send — include everyone who should stay.
- `body` on `update_event` **replaces the whole description**, and you cannot read the current
  one (only `body_preview`). Never send `body_preview` plus your addition: the call returns
  `confirmed` while everything past the excerpt, the formatting and, on a Teams meeting, the
  join details are gone. Send `body` only when the user gave the complete new description;
  to add to an existing one, ask them for the full text or to edit it in Outlook (`web_link`).
- A patch that changes `attendees` together with the reminder properties is sent as two
  sequential requests (everything else first, attendees second). If the first succeeds and
  the second does not, the result is `indeterminate` **with a `partial` object**:
  `partial.confirmed_fields` (already applied, e.g. `["subject", "is_reminder_on"]`),
  `partial.unconfirmed_fields` (always `["attendees"]`) and `partial.unconfirmed_status`
  (`rejected` = Graph refused the attendee change, safe to fix and resend **only the
  attendees**; `indeterminate` = unknown, re-read the event first). Nothing is rolled back:
  do not re-send the confirmed fields, and tell the user exactly which part is unverified.
- `show_as` ∈ `free`, `tentative`, `busy`, `oof`, `workingElsewhere`, `unknown`.
- `update_event` with nothing to change returns `rejected` / `invalid_request`; there is no way
  to clear a property.
- `body_html: true` sends the body as HTML; otherwise plain text.
- Never paste the bearer token, and never quote raw Graph error bodies to the user.

## Examples

```jsonc
// What does next week look like?
calendar_list_events { "start": "2026-09-01T00:00:00Z", "end": "2026-09-08T00:00:00Z" }

// Book a meeting: preview, ask, confirm
calendar_create_event {
  "subject": "Design sync",
  "start": { "date_time": "2026-09-02T10:00:00", "time_zone": "Europe/Madrid" },
  "end":   { "date_time": "2026-09-02T10:30:00", "time_zone": "Europe/Madrid" },
  "attendees": [{ "address": "ana@contoso.com", "kind": "required" }]
}
//  -> { "status": "rejected", ... confirmation_required }   nothing was created, no invites
calendar_create_event { /* identical arguments */ "confirm": true }
//  -> { "status": "confirmed", "body": { "id": "AAMk...", ... } }

// Move it 30 minutes later
calendar_update_event {
  "event_id": "AAMk...",
  "start": { "date_time": "2026-09-02T10:30:00", "time_zone": "Europe/Madrid" },
  "end":   { "date_time": "2026-09-02T11:00:00", "time_zone": "Europe/Madrid" },
  "confirm": true
}
```

## Not available — don't promise these

- Free/busy lookup or meeting-time suggestions.
- Responding to invitations (accept / decline / tentative).
- Creating or editing recurrence patterns — series are expanded on read, but writes are
  single-instance only.
- Other people's, shared or group calendars; only the signed-in user's default calendar.
- Attachments and Teams online-meeting links.

## When something fails

- **A tool named here is missing from `tools/list`** → the user's token lacks its scope. Reads need
  `Calendars.ReadBasic` (or `Calendars.Read`); every write needs `Calendars.ReadWrite`. Calling
  it anyway returns `insufficient_scope` with `required_scopes`; report it instead of looking
  for a workaround.
  An empty `required_scopes` means the name is not a tool of this server: use a listed name,
  there is no scope to report.
- **`401`** → the token is missing or expired; ask the caller for a fresh one.
- **429 / `graph_throttled`** → wait `retry_after` seconds (back off if it is missing), retry
  reads only, and keep at most 4 calls in flight per mailbox, in total across `calendar_*` and
  `mail_*` (contacts included): Outlook allows only 4 concurrent requests per mailbox, shared
  by calendar, mail and contacts. Prefer one `calendar_list_events` over a range to one
  `calendar_get_event` per event.
- **`invalid_graph_url`** → the cursor was altered; restart from the first page.
- **Validation errors** (bad range, empty patch) mean nothing was sent; fix the arguments.
- **Ambiguity** (which "Ana", which of two similar meetings) → ask the user before writing.

## Golden path

1. Check the tool is listed; if not, report the missing scope.
2. `calendar_list_events` over an explicit range to find the event id; page with `cursor`
   verbatim.
3. Write without `confirm`, restate subject / time + zone / attendees, get approval.
4. Repeat the identical call with `confirm: true`.
5. `confirmed` → done · `confirmed_but_unreadable` → done, no retry · `rejected` → nothing
   happened · `indeterminate` → verify by listing the range, never re-create.
6. Report the event id and the time zone you used.
