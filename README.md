# GEOboom MCP server

Link building and mention outreach from your AI agent, with the permissions the owner approves.

GEOboom aims outreach at the pages that ChatGPT, Perplexity, Google AI Overviews and Google search already cite for your market. It checks every page against your brand, drops off-topic sites, competitors and link farms, and pitches each publisher a personal email from your own mailboxes. This remote MCP server exposes the same operations as the GEOboom app, so an agent in Claude, ChatGPT, Cursor or another MCP client can set up campaigns, decide prospects, work the replies and record deals.

| | |
|---|---|
| Server URL | `https://api.geoboom.io/mcp` |
| Transport | Streamable HTTP, without sessions |
| Authentication | OAuth 2.1 (PKCE), or an API key (`gbk_...`) as a Bearer token |
| Official MCP Registry | `io.geoboom/mcp` |
| Documentation | https://www.geoboom.io/docs/mcp |

The server is hosted by GEOboom, so there is nothing to install or run. This repository holds the connection details, the registry metadata ([`server.json`](server.json)) and [Agent Skills](skills) that teach an agent the workflow. You need a GEOboom account: [geoboom.io](https://www.geoboom.io).

## Connect

### Claude Code

```bash
claude mcp add --transport http geoboom https://api.geoboom.io/mcp
```

Then run `/mcp`, select `geoboom` and choose Authenticate.

For the connector together with the skills and a `/geoboom:today` command, install the plugin instead:

```
/plugin install geoboom --marketplace geoboom-io/claude-plugin
```

### Claude (web and desktop)

Open Settings → Connectors, choose Add custom connector, name it GEOboom and enter `https://api.geoboom.io/mcp`.

### ChatGPT

Go to Plugins, click Add, then Add custom MCP server. Name it GEOboom, enter `https://api.geoboom.io/mcp` as the server URL, keep OAuth and create it. On Business, Enterprise and Edu plans, admins decide who can add one.

### Cursor

Add this to `~/.cursor/mcp.json`, then find `geoboom` under Customize and sign in:

```json
{
  "mcpServers": {
    "geoboom": { "url": "https://api.geoboom.io/mcp" }
  }
}
```

### Other clients and API keys

Any MCP client that supports Streamable HTTP and OAuth 2.1 can connect. For clients that cannot sign in, make a key in GEOboom under Settings → Integrations (it starts with `gbk_`) and send it as a Bearer token:

```bash
claude mcp add --transport http geoboom https://api.geoboom.io/mcp \
  --header "Authorization: Bearer gbk_..."
```

```json
{
  "mcpServers": {
    "geoboom": {
      "url": "https://api.geoboom.io/mcp",
      "headers": { "Authorization": "Bearer gbk_..." }
    }
  }
}
```

## Permissions

The person approving the connection chooses its scopes. Sending and spending start switched off, and every owner gets an email when a connection is approved.

| Scope | Allows |
|---|---|
| `read` | Viewing projects, campaigns, prospects, publishers, contacts, deals and the inbox |
| `campaigns:write` | Creating and changing projects and campaigns, setting up prospecting, importing URLs, deciding fits, editing drafts |
| `prospecting:spend` | Running prospecting, setting monthly credit budgets, turning on automatic scheduling |
| `mail:send` | Replying on threads, sending first emails, launching or resuming campaigns |
| `deals:write` | Recording deal terms, prices, payments and placements, writing entries for publishers' articles |
| `site:publish` | Publishing a publisher's copy to the project's connected WordPress site, and undoing it |

Some things stay in the GEOboom app whatever the scopes: billing, members, keys and connections, connecting WordPress sites, and deleting projects or campaigns.

## Tools

Every operation in the [GEOboom API](https://www.geoboom.io/docs/api) is a tool, named with an underscore (`deals.create` is `deals_create`). They follow the campaign workflow:

- **Set up:** `org_get`, `projects_create`, `projects_getBrief`, `campaigns_create`, `campaigns_progress`, `templates_test`, `templates_create`
- **Find prospects:** `prospecting_suggestKeywords`, `prospecting_suggestPrompts`, `prospecting_saveCompetitors`, `prospecting_run`, `trackers_connect`, `prospects_import`, `jobs_get`
- **Decide:** `prospects_list`, `prospects_setVerdict`, `prospects_planAutoFilter`, `prospects_autoFilter`
- **Pitch:** `prospects_previewSchedule`, `prospects_schedule`, `drafts_list`, `drafts_send`, `campaigns_resume`
- **Answer:** `threads_next`, `threads_reply`, `threads_snooze`, `threads_forward`, `publishers_forProject`
- **Record:** `deals_draftFromThread`, `deals_createFromThread`, `deals_recheckPlacement`, `blurbs_generate`, `blurbs_share`
- **Publish:** `sites_previewPublish`, `sites_publish`, `sites_undoPublish`

The full list with inputs is in the [API reference](https://www.geoboom.io/docs/api#operations) and the [OpenAPI spec](https://api.geoboom.io/v1/openapi.json).

## Skills

The [`skills`](skills) folder holds Agent Skills (`SKILL.md`) for agents that support them. They work with any client connected to the server under the name `geoboom`.

- [`run-campaign`](skills/run-campaign/SKILL.md): from a brand to scheduled pitches, covering keywords or AI prompts, prospects, templates and scheduling
- [`work-inbox`](skills/work-inbox/SKILL.md): publishers' replies, giving each thread its next step
- [`record-deals`](skills/record-deals/SKILL.md): entries for publishers' articles, deals from agreed threads, and live placement checks
- [`daily-briefing`](skills/daily-briefing/SKILL.md): a read-only summary of what needs you today

For Claude Code, copy a skill folder into `~/.claude/skills/`, or install the [plugin](https://github.com/geoboom-io/claude-plugin), which includes them.

## Safeguards

- Tools that reach outside GEOboom or commit credits need an `idempotency_key`. A retry with the same key returns the first result and never sends or charges twice.
- A reply identical to one sent on the same thread in the last 24 hours is refused, and so is a reply when a newer message has arrived than the one the agent read.
- `prospecting_run` returns a `jobId` at once; track it with `jobs_get`.
- GEOboom checks live placements every day, and `deals_recheckPlacement` checks one at once.

## Pricing

The MCP server is included in every GEOboom plan, the free one too. The free plan covers one project; outreach needs the subscription, from $150 a month. Fees that sites charge for placements are separate.

## Learn more

- [Link building MCP: outreach from Claude, ChatGPT or Cursor](https://www.geoboom.io/blog/link-building-mcp)
- [10 best MCP servers for link building and outreach](https://www.geoboom.io/blog/best-mcp-servers-for-link-building)
- [GEOboom MCP docs](https://www.geoboom.io/docs/mcp)

Support: https://www.geoboom.io/support (support@geoboom.io) · [Privacy](https://www.geoboom.io/privacy) · [Terms](https://www.geoboom.io/terms)

## License

The contents of this repository are released under the [MIT License](LICENSE). The GEOboom service is covered by its [Terms](https://www.geoboom.io/terms).
