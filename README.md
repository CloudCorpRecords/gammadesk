# gammadesk

Crypto options research desk: tested beliefs, gamma regime, expiry records and a strategy journal. gammadesk is a local forwarding client for the hosted MCP service at mcp.indiciadesk.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`hypothesis_ledger`** — Search INDICIA DESK's public registry of BTC/ETH market beliefs tested on its own data, including the rejected ones.
- **`market_state`** — Current dealer gamma regime (positive = hedging dampens moves, negative = amplifies), zero-gamma flip, call/put walls, DVOL and its 1-year rank, implied-minus-realized volatility, IV term structure and the INDICIA Fear & Greed index, with how long the regime has lasted in our daily archive. Required: `asset`.
- **`expiry_record`** — How often BTC/ETH Deribit options settled at max pain, inside the market-maker breakeven corridor, and whether OI walls held, over hundreds of expiries — plus the most recent settled expiries (Deribit and Bybit max pain side by side) and the current max pain of upcoming expiries. Required: `asset`.
- **`decision_journal`** — INDICIA DESK's decision journal: options strategies tracked at real Deribit bid/ask prices (paper account), with every closed trade, wins and losses.
- **`about_indicia`** — What INDICIA DESK is, what each tool returns, data freshness, what is deliberately not available here, and plans.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/gammadesk mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "gammadesk": {
      "command": "npx",
      "args": ["-y", "@reneturcios/gammadesk", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/gammadesk
docker run --rm ghcr.io/cloudcorprecords/gammadesk hypothesis_ledger '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
gammadesk hypothesis_ledger '{}'
gammadesk market_state '{"asset":"BTC"}'
gammadesk --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.indiciadesk.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so gammadesk sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `gammadesk error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
