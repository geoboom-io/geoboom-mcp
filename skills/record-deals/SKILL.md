---
name: record-deals
description: Record and follow up GEOboom deals with publishers using the geoboom MCP tools. This covers writing the brand's entry for a publisher's article and sharing it, turning an agreed thread into a deal, checking placements are live, and keeping terms up to date. Use when a publisher agreed to a mention or link, asks for our copy, sends an invoice, or when the user asks about deals, placements, payments owed or whether links are live.
---

# Record and follow up deals

A **deal** is what was agreed with a publisher: what each side gives (a placement or a
payment), the price, and its **placements**. A placement is a link or mention on a page, with
its anchor and rel. GEOboom checks live placements every day.

## The entry a publisher asked for

When a publisher agrees to include the brand in an article, they need our entry:

1. `blurbs_generate`, with the article's URL (`hostUrl`) and the thread. It reads the
   article, matches how its entries look and how long they are, and writes the brand's entry
   from the project's placement brief. This takes up to a minute.
2. Show it to the user and make their edits. Save them with `blurbs_update`.
3. `blurbs_share` makes a link the publisher opens to read it, frozen as it is now. Put that
   link in the reply (work-inbox skill). Edit first, then share; each call makes a new link.
   `blurbs_revokeShare` withdraws one for good.

The brief behind every entry is read with `projects_getBrief`. `projects_setBrief` replaces it
with the user's words, and `projects_rewriteBrief` writes it again from the brand's site.

## From an agreed thread to a deal

1. `deals_draftFromThread` reads the thread, including Google Docs and files, and proposes the
   deal. The proposal covers:
   - whether it is a deal at all (`isDeal`);
   - what each side gives and the prices;
   - every placement, each with the quote it rests on and what is still missing.

   It writes nothing. It takes ten seconds to a minute.
2. Check the proposal with the user, especially money and anchors. Money is in **cents**, with
   a currency.
3. `deals_duplicates` asks whether the project already has a deal promising those placements.
   If it does, `deals_linkThread` adds this thread to that deal instead of making a second one.
4. `deals_createFromThread` keeps the proposal in one call. It also reads the invoice when one
   is named. Anything listed in `refused` was not taken; tell the user.
5. Without a thread, use `deals_create`, then `deals_update` (price and payment) and
   `deals_addPlacement`.

## Keeping it true

- **Live**: `deals_updatePlacement` marks a placement live. `deals_recheckPlacement` checks it
  now, rather than at the daily check, for example after a publisher says it is up.
- **Not as agreed**: `deals_get` lists what a check found, such as a different anchor, a
  nofollow or another position. If the user is fine with it, `deals_acceptFindings` makes that
  the terms. If not, reply to the publisher.
- **The thread moved on**: `deals_proposeUpdate` lists what the thread says should change.
  `deals_applyUpdate` writes the changes the user picks. `deals_dismissSignals` says nothing
  needs changing.
- **Undo**: `deals_versions` lists every state. `deals_restoreVersion` puts one back.
  `deals_removePlacement` is only for a placement written down by mistake; one that came down
  is set to status `removed` instead.
- **Invoices**: `deals_readInvoice` reads the publisher's invoice onto the deal.
- **Notes**: `deals_addNote`, for what was said on a call.
- **Done or dead**: `deals_archive` stops tracking a deal, and can reopen it.

## Reporting

`deals_list` lists deals by state, for a project or a campaign, with counts per state and how
many are owed payment. Use it to answer "what did we get?" and "who do we still owe?".

## Publishing their copy on the brand's WordPress

If an owner has connected the project's WordPress site (`sites_list`), a publisher's copy for
the brand's own article can go in with:
- `sites_previewPublish`, then `sites_publish`;
- `sites_undoPublish` to take it out while nobody has edited the article.

Always preview and get the user's go before publishing.
