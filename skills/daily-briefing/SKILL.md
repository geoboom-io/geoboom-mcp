---
name: daily-briefing
description: Give a short, read-only GEOboom briefing with the geoboom MCP tools, covering what needs the user today, how campaigns are doing and payments owed. Use when the user asks what needs them in GEOboom, for a morning or daily update, how their campaigns are doing, or what to do first.
---

# GEOboom daily briefing

Only read. Change nothing and send nothing.

1. `org_get`: credits available, and whether sending is paused for billing.
2. `threads_list` with tab `need_action`: how many publisher threads are owed an answer, and
   the three most pressing, each in one line (who, what they want).
3. `drafts_list`: how many drafts are waiting to be sent.
4. For each project (`projects_list`), each running campaign's `campaigns_progress`: what it
   is waiting on, in one line.
5. `deals_list`: deals agreed but not yet live, placements a check found not as agreed, and
   payments owed.

End with what you suggest the user does first. Offer to work the inbox (the work-inbox skill)
if threads are waiting.
