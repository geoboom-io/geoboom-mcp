---
name: run-campaign
description: Run GEOboom publisher outreach from a brand to scheduled pitches, using the geoboom MCP tools. Use when the user wants to get their brand mentioned or linked on pages AI answers cite, find link-building or mention prospects, set up or check a GEOboom project or campaign, choose keywords or AI prompts to prospect from, decide which prospects fit, write or test outreach templates, or schedule and launch pitches.
---

# Run a GEOboom campaign

GEOboom gets a brand mentioned or linked on the pages AI answers cite and Google ranks, by
pitching each page's publisher a personal email from the brand's own mailboxes. You drive it
through the `geoboom` MCP tools. They are the same operations as the GEOboom app, so what you
do shows up there, and the same rules apply.

## The objects

- **Organisation**: the account. It holds the credits, mailboxes and templates. `org_get`.
- **Project**: one brand (its site, its pitch and its placement brief). `projects_list`.
- **Campaign**: a group of prospect pages pitched together, inside a project. It starts
  **paused and empty**. `campaigns_list`, `campaigns_progress`.
- **Prospect**: one page (URL) in a campaign. It is undecided, a fit or not a fit, then
  scheduled, sent and replied.
- **Thread**: a conversation with a publisher. See the work-inbox skill.
- **Deal**: what was agreed with a publisher, and its placements. See the record-deals skill.

## Start by looking

Before changing anything, read where things stand:

1. `org_get`: credits available, whether the organisation is activated, and whether sending is
   paused for billing.
2. `projects_list`, then `campaigns_list` for the project.
3. `campaigns_progress` for the campaign. It tells you what setup still lacks and what each
   step has left. Let it tell you the next step instead of guessing.

## From a brand to scheduled pitches

1. **Project and campaign.** `projects_create` makes a project, but only if the brand has
   none yet. `campaigns_create` makes a campaign, which starts paused with no URLs.
2. **Choose where prospects come from**, with the user. One source feeds a campaign:
   - Searches the brand's buyers make: `prospecting_suggestKeywords` proposes keywords
     from a page of the brand's site, and `prospecting_keywordSuggestions` reads them once
     they're ready. Save the chosen ones with `prospecting_saveKeywords`.
   - Questions buyers ask AI: `prospecting_suggestPrompts`, then `prospecting_promptSuggestions`,
     then `prospecting_savePrompts`. This finds the pages AI answers cite, which is the core of
     AI visibility.
   - Competitors' backlinks: `prospecting_saveCompetitors`.
   - An AI-visibility tracker the organisation has connected: `trackers_projects`, then
     `trackers_connect`.
   - The user's own list of URLs: `prospects_import`.

   Then make the source live with `prospecting_setMode`.
3. **Find prospects.** `prospecting_run` **spends credits** (it buys search results or AI
   answers). Say so before you run it. It returns a `jobId` at once and takes minutes. Poll
   `jobs_get` occasionally rather than in a tight loop, and read `prospecting_latestRun` for the
   counts. Only one run at a time per campaign.
4. **Decide.** `prospects_list` with `undecided` shows the pages found, most valuable first.
   - To let the campaign's rules decide: run `prospects_planAutoFilter` first (it writes
     nothing), show the user what it would do, then run `prospects_autoFilter`.
   - To decide by hand: `prospects_setVerdict`.
   - A fit is then searched for contacts (`prospects_process` does this again for a page).
5. **The letter.** `templates_list` shows the templates. To write a new one, try it first with
   `templates_test`, which takes one to two minutes and sends nothing. Then save it with
   `templates_create`. A new template joins every auto-mode campaign of its pitch type at once,
   unless it is created `pickedOnly`.
6. **Schedule and launch.**
   - `prospects_previewSchedule` shows what the mailboxes can carry and what it costs. Show
     the user this.
   - `prospects_schedule` schedules the fits. To read each first email before it goes, use
     `prospects_scheduleDrafts` instead.
   - `campaigns_resume` launches the campaign. Nothing is sent while the campaign is paused.

## Spending and sending: always ask first

- Tools that send email or commit credits require an `idempotency_key`. Make a fresh UUID for
  each intended action, and reuse the **same** key only when retrying that same action. A
  retry with the key returns the first answer and never sends or charges twice.
- `prospects_schedule`, `campaigns_resume` and `drafts_send` answer **with the cost first** when
  there is one. Show the user the cost, and call again only after they agree: pass that cost
  as `agreedCost` (or `costConfirmed` for `drafts_send`), with a new key.
- Never schedule, launch or send without the user's explicit go-ahead for that specific
  action. Reading, previewing and deciding prospects are fine to do on your own.
- Don't quote prices from memory. The tools state each cost.

## When something refuses

A refusal is a tool error that says what was wrong in plain words: a missing permission, no
credits, or something not found. Tell the user what it says.
- If a permission is missing, an owner can grant it by reconnecting GEOboom.
- If credits are short, the user buys more in the GEOboom app.

## Not available through tools

These are done in the GEOboom app, at https://www.geoboom.io/app:
- billing and buying credits or mailboxes;
- members and permissions;
- deleting projects or campaigns;
- connecting WordPress.

Point the user there instead of trying a workaround.

More detail on tools and order: [references/first-session.md](references/first-session.md).
