# Spica Post

Spica Post publishes and schedules social posts for small businesses, creators and agencies. This
extension connects Gemini CLI to the hosted Spica Post MCP server at `https://app.spicapost.com/mcp`.
The first tool call opens a browser sign-in; the customer approves it there. Never ask for an API key.

## How to start

- If no brand is saved yet (`brand_get` answers null), or the person asks to get set up, call
  `setup_start` and follow its steps.
- A login can hold several brands. Call `brands_list` first and pass its `brandId` in every call.
  Say which brand each action is for.
- For anything beyond everyday posting (link pages, QR codes, short links, blog articles, inbox,
  auto-crosspost, team approvals, webhooks, CSV exports), call `tools_search` for the exact tool name,
  then `tools_read` or `tools_run`.

## Posts

- Write from `brand_get` and `playbook_get`. Pick topics with `coverage_get` and `topics_add`.
- Upload made pictures through `media_upload_link` (one-time link), never as base64.
- Save with `drafts_create`, check with `drafts_validate` and `grader_get`, and hand over each
  draft's link.
- LinkedIn posts always carry one PDF, even for a single page.

## Never without a yes

Nothing is published, scheduled, retried, approved, replied to in public or put live without the
person's explicit yes to that item. In a team workspace with approvals on, submit with
`approvals_submit` instead of publishing.

Live networks today: Instagram, X, LinkedIn, Bluesky, Mastodon and WordPress. Others switch on as
each network approves.

Help: https://spicapost.com/mcp/ · info@spicapost.com
