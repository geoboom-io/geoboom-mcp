---
name: work-inbox
description: Work through GEOboom publisher replies with the geoboom MCP tools, reading each thread, answering, snoozing, passing or forwarding it, and handling drafts. Use when the user asks who replied, what publishers want, to answer or follow up with a publisher, to clear the GEOboom inbox, or to review and send waiting drafts.
---

# Work the GEOboom inbox

Publishers answer pitches with prices, questions, "send me the copy", "not me, write to our
editor", or a no. Your job is to give each thread the right next step, and to send nothing the
user hasn't approved.

## One thread at a time

1. `threads_next` returns the next thread owed an answer or a chase, with all its messages,
   and how many more are waiting. It returns null when none is.
   - To leave one for later, call it again with `skip`.
   - `threads_list` with tab `need_action` gives the whole list instead.
2. Before answering, find out what is already in play. `publishers_forProject` shows this
   brand's deals with that publisher, the pages pitched to them, other threads with them, and
   their stated terms. Don't offer what is already agreed, and don't contradict an earlier
   price.
3. Decide the next step with the user:

| The publisher… | Do |
|---|---|
| asks a question, quotes a price, wants details | draft a reply, show it, then send with `threads_reply` |
| wants our entry or copy for their article | see the record-deals skill (`blurbs_generate`, `blurbs_share`), then reply with the link |
| agreed terms | reply if needed, then record it (record-deals skill) |
| "I'll check and get back to you" | `threads_snooze` until a sensible day |
| out of office, a thank-you, nothing to answer | `threads_markHandled` |
| terms that don't fit the user | `threads_markNoDeal` (stops chasing every page of theirs in the project; `threads_reopen` undoes it) |
| "write to our editor instead" | `threads_forward` to that address |
| never wants to hear from us again | `publishers_setApproachable` to mark them do-not-approach (this stops every pitch to them) |

## Writing a reply

- Read the whole thread first with `threads_get` (`threads_next` already includes it). Pass the
  id of the newest message you read as `seenMessageId`. If a newer message has arrived, the reply
  is refused. Then read the new message and answer that instead.
- Write as the sender would: short, plain and specific to what the publisher said.
  - Open with a greeting.
  - **Don't sign it**: the mailbox's name and title are added below.
  - Leave `subject` empty to stay in the thread.
- To name a page, `threads_sites` and `projects_sitePages` list the brand's pages and the
  publisher's. `projects_getPage` reads one closely. Don't invent URLs.
- Attachments: `files_upload` first, then pass the file ids in `attachments`.
- Never agree a price, payment or terms the user hasn't approved. Never promise what the
  brand's brief doesn't say.
- **Show the user the reply and send only when they say so.** Sending needs an
  `idempotency_key`. Make a new one per reply, and reuse it only to retry that same reply.
  An identical reply on the same thread within 24 hours is refused anyway.
- From GEOboom's mailboxes a reply is queued and leaves within a minute. `threads_get` shows
  it become sent or failed.

## Drafts

`drafts_list` shows messages waiting to be sent.
- A draft marked `cold` is a first email. Check it with `drafts_previewFirstContact` and send it
  with `drafts_sendFirstContact`.
- Any other draft: edit it with `drafts_update`, then send it with `drafts_send`. That may
  answer with a cost first; ask the user, then call again with `costConfirmed`. Or drop it
  with `drafts_discard`, which can't be undone.

## Tidy-ups

- `threads_markRead` marks a thread read or unread.
- `threads_wake` brings a snoozed thread back.
- `threads_setProject` and `threads_setPage` say which brand and page a thread is about.
- `threads_split` splits a chain that carries a second arrangement.
