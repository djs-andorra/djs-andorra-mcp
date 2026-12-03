# DJs Andorra public MCP specification

Version **1.1.0**. This document describes only the public, unauthenticated MCP server. It was written from a live `initialize` / `tools/list` of the endpoint and from public pages on [www.djs.ad](https://www.djs.ad).

## Endpoint

| | |
| --- | --- |
| URL | `https://www.djs.ad/mcp` |
| Transport | `streamable-http` (MCP Streamable HTTP over HTTPS) |
| Authentication | None. Do not send an API key. |
| Registry name | `io.github.djs-andorra/djs-andorra` |
| Title | DJs Andorra |
| Website | https://www.djs.ad |
| Icon | https://www.djs.ad/icons/icon-512.png (512×512 PNG) |

The server speaks JSON-RPC 2.0. A negotiated example is MCP protocol version `2025-06-18`. `tools/list` does not change mid-session (`listChanged: false`).

On `initialize`, the server identifies itself as:

```json
{
  "name": "djs-andorra",
  "title": "DJs Andorra",
  "version": "1.1.0",
  "websiteUrl": "https://www.djs.ad"
}
```

and returns these instructions:

> DJs Andorra (djs.ad) is the agenda of electronic music parties in Andorra. Use these tools to answer what is on tonight, this weekend or on a given night, by town, DJ or venue. Nights run in Andorra time and anything before 06:00 belongs to the night before. Always link the party's djs.ad page when you mention one. Answers are in Catalan; translate them for the user if needed. Party facts are CC BY 4.0, credit "DJs Andorra (djs.ad)". Privacy: https://www.djs.ad/privacitat. Contact: info@djs.ad.

## Tools

Every tool is annotated `readOnlyHint: true`, `openWorldHint: false`, `idempotentHint: true`. Additional properties are rejected.

### `whats_on_tonight`

**Title:** Tonight's parties in Andorra

Parties in Andorra tonight (the current night in Andorra time), with venue, DJs and each party's djs.ad link.

```json
{
  "type": "object",
  "properties": {
    "town": {
      "type": "string",
      "description": "Town or parish, for example \"Canillo\", \"Soldeu\" or \"Pas de la Casa\". Accents and case are ignored."
    },
    "dj": {
      "type": "string",
      "description": "A DJ's name or djs.ad slug."
    },
    "venue": {
      "type": "string",
      "description": "A venue's name."
    }
  },
  "additionalProperties": false
}
```

### `this_weekend`

**Title:** Parties this weekend in Andorra

Parties from Friday to Sunday: this weekend, or the next one when asked from Monday to Thursday.

```json
{
  "type": "object",
  "properties": {
    "town": {
      "type": "string",
      "description": "Town or parish, for example \"Canillo\", \"Soldeu\" or \"Pas de la Casa\". Accents and case are ignored."
    },
    "dj": {
      "type": "string",
      "description": "A DJ's name or djs.ad slug."
    },
    "venue": {
      "type": "string",
      "description": "A venue's name."
    }
  },
  "additionalProperties": false
}
```

### `search_parties`

**Title:** Search coming parties in Andorra

Coming parties in Andorra, filtered by night range, town, DJ, venue or free text. Soonest first.

```json
{
  "type": "object",
  "properties": {
    "from": {
      "type": "string",
      "description": "First night to include, YYYY-MM-DD (Andorra nights)."
    },
    "to": {
      "type": "string",
      "description": "Last night to include, YYYY-MM-DD."
    },
    "town": {
      "type": "string",
      "description": "Town or parish, for example \"Canillo\", \"Soldeu\" or \"Pas de la Casa\". Accents and case are ignored."
    },
    "dj": {
      "type": "string",
      "description": "A DJ's name or djs.ad slug."
    },
    "venue": {
      "type": "string",
      "description": "A venue's name."
    },
    "q": {
      "type": "string",
      "description": "Free text matched against party name, venue, town and DJs."
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 50,
      "description": "At most this many (default 20)."
    }
  },
  "additionalProperties": false
}
```

### `get_party`

**Title:** One party

Full details of one party by its id (from another tool), or its djs.ad/festes/<name-and-night> link.

```json
{
  "type": "object",
  "properties": {
    "id": {
      "type": "string",
      "description": "The party id, or its djs.ad page link."
    }
  },
  "required": ["id"],
  "additionalProperties": false
}
```

## Responses

Successful `tools/call` results include:

- `content`: a list with one `{ "type": "text", "text": "..." }` item. The text is a Catalan list of matching parties (translate it for the user if needed). Each party includes its night and time, name, venue and town, and the party page (`https://www.djs.ad/festes/<slug>?ref=mcp`). When a list tool found parties, the list is followed by one line pointing to the full agenda: `Tota l'agenda de festes d'Andorra, cada setmana: https://www.djs.ad/?ref=mcp`. Empty answers leave it out. List tools end with `Font: DJs Andorra (https://www.djs.ad), CC BY 4.0.` `get_party` also includes the party's description and a tickets or source link when known.
- `structuredContent`: machine-readable records plus the licence.

List tools (`whats_on_tonight`, `this_weekend`, `search_parties`) use:

```json
{
  "count": 1,
  "parties": [{ "id": "…", "url": "https://www.djs.ad/festes/<slug>?ref=mcp", "…": "…" }],
  "more": "https://www.djs.ad/?ref=mcp",
  "license": {
    "name": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/",
    "attribution": "DJs Andorra (djs.ad)",
    "note": "Party facts may be reused with credit and a link. Flyers and photos belong to their owners."
  }
}
```

`more` is present only when `count` is above 0. `get_party` uses `{ "party": { ... }, "license": { ... } }` with the same licence object.

Each public party object includes: `id`, `url`, `name`, `startDate`, `endDate`, `night`, `description`, `image`, `shareImage`, `location` (`name`, `town`, `address`, `url`, `map`) and `performers`. These are the same public fields as the keyless REST read tier at `https://www.djs.ad/api/v1`, except that `url` carries `?ref=mcp`.

## Usage counting

Since 1.1.0 the server keeps anonymous counts, per day in Andorra time, so DJs Andorra can see whether assistants use it:

- each `tools/call`: the tool name, the calling app's name (the `clientInfo.name` sent on `initialize`, or the first product name of the `User-Agent`), how many parties came back and how long the answer took;
- each `initialize`: the app's name;
- each page visit from a link with `ref=mcp`: whether it looks like a browser or a fetcher.

Nothing about a person is stored: no IP address, no question text or arguments, no account. Counts are summed per day and app, never kept as single requests. Privacy policy: [www.djs.ad/privacitat](https://www.djs.ad/privacitat).

## Dates, licence and further docs

- Dates and times are in Andorra local time (`Europe/Andorra`). A set that starts after midnight and before 06:00 belongs to the night before. `night` is a `YYYY-MM-DD` Andorra night, not necessarily the UTC calendar date of `startDate`.
- Reuse party facts under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "DJs Andorra (djs.ad)" and link the party's page. Flyers and photos belong to their owners.
- A public JSON API (OpenAPI 3.1) is documented at [https://www.djs.ad/api/v1/openapi.json](https://www.djs.ad/api/v1/openapi.json). How people and machines find the site: [https://www.djs.ad/llms.txt](https://www.djs.ad/llms.txt). Privacy: [https://www.djs.ad/privacitat](https://www.djs.ad/privacitat).

The registry metadata for this server is in [`server.json`](server.json).
