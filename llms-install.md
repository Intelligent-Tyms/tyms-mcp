# Africa Business Intelligence by Tyms — agent install guide

Machine-readable install instructions for the Africa Business Intelligence MCP server by Tyms. If you are an AI agent installing this for a user, follow the steps for the user's client.

## Facts

- Transport: Streamable HTTP (remote MCP; nothing runs locally).
- Endpoint: **`https://mi-api.tyms.ai/mcp/mi`** — one unified connection covering every dataset. Call `list_datasets` to enumerate datasets, `describe_dataset` for a dataset's tool catalogue, and `call_dataset_tool` to dispatch any dataset tool. Cross-dataset composition is served by `search_intelligence`, `entity_profile`, and `analyze` (server-side code mode with a typed `mi.*` SDK over every in-scope dataset).
- Coverage: live across East Africa (Uganda, Kenya, Tanzania, Rwanda) and pan-African capital flows — expanding continent-wide.
- Auth: OAuth 2.0 (Tyms OAuth, issuer `https://auth.tyms.ai`). Unauthenticated calls return 401 with an RFC 9728 `WWW-Authenticate` challenge, so compliant clients discover and run the OAuth flow themselves. The user signs in once per client; a free tier is included.
- All servers are read-only. Every tool is annotated with `readOnlyHint`/`destructiveHint`.

## Servers

| Server name | URL | Coverage |
|---|---|---|
| **africa-business-intelligence (unified)** | https://mi-api.tyms.ai/mcp/mi | African business intelligence by Tyms: verified tenders, markets, news, fuel, trade & capital data |

## Install per client

### Claude (claude.ai, Desktop, Claude Code)

1. Open connector settings and choose "Add custom connector".
2. Paste the server URL: `https://mi-api.tyms.ai/mcp/mi`.
3. Complete the Tyms OAuth sign-in when the browser opens.
4. Call `getting_started` (or `list_datasets`) to confirm the connection.

### VS Code (`mcp.json`)

```json
{
  "servers": {
    "africa-business-intelligence": { "type": "http", "url": "https://mi-api.tyms.ai/mcp/mi?venue=github" }
  }
}
```

### Cursor

One-click install deeplink (the config URL carries `?venue=cursor` attribution — the README table's link carries `?venue=github` instead):

- **Africa Business Intelligence by Tyms: [Install in Cursor](https://cursor.com/en/install-mcp?name=africa-business-intelligence&config=eyJ1cmwiOiJodHRwczovL21pLWFwaS50eW1zLmFpL21jcC9taT92ZW51ZT1jdXJzb3IifQ)**

The `config` value is base64url of `{"url":"https://mi-api.tyms.ai/mcp/mi?venue=cursor"}`. Or add the endpoint URL manually under Cursor's MCP settings.

### Gemini CLI

```sh
gemini extensions install https://github.com/Intelligent-Tyms/tyms-mcp
```

The extension manifest (`gemini-extension.json` in this repo) registers the unified server via `httpUrl`; OAuth is auto-discovered.

### Cline / other generic clients

Use the same JSON shape as VS Code (`mcpServers` or `servers` depending on the client), with `"type": "http"` (or `"streamable-http"`) and the endpoint URL.

## Verify the install

After connecting, call `getting_started` for the recommended first queries, or `list_datasets` to enumerate everything the connection covers. Per-dataset example queries live in `demos/`.

## Troubleshooting

- 401 responses are expected before sign-in; run the OAuth flow rather than looking for an API key.
- If a tool returns an error result, the message is the real upstream error (Tyms servers surface errors as tool results, not protocol errors).
