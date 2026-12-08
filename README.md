# Roo MCP — Inviting Links for your AI

[![npm version](https://img.shields.io/npm/v/@roo-bz/roo-mcp.svg)](https://www.npmjs.com/package/@roo-bz/roo-mcp) [![node](https://img.shields.io/node/v/@roo-bz/roo-mcp.svg)](https://www.npmjs.com/package/@roo-bz/roo-mcp) [![license](https://img.shields.io/npm/l/@roo-bz/roo-mcp.svg)](./LICENSE)
<!-- After the Glama listing is live, add its badge here:
[![Roo MCP connector](https://glama.ai/mcp/connectors/bz.roo/shortlinks/badges/score.svg)](https://glama.ai/mcp/connectors/bz.roo/shortlinks) -->

**Inviting Links that keep working after you share them, set up in one sentence to your AI.**

An Inviting Link sits on your own domain and its name says what opens: `go.mysite.co/save-your-seat`, not `bit.ly/4xQz92m`. With [Roo](https://www.roo.bz), each link can also run a small automation:

- **Scheduled redirects** — the waitlist until Monday 09:00, then checkout, with no one touching the link.
- **Smart (click-count) redirects** — the first 100 clicks get the early-bird page, everyone after gets the regular one.
- **Click webhooks** — every click can start a Make, Zapier or n8n scenario, or update a deal in your CRM.
- **Preview control** — the title, description and image people see when the link is shared on social and chat.
- **QR codes** for any link, and **custom domains** so links carry your brand.

All add-ons stack on one link. Ask for it in one sentence and Roo builds the whole thing.

[![Watch the 49-second demo: Roo creating an Inviting Link inside Claude](https://www.roo.bz/media/mcp-demo-poster.jpg)](https://www.roo.bz/mcp/)

*Watch the 49-second demo at [roo.bz/mcp](https://www.roo.bz/mcp/).*

## Try asking

1. "Make a launch link on my domain: waitlist page until December 15 at 9am, then the checkout page."
2. "Create a link where the first 50 clicks go to the free-seat form and the rest go to the paid page."
3. "Shorten this webinar URL and send every click to my Make webhook."
4. "Give me a QR code for the event link and set its preview image to our banner."

## Connect (hosted — recommended)

Roo's MCP server is hosted. There is nothing to install: add the URL below and sign in with your Roo account.

```
https://mcp.roo.bz/mcp
```

| Client | How |
| --- | --- |
| **Claude** (web, desktop, mobile) | Settings → Connectors → Add custom connector → name `Roo`, URL above → Connect, then sign in to Roo |
| **Claude Code** | `claude mcp add --transport http roo https://mcp.roo.bz/mcp` |
| **ChatGPT** | Settings → Connectors → add a custom connector with the URL above |
| **Cursor / VS Code / other clients** | Add a remote (Streamable HTTP) server: `{ "mcpServers": { "roo": { "url": "https://mcp.roo.bz/mcp" } } }` |
| **Gemini CLI** | `gemini extensions install https://github.com/dzisner/roo-mcp` |

The server signs you in with OAuth (dynamic client registration, PKCE). Clients that can't run an OAuth flow can send your Roo API key in an `x-api-key` header instead; create a key at [app.roo.bz](https://app.roo.bz) → Account Settings → API Keys.

No Roo account yet? Sign up free at [roo.bz](https://www.roo.bz).

## Tools

| Tool | What it does |
| --- | --- |
| `roo_whoami` | Check the connection and show your plan and usage |
| `roo_list_custom_domains` | List your branded domains |
| `roo_create_shortlink` | Create a link, optionally with every add-on in one call |
| `roo_get_shortlink`, `roo_list_shortlinks`, `roo_update_shortlink` | Read, list and change links |
| `roo_make_permanent`, `roo_update_permanent_settings` | Make a link permanent and manage its settings |
| `roo_set_scheduled_redirect` | Switch destination at set times |
| `roo_set_click_count_redirect` | Switch destination after a number of clicks |
| `roo_set_webhook` | Call your webhook on every click |
| `roo_set_preview_link` | Control the social and chat preview |
| `roo_set_qr_addon`, `roo_get_qr_code` | Add and fetch a QR code |

## Run it locally (stdio)

Prefer a local process? The same tools ship as an npm package.

### Option A — Claude Code plugin (MCP server + skill together)

```bash
claude plugin add https://github.com/dzisner/roo-mcp.git
```

Then set your API key once as a user environment variable so the spawned server inherits it:

```powershell
# Windows PowerShell
[Environment]::SetEnvironmentVariable('ROO_API_KEY', 'your-roo-api-key', 'User')
```

```bash
# macOS / Linux — in ~/.zshrc or ~/.bashrc
export ROO_API_KEY=your-roo-api-key
```

Restart your terminal and Claude Code. You get both:
- The 14 `roo_*` tools (via the MCP server declared in `.mcp.json`).
- The `roo-shortlinks` skill (in `skills/roo-shortlinks/`) that teaches Claude when to reach for which add-on.

### Option B — Manual MCP config (Claude Desktop, Cursor, Continue.dev, other MCP clients)

```json
{
  "mcpServers": {
    "roo": {
      "command": "npx",
      "args": ["-y", "@roo-bz/roo-mcp"],
      "env": { "ROO_API_KEY": "your-roo-api-key" }
    }
  }
}
```

See [SETUP.md](./SETUP.md) for the exact config file path per client.

## Local development

```bash
npm install
cp .env.example .env    # then paste ROO_API_KEY into .env
npm run build
node scripts/smoke.mjs  # spawns the built server, calls tools/list + roo_whoami
```

**Key resolution:** at startup the server looks for `ROO_API_KEY` in this order:
1. `process.env.ROO_API_KEY` — how MCP clients normally inject it via their `mcpServers.env` config.
2. `.env` in the package root (`../` from the built script) — convenience for local dev, especially when a desktop MCP client (Claude Desktop, etc.) doesn't reliably pass user env vars through to spawned processes.

If neither is present, the server exits with a clear error.

## Design & spec

- `DESIGN.md` — build brief (tool catalog, architecture, error handling).
- `skills/roo-shortlinks/SKILL.md` — companion Claude skill (judgment layer), bundled with the plugin.
- `SPEC-NOTES.md` — spec-vs-reality findings from live probes.
- `roo-openapi.json` — the extracted Swagger 2.0 spec.
- `docs/deploy.md` — hosting the `mcp.roo.bz` endpoint.
