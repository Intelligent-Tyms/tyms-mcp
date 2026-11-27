# [Tyms](https://tyms.ai) — Africa Business Intelligence MCP server

Africa Business Intelligence by Tyms is a hosted, read-only [MCP](https://modelcontextprotocol.io) server — **one unified endpoint covering every dataset** — giving AI agents verified, citation-backed business data for Africa: live across East Africa (Uganda, Kenya, Tanzania, Rwanda) and pan-African capital flows, and expanding continent-wide. Every record carries a verification status, source attribution and evidence links, and every dataset answers honestly about its own coverage through dedicated coverage and change-feed tools.

## Server

| Server | Endpoint | Tools | What it covers | Cursor |
|---|---|---|---|---|
| Africa Business Intelligence by Tyms | `https://mi-api.tyms.ai/mcp/mi` | 167 | African business intelligence by Tyms: verified tenders, markets, news, fuel, trade & capital data | [Install in Cursor](https://cursor.com/en/install-mcp?name=africa-business-intelligence&config=eyJ1cmwiOiJodHRwczovL21pLWFwaS50eW1zLmFpL21jcC9taT92ZW51ZT1naXRodWIifQ==) |

All endpoints are Streamable HTTP MCP. The unified surface is the one connection: `list_datasets` enumerates every dataset, `describe_dataset` gives each dataset's tool catalogue, and `call_dataset_tool` dispatches into any dataset's tools. Cross-dataset work is served by dedicated composition tools: `search_intelligence` (cross-dataset search), `entity_profile` (canonical entity profiles across datasets), and `analyze` — server-side code mode that runs a small read-only JavaScript program you supply, with a typed `mi.*` SDK over every in-scope dataset, so joins and aggregations happen in one call instead of dozens of round-trips.

Tool counts are **real-route full-scope catalogue totals**: every task, specialist, compatibility and feedback tool served by the production routes, excluding only the two onboarding tools (`about_dataset`/`getting_started`). `send_feedback` and full-scope diagnostic tools are included, so procurement is 46 here and 44 with normal read scopes (48 and 46 including the two onboarding tools). Because tools are scope-filtered per caller, a connected client with narrow scopes may see fewer.

## Quickstart

### Claude (ai / Desktop / Code)

Add a custom connector with the unified endpoint:

```
https://mi-api.tyms.ai/mcp/mi?venue=github
```

Claude discovers the OAuth flow automatically and prompts you to sign in with Tyms.

### VS Code

Add to your `mcp.json`:

```json
{
  "servers": {
    "africa-business-intelligence": {
      "type": "http",
      "url": "https://mi-api.tyms.ai/mcp/mi?venue=github"
    }
  }
}
```

### Cursor

Use the **Install in Cursor** link in the table above, or add the server manually in Cursor settings with the endpoint URL.

### Gemini CLI

```sh
gemini extensions install https://github.com/Intelligent-Tyms/tyms-mcp
```

This installs the unified server from `gemini-extension.json`. OAuth is auto-discovered on first use.

### Other MCP clients

Any client that speaks Streamable HTTP MCP can connect: paste the endpoint URL and complete the Tyms OAuth sign-in when prompted. See [llms-install.md](llms-install.md) for agent-readable install steps.

## Authentication

Sign-in is Tyms OAuth (issuer `https://auth.tyms.ai`), discovered automatically by MCP clients via the RFC 9728 protected-resource challenge — no API keys to copy. A free tier is included; credit packs scale usage.

## Legal

- Privacy policy: https://tyms.ai/privacy
- Terms of Service: https://tyms.ai/terms

## Demo queries

Ten tried-and-tested example queries per dataset (what to ask, which tool serves it, what good output looks like) live in [`demos/`](demos/).

## Registry metadata

`server.json` holds the official MCP Registry draft (`ai.tyms/*` namespace) for the single listing — **`ai.tyms/africa-business-intelligence`**, "Africa Business Intelligence by Tyms" (owner decision 2026-11-26: one listing only, unified surface `/mcp/mi`). This repo is a rendered copy — see [MAINTAINING.md](MAINTAINING.md) before editing.

## License

[MIT](LICENSE)
