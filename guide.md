The Spartan API serves the same DLA procurement data as the Spartan app: NSNs and their part numbers, DLA award and price history, demand forecasts, bid price recommendations, open DIBBS solicitations, no-bid solicitations and CAGE companies. It is a read-only JSON API over HTTPS.

## Getting started

1. **Get an API key.** Sign in to [Spartan](https://data.spartansystems.us), open **Settings → API Keys** and create a key. Keys are available on paid plans. The key is shown once, so copy it somewhere safe.
2. **Send it in the `X-Api-Key` header** on every request.
3. **Make a call:**

```bash
curl -H "X-Api-Key: sk_live_..." \
  "{{API_URL}}/api/v1/search?q=o%20ring&pageSize=5"
```

Every endpoint is a `GET` except the batch lookup (`POST /api/v1/nsn/batch`), and all of them return JSON with camelCase field names. Dates are ISO 8601 (`2026-05-14`), and fields DLA leaves blank are `null`.

## Authentication

Every request needs your key in the `X-Api-Key` header. Keep it server-side: anyone holding it can spend your quota. If a key leaks, revoke or regenerate it under **Settings → API Keys**; the old key stops working at once.

A key works only while your company's subscription is active.

The MCP server below also takes the key as `Authorization: Bearer`. The `/api/v1` endpoints take only `X-Api-Key`.

## Use it from an AI assistant (MCP)

The API is also an [MCP](https://modelcontextprotocol.io) server, so an AI assistant such as Claude, Cursor or GitHub Copilot can look up NSNs, awards and solicitations for you while you work. It takes the same API key.

- **Server URL:** `{{API_URL}}/mcp` (Streamable HTTP)
- **Key:** send it as `Authorization: Bearer sk_live_...`. `X-Api-Key` works too.

### Claude Code

```bash
claude mcp add --transport http spartan {{API_URL}}/mcp \
  --header "Authorization: Bearer sk_live_..."
```

Add `--scope user` to have it in every project. To share it through a repository's `.mcp.json` without committing the key, read the key from an environment variable:

```json
{
  "mcpServers": {
    "spartan": {
      "type": "http",
      "url": "{{API_URL}}/mcp",
      "headers": { "Authorization": "Bearer ${SPARTAN_API_KEY}" }
    }
  }
}
```

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors** and add a custom connector. Enter the server URL, choose **API key** as the sign-in method and **Authorization: Bearer** under **Send as**, and paste your key. On Team and Enterprise plans an owner adds the connector once, and everyone who connects to it uses that key and its quota.

### Cursor

In `~/.cursor/mcp.json`, which keeps the key out of your projects. A project's `.cursor/mcp.json` works too, but don't commit it with the key in it.

```json
{
  "mcpServers": {
    "spartan": {
      "url": "{{API_URL}}/mcp",
      "headers": { "Authorization": "Bearer sk_live_..." }
    }
  }
}
```

### VS Code (GitHub Copilot)

Use the same `.mcp.json` as for Claude Code above, in the workspace root, or put the `spartan` entry in `~/.copilot/mcp-config.json` for every workspace. `${SPARTAN_API_KEY}` reads the environment variable. Older versions of VS Code read `.vscode/mcp.json` instead, whose top-level key is `servers` rather than `mcpServers`.

### Tools

| Tool | What it does |
|---|---|
| `search_nsns` | Finds NSNs by item name, NIIN, part number, FSC, CAGE code or manufacturer |
| `get_nsn` | One item's record: codes, part numbers, listed sources, competition and stock |
| `list_nsn_awards` | An item's DLA awards, newest first |
| `list_solicitations` | DIBBS RFQ lines, open ones unless asked otherwise |
| `list_no_bid_solicitations` | Solicitations DLA received no bids on |
| `get_company` | The company behind a CAGE code |

Each tool runs one of the endpoints in this reference and only reads. A tool call costs 1 unit, like the request it stands for, and counts against the same per-minute and monthly limits. Connecting and listing the tools cost no units, but every request to the server, tool call or not, also counts toward a separate per-minute limit of the same size, answered with `429` and `Retry-After` when spent. Results are trimmed for an assistant: pages of at most 25 rows (50 awards), and the long lists in an NSN's record are cut to 10 (DLA management records to 3), each with the full count. When a limit is spent, the tool answers with an error that says when to try again.

A missing or invalid key gets `401`, and a key without an active subscription `403`, as on the rest of the API. Most assistants then show the server as failed or needing sign-in.

## Rate limits and quota

Limits are per company. All of your company's keys share them.

| Limit | Default |
|---|---|
| Requests per minute | 60 |
| Units per calendar month (UTC) | 10,000 |

Each request costs 1 unit, except a batch lookup, which costs 1 unit per item it sends, whatever each item's status. Every request the API answers counts, including ones that return `400` or `404`. Refused requests (`401`, `403`, `429`, `503`) don't, so a batch your month's remaining units can't cover costs nothing. A batch counts as one request toward the per-minute limit. Units a key used still count after you revoke it. Need higher limits? Contact us.

A company can have 10 active keys. Revoked keys don't count toward them.

Responses to accepted requests carry your company's remaining allowance (the `X-RateLimit-*` headers only when it has a per-minute limit, the `X-Usage-*` headers only when it has a monthly quota):

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` / `X-RateLimit-Remaining` | Requests allowed this minute, and how many are left |
| `X-RateLimit-Reset` | When the minute window resets (Unix seconds) |
| `X-Usage-Limit` / `X-Usage-Remaining` | Units allowed this month, and how many are left |
| `X-Usage-Reset` | When the month resets (Unix seconds) |

Over either limit you get `429 Too Many Requests`. A per-minute `429` also has a `Retry-After` header in seconds.

## Errors

Key, subscription and limit errors (`401`, `403`, `429`, `503`) and the API's own parameter checks (`400`, e.g. an unknown set-aside code) return `{"message": "..."}`, with a `code` on some. A parameter of the wrong type (`page=abc`) and a `404` return a standard [problem details](https://www.rfc-editor.org/rfc/rfc9457) body (`title`, `status`, and for invalid parameters `errors`, keyed by parameter). Branch on the status code, not the body.

| Status | Meaning |
|---|---|
| `400` | A parameter is missing or malformed. |
| `401` | The key is missing, invalid or revoked. |
| `403` | The key's company has no active subscription (`"code": "subscription_required"`). |
| `404` | Nothing matches, e.g. an unknown NIIN or CAGE code. |
| `429` | Rate limit or monthly quota spent. See the headers above. |
| `503` | We couldn't confirm your subscription just then. Retry after a moment. |

## Paging

List endpoints take `page` (from 1) and `pageSize`, and return one page with `totalCount`, `page` and `pageSize`. The rows are in `items`, except search, which calls them `results`. A page past the end comes back empty, so you can page until a response has no rows.

An NSN's record (`GET /api/v1/nsn/{niin}`) doesn't include its awards or solicitations: page through awards with `GET /api/v1/nsn/{niin}/awards`, and find solicitations with `GET /api/v1/solicitations?nsn=` and its 13-digit NSN.

## Batch lookups

`POST /api/v1/nsn/batch` looks up 1 to 25 items in one call. Each item has either an `nsn` (an NSN or NIIN) or a `partNumber`, optionally with the `cage` that makes it. Part numbers match on their letters and digits, so `MS 29513-2` finds `MS29513-2`.

```bash
curl -X POST -H "X-Api-Key: sk_live_..." -H "Content-Type: application/json" \
  -d '{"items": [{"nsn": "5310-00-088-5315"}, {"partNumber": "W3519-038", "cage": "92830"}]}' \
  "{{API_URL}}/api/v1/nsn/batch"
```

The response has one result per item, in the order sent. Each result echoes the item as `query` and has a `status`: `found`, `not_found`, or `invalid` with a `message` saying why. Its `matches` are NSN records in the same shape as `GET /api/v1/nsn/{niin}`. A part number returns at most 10 matches, and `matchCount` says how many NSNs it matched in all. A batch returns at most 50 NSN records in all, keeping one for each item, so a part number late in a large batch can get fewer matches, with a `message` saying so; send it on its own to get up to 10.

## Identifiers

- **NIIN**: 9 digits, e.g. `012345678`. **NSN**: 13 digits, the 4-digit FSC followed by the NIIN, e.g. `5330-01-234-5678`. Endpoints take either, with or without dashes, and return them without dashes. The one exception is the `nsn` filter on `GET /api/v1/solicitations`, which needs the full 13-digit NSN.
- **CAGE code**: 5 characters, e.g. `1CAY9`.

## How fresh the data is

| Data | Updated |
|---|---|
| DIBBS solicitations | Every 4 hours |
| No-bid solicitations | Daily, 06:00 Pacific |
| Awards, stock, forecasts and other DLA FOIA files | Nightly, as DLA publishes them. DLA's award files run months behind, so the last year of awards is still filling in. |
| DIBBS awards, which bid recommendations count beside DLA's files | Nightly |
| Search results | Rebuilt nightly |

## Versioning

Everything here is under `/api/v1`. Within v1 we only add things: new endpoints, new optional parameters and new response fields. Write your client to ignore fields it doesn't know. Removing or renaming a field, or changing what one means, would come as `/api/v2`, with v1 kept running while you move over.

Two exceptions:

- On 2026-10-19, before any customer had used v1, every endpoint moved to the response shapes documented here (awards became paged; the NSN record, solicitations, no-bid solicitations and companies got their own trimmed models with ISO dates).
- On 2026-12-18 two values were corrected, with the field names kept. `approvedSources` and `approvedSourceCount` had included every CAGE code with a part number on the item. They now hold only active companies whose own part number identifies it. `standing_price` had covered any run of awards at one price. It now means orders under a long-term contract.
