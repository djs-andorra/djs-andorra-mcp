# DJs Andorra public MCP server

[DJs Andorra](https://www.djs.ad) is the agenda of electronic music parties in Andorra: what's on tonight, this weekend and later, with DJs and venues. The site is written in Catalan.

This repository is the public specification and [MCP Registry](https://registry.modelcontextprotocol.io) metadata for the **read-only, no sign-in** MCP server at:

**https://www.djs.ad/mcp**

Registry name: `io.github.djs-andorra/djs-andorra` (version 1.0.0). Transport: Streamable HTTP.

The product source that serves the endpoint stays private. This repo is the inspectable source for the public protocol, tool schemas and registry listing.

## Connect

Claude Code:

```sh
claude mcp add --transport http djs-andorra https://www.djs.ad/mcp
```

Or send MCP JSON-RPC directly:

```sh
curl -s -X POST https://www.djs.ad/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Most MCP clients that support a remote Streamable HTTP server can use the same URL, with no token.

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
