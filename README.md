# DJs Andorra public MCP server

[DJs Andorra](https://www.djs.ad) is the agenda of electronic music parties in Andorra: what's on tonight, this weekend and later, with DJs and venues. The site is written in Catalan.

This repository is the public specification and [MCP Registry](https://registry.modelcontextprotocol.io) metadata for the **read-only, no sign-in** MCP server at:

**https://www.djs.ad/mcp**

Registry name: `io.github.djs-andorra/djs-andorra` (version 1.1.0). Transport: Streamable HTTP.

The product source that serves the endpoint stays private. This repo is the inspectable source for the public protocol, tool schemas and registry listing.

## Add it to your AI app

No account and no key. The server address is `https://www.djs.ad/mcp`. The same steps, in Catalan, Spanish, English and French, are on [www.djs.ad/mcp](https://www.djs.ad/mcp).

**Cursor:** [Add to Cursor](https://cursor.com/install-mcp?name=djs-andorra&config=eyJ1cmwiOiJodHRwczovL3d3dy5kanMuYWQvbWNwIn0%3D) (one click).

**VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=djs-andorra&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.djs.ad%2Fmcp%22%7D) (one click), or from a terminal:

```sh
code --add-mcp '{"name":"djs-andorra","type":"http","url":"https://www.djs.ad/mcp"}'
```

**Claude** (claude.ai, Claude Desktop and the mobile apps share connectors):

1. Open [Customize › Connectors](https://claude.ai/customize/connectors).
2. Click **+ Add**, then **Add custom connector**.
3. Name: `DJs Andorra`. URL: `https://www.djs.ad/mcp`. Save.
4. In a chat, turn DJs Andorra on from the **+** button, under Connectors.

On Team and Enterprise plans an owner adds the connector once in Organization settings › Connectors.

**ChatGPT** (web):

1. Open [Plugins](https://chatgpt.com/plugins), click **+**, then **Add custom MCP server**.
2. Name: `DJs Andorra`. Server URL: `https://www.djs.ad/mcp`.
3. Authentication: **No authentication**. Accept the warning and create it, then install it.
4. In a chat, type `@` and pick DJs Andorra.

**Claude Code:**

```sh
claude mcp add --transport http djs-andorra https://www.djs.ad/mcp
```

**Any other MCP client** that speaks Streamable HTTP takes the same URL. The usual `mcp.json` entry:

```json
{ "mcpServers": { "djs-andorra": { "type": "http", "url": "https://www.djs.ad/mcp" } } }
```

Or send MCP JSON-RPC directly:

```sh
curl -s -X POST https://www.djs.ad/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Example questions, with real answers

Asked on **3 December 2026** (Thursday, just after midnight in Andorra). The server answers in Catalan; the assistant replies in the asker's language. Answers are trimmed; the full ones link every party. Party facts: DJs Andorra (djs.ad), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Flyers and photos belong to their owners.

**Català:** *Què hi ha aquest cap de setmana a Andorra?* → `this_weekend`

> Festes aquest cap de setmana a Andorra (2026-12-04 a 2026-12-06):
> - [Divendres, 4 de desembre del 2026, 16:00 · ERIC VËLYCË - PATRICIA MANTOVANI · l'Abarset, Soldeu – El Tarter](https://www.djs.ad/festes/eric-velyce-patricia-mantovani-2026-12-04)
> - [Divendres, 4 de desembre del 2026, 23:00 · Bilbord: opening night · Bilbord, Pas de la Casa](https://www.djs.ad/festes/bilbord-opening-night-2026-12-04)
> - [Dissabte, 5 de desembre del 2026, 16:00 · ANTS - Sidney Charles - Joëlla Jackson - Rendher · l'Abarset, Soldeu – El Tarter](https://www.djs.ad/festes/ants-sidney-charles-joella-jackson-rendher-2026-12-05)
> - … 7 festes en total.

**Español:** *¿Dónde pincha Astor Levinstein estos días?* → `search_parties` with `dj: "Astor Levinstein"`

> Properes festes a Andorra:
> - [Dijous, 3 de desembre del 2026, 23:00 · Un-Check: tornen els dijous de Fat Albert's · Fat Albert's, Soldeu](https://www.djs.ad/festes/un-check-tornen-els-dijous-de-fat-alberts-2026-12-03)
> - [Dissabte, 5 de desembre del 2026, 23:00 · Un-Check: obertura dels dissabtes amb Pepita Roxx · Fat Albert's, Soldeu](https://www.djs.ad/festes/un-check-obertura-dels-dissabtes-amb-pepita-roxx-2026-12-05)
> - … 3 festes en total.

**English:** *Any parties in Soldeu this weekend?* → `this_weekend` with `town: "Soldeu"`

> Festes aquest cap de setmana a Andorra (2026-12-04 a 2026-12-06):
> - [Dissabte, 5 de desembre del 2026, 22:00 · L'AFTER · l'Abarset, Soldeu – El Tarter](https://www.djs.ad/festes/lafter-2026-12-05)
> - [Dissabte, 5 de desembre del 2026, 23:00 · Un-Check: obertura dels dissabtes amb Pepita Roxx · Fat Albert's, Soldeu · DJs: Astor Levinstein, Cherman, Ivu Sarachu, Pepita Roxx](https://www.djs.ad/festes/un-check-obertura-dels-dissabtes-amb-pepita-roxx-2026-12-05)
> - … 4 festes en total.

**Français :** *Quelles soirées à Pas de la Casa ?* → `search_parties` with `town: "Pas de la Casa"`

> Properes festes a Andorra:
> - [Divendres, 4 de desembre del 2026, 23:00 · Bilbord: opening night · Bilbord, Pas de la Casa](https://www.djs.ad/festes/bilbord-opening-night-2026-12-04)

Since version 1.1.0, links in answers end in `?ref=mcp` and answers that found parties end with one line pointing to the full agenda (see [SPEC.md](SPEC.md#responses)).

## Tools

All four tools are read-only:

| Tool | What it answers |
| --- | --- |
| `whats_on_tonight` | Tonight's parties in Andorra (nights run in Andorra time, until 06:00) |
| `this_weekend` | Friday to Sunday; Monday to Thursday it means the next weekend |
| `search_parties` | Coming parties by night range, town, DJ, venue or free text |
| `get_party` | One party by id or a `djs.ad/festes/` link |

Full input schemas, response shape and date rules are in [SPEC.md](SPEC.md).

## Links

- Site: [www.djs.ad](https://www.djs.ad)
- Official MCP Registry: search [`io.github.djs-andorra/djs-andorra`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.djs-andorra/djs-andorra)
- How people and machines find DJs Andorra: [www.djs.ad/llms.txt](https://www.djs.ad/llms.txt)

<!--
  mcptry live status badge: add the official badge here after the new registry
  name is listed and the listing is claimed at
  https://mcptry.com/claim/io.github.djs-andorra/djs-andorra
  (sign in with GitHub as djs-andorra). Claimed listings get a README badge
  with live status and score.
-->

**mcptry status badge:** not added yet. After the official registry lists `io.github.djs-andorra/djs-andorra` and mcptry picks it up, claim the listing as `djs-andorra`, then drop the official live status badge on this line.

## Licence

- This repository (specification and registry metadata) is [MIT](LICENSE), Copyright (c) 2026 ZYLR LLC / DJs Andorra.
- Public party facts returned by the server (what, when, where, who plays) are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "DJs Andorra (djs.ad)" and link the party's page. Flyers and photos belong to their owners.
