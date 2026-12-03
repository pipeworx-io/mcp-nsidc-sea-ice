# @pipeworx/nsidc-sea-ice

Arctic and Antarctic sea ice extent and area from the NSIDC Sea Ice Index: daily extent, monthly series, record lows with year rank, and the 1981-2010 daily climatology.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2088+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `sea_ice_daily_extent(hemisphere, start_date?, end_date?)` -- daily extent in million km2; default is the latest 7 days.
- `sea_ice_monthly(hemisphere, month | year, start_year?, end_year?)` -- monthly mean extent and area, e.g. the September series 1979 to date.
- `sea_ice_records(hemisphere, month, year?)` -- record low and high for a calendar month, the five lowest years, and the rank of a given year.
- `sea_ice_climatology(hemisphere, date?)` -- median, mean, standard deviation and percentiles for the day, with the observed extent and its anomaly.

## Auth

Keyless.

## Data sources

- NSIDC (National Snow and Ice Data Center), Sea Ice Index -- satellite passive microwave sea ice extent and area, 1978 to the latest day.

Missing values are marked -9999 upstream and are returned as null with `missing: true`, never as numbers (monthly Dec 1987 and Jan 1988 are missing). Before 1987-08-21 observations are every other day. A date outside the archive returns `found: false` with an `empty_reason` (`before_archive_start`, `after_latest_data`, `no_observation_on_date`). Climatology is the 1981-2010 baseline; "rank_lowest 1" means the smallest extent on record for that month.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "nsidc-sea-ice": {
      "url": "https://gateway.pipeworx.io/nsidc-sea-ice/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/nsidc-sea-ice/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/nsidc-sea-ice/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/nsidc-sea-ice/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2088+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/sea_ice_daily_extent \
  -H 'Content-Type: application/json' \
  -d '{"hemisphere":"north"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/sea_ice_daily_extent`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-nsidc-sea-ice` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/nsidc-sea-ice/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "nsidc-sea-ice": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-nsidc-sea-ice"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Nsidc Sea Ice data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
