<img src="logo.png" alt="Spica Post" width="96" height="96">

# Spica Post Agent Plugin & MCP Server

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.2-green.svg)]()
[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-3B9AF8)](https://spicapost.com/mcp/)
[![REST API](https://img.shields.io/badge/REST_API-318_routes-1F2A37)](https://spicapost.com/developers/)
[![Listed on Electra Index](https://electraindex.com/api/badge/spica-post)](https://electraindex.com/mcp/spica-post?utm_source=badge&utm_campaign=listing)
[![Spica Post MCP connector](https://glama.ai/mcp/connectors/com.spicapost/spica-post/badges/score.svg)](https://glama.ai/mcp/connectors/com.spicapost/spica-post)
[![Spica Post Mcp on AI Agents Listing](https://aiagentslisting.com/spica-post-mcp/badge.svg?claim=7129a60a67d3deecfc753878293e2e74)](https://aiagentslisting.com/mcp/spica-post-mcp)

Give your AI assistant or coding agent full social media publishing, brand voice, asset library, unified inbox (reply + moderation), auto-crossposting, RSS auto-posting, WordPress publishing, Evergreen recycling, Marketing CRM, Audience Campaign Landing Pages & Launch Kits, owned email broadcasts & welcome sequences, conversion webhooks, white-label client portals (/portal & /onboard), scheduled client reports, link pages, tracked short links, calendar sync, approvals, structured failure recovery and growth analytics through [Spica Post](https://spicapost.com).

- **Hosted MCP Endpoint:** `https://app.spicapost.com/mcp` (Streamable HTTP, OAuth with automatic discovery and registration: **no API key needed**) · Lean 39-tool default + progressive discovery (`tools_search`, `tools_read`, `tools_run`) · Ultra-lean 28-tool profile: `?profile=core` · Composable domain toolsets: `?profile=links,inbox` · Full flat catalog: `?profile=full`
- **MCP Surface:** **39-tool lean default** (36 daily tools + `tools_search`, `tools_read` and `tools_run` reaching all **327 tools**; **28** with `?profile=core`; all **327** flat with `?profile=full`), **18 guided prompts** with argument completions, and **18 read-only resources & 12 multi-brand URI templates**
- **Developer REST API & SDK:** 318 routes across 229 paths at `https://app.spicapost.com/v1` (OpenAPI 3.0.3: `/v1/openapi.json`), 29 signed webhook events (up to 25 endpoints per workspace), official zero-dependency TypeScript/JavaScript SDK (`@spicapost/sdk@1.0.0`)
- **CLI:** Zero-dependency `spica-cli` (v1.2.2 on npm; exposes `spica` and `spica-cli`, plus bundled fallback `skills/spica-post/scripts/spica.mjs`)
- **Registry ID:** `com.spicapost/spica-post` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.spicapost/spica-post)

**Networks:** Instagram (photos, carousels up to 20, video/Reels, Stories, collaborators and photo tags), X, LinkedIn (personal profiles + PDF document posts), Bluesky (including video and chained threads), Mastodon (any public server), Google Business Profile and WordPress (REST API v2) live today. Facebook Pages and Threads (Meta Batch 2A in review), Instagram comment-to-DM / inbox / insights (Batch 2B queued), TikTok (App Review approved; Content Posting API audit next), YouTube (OAuth verified; ToS compliance response sent 2026-12-12, audit in review), Pinterest (Standard upgrade pending) and LinkedIn Company Pages (Community Management API resubmitted 2026-12-13) activate as each network approves the app. See live [Channel Cards](https://spicapost.com/channels/) and the [Failed-Post Guide](https://spicapost.com/failed-posts/).

## Portable Agent Plugin (Cursor, Claude Code, VS Code, Windsurf, Codex)

This repo follows the open [Agent Plugins 1.0.0](https://agent-plugins.org) standard (`plugin.json` + `mcp.json` + `skills/`) alongside `.cursor-plugin/` and `.claude-plugin/`, so one repo works across every major client.

### Install skills + CLI fallback (`npx skills`)

Works with Cursor, Claude Code, Codex, Windsurf and other agents:

```bash
npx skills add unbowedgod/spica-post-mcp
```

Or install just the flagship skill:

```bash
npx skills add unbowedgod/spica-post-mcp --skill spica-post
```

### Claude & Claude Code

- **Claude (web, desktop, mobile):** Add [Spica Post from Claude's connector directory](https://claude.ai/directory/connectors/spica-post) in one click.
- **Claude Code plugin (connector + all 15 skills):**
  ```text
  /plugin install spica-post --marketplace unbowedgod/spica-post-mcp
  ```
- **Claude Code (MCP connector only):**
  ```bash
  claude mcp add --transport http spica-post https://app.spicapost.com/mcp
  ```

### Cursor, VS Code & Windsurf

Add to `~/.cursor/mcp.json` (or `.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "spica-post": {
      "type": "streamable-http",
      "url": "https://app.spicapost.com/mcp"
    }
  }
}
```

Or install the Cursor plugin from [Cursor Directory](https://cursor.directory/plugins/spica-post) / add `https://github.com/unbowedgod/spica-post-mcp.git` as a Remote Rule.

### Codex & Antigravity (`agy`)

```bash
codex mcp add spica-post --url https://app.spicapost.com/mcp
agy mcp add spica-post https://app.spicapost.com/mcp
```

### Gemini CLI

```bash
gemini extensions install https://github.com/unbowedgod/spica-post-mcp
```

Installs the Spica Post MCP server, its skills and a `GEMINI.md` guide. The first tool call opens a browser sign-in.

### Hermes Agent

Install from the Hermes plugin catalog, or add the server by hand in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  spica-post:
    url: "https://app.spicapost.com/mcp"
    auth: oauth
    trust: untrusted
```

Then run `hermes mcp login spica-post`, sign in and approve in the browser, and type `/reload-mcp` in a running session. No key goes in the file. `trust: untrusted` (also set in this plugin's `plugin.json`) makes Hermes ask you before each call, because the server's tools can publish, reply, delete posts and manage webhooks and your team.

### CLI only (terminal, CI, cron, headless agents)

Create an API key (`sp_live_...`) on your [Developers page](https://app.spicapost.com/developers), then run:

```bash
# Install globally from npm for the short `spica` command (zero dependencies):
npm i -g spica-cli
spica setup   # asks for the key, input hidden
spica accounts
spica post --text "New release is live." --accounts acc_1 --draft

# Or run directly without installing (includes machine-readable JSON help):
npx spica-cli help --json
npx spica-cli accounts
```

## Why Spica Post MCP (Context Efficiency, OAuth & Safety)

- **Progressive tool discovery (zero context bloat):** Bare `https://app.spicapost.com/mcp` serves a lean **39-tool catalog** (~12K tokens total) plus `tools_search`, `tools_read`, and `tools_run` to discover and invoke all **327 tools** on demand. Use `?profile=core` (28 tools), composable domain profiles (`?profile=publishing,links,inbox,blog,growth,agency,team`), or `?profile=full` when needed.
- **OAuth 2.1 Streamable HTTP (no API keys in chat):** Works out of the box with Claude, ChatGPT, Claude Code, Cursor, Codex, VS Code, Gemini, Grok, Perplexity, Le Chat, Hermes, and Antigravity (`agy`) via OAuth metadata discovery and dynamic client registration.
- **Role-capped assistant access & brand isolation:** On the approval screen, choose whether an assistant gets full access, **Write drafts only**, or **Read only**. Multi-brand logins require an explicit `brandId` on every tool call, and REST API keys are locked to a single brand.
- **Built for coding agents & CI:** Machine-readable [`agents.txt`](https://spicapost.com/agents.txt), OpenAPI 3.0.3 spec (`/v1/openapi.json`), [`llms.txt`](https://spicapost.com/llms.txt), [`llms-full.txt`](https://spicapost.com/llms-full.txt), and `npx spica-cli help --json`.

## Flat Pricing (No Per-Channel, Per-Seat or AI Credit Markups)

Spica Post runs no AI models of its own and charges **$0 in AI credit or token fees**. Studio, Pro, and Agency include a **7-day free trial** with full MCP and REST API access.

| Plan | Price | Brands | Connected Accounts | Team Seats | Highlights |
| --- | --- | --- | --- | --- | --- |
| **Starter** | **$99 once** | 1 | 3 | 1 | 1,000 posts/mo, 1 link page, MCP + REST API |
| **Studio** | **$29/mo** | 5 | 30 | 3 | Unlimited posts, 5 auto-crosspost rules, 5 RSS feeds, CRM (500 contacts), 5 campaign pages, client portals |
| **Pro** | **$99/mo** | 20 | 150 | 15 | Custom white-label domains, hosted bilingual blog, media kit, 25 crosspost rules, 2,500 CRM contacts, 25 campaign pages |
| **Agency** | **$150/mo** | 50 | 500 | Unlimited | Unlimited team seats, white-label Agency "Prepared by" branding, 50 crosspost rules, 5,000 CRM contacts, 100 campaign pages |

Full verified facts & live network table: [spicapost.com/brand-facts/](https://spicapost.com/brand-facts/) · [spicapost.com/pricing/](https://spicapost.com/pricing/)

## Included Skills (15)

| Skill | What it does |
| --- | --- |
| `spica-post` | Flagship all-in-one manual: OAuth MCP + CLI + `/v1` REST reference, platform options table, gotchas and safety guardrails |
| `get-started` | Read the business website, save the brand kit, connect accounts and draft a first post |
| `plan-a-week` | Plan, draft, validate and batch-schedule a week of platform-native posts |
| `grow-an-account` | Evidence-based channel growth brief (`growth_get`), measured winners and single-variable next tests with zero invented benchmarks |
| `fix-failed-posts` | Diagnose failed deliveries by canonical `kind` and `action`, protect queues with `accounts_hold` / `accounts_resume`, and recover safely |
| `check-results` | Whole-account analytics sync, topic and pillar rollups, follower growth, tracked short-link clicks, GBP & Search Console |
| `triage-inbox` | Read, filter and reply to comments and Google reviews across brands using saved replies |
| `scale-winners` | Identify top posts/videos and adapt them natively into other language brands |
| `rescue-and-manage` | Multi-brand daily briefings, failed-delivery recovery, reconnect links and batch edits |
| `links-and-domains` | Link-in-bio pages, Linktree import, custom domains, QR codes, short links and media kits |
| `client-review` | Zero-login client review links and live `.ics` / Google Sheets calendar sync |
| `triage-approvals` | Internal approval queues, client change requests and audit logs |
| `agency-brands` | Multi-brand portfolio management, onboarding new brands and moving accounts safely |
| `manage-team` | Team seats, role-bound invitations, permission updates and audit trails |
| `setup-webhooks` | Signed HTTPS webhooks for Slack, Zapier, Make or custom receivers |

## Privacy & Safety

- Nothing is published or scheduled until you explicitly approve it.
- OAuth MCP grants cover only your Spica Post workspaces and can be revoked anytime on your Account page.
- The CLI only sends your API key to `https://app.spicapost.com` (or localhost for development), whatever a flag, `SPICA_API_URL` or a config file in the current folder says. Save the key in your own terminal; never paste it into an AI chat.
- **Website:** https://spicapost.com · **Privacy:** https://spicapost.com/legal/privacy/ · **Terms:** https://spicapost.com/legal/terms/ · **Support:** info@spicapost.com
