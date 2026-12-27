# thorchain-claude-plugin

**Unofficial draft.** A sample Claude plugin bundle for the THORChain MCP server, written as a proposal for the THORChain developers. It is not published by, endorsed by or affiliated with THORChain. If the THORChain team takes it over, it would move to a repository they own.

The MCP server gives Claude the tools; this bundle adds the skills that teach Claude how to use them well: which tool answers which question, how amounts are written, and what to check before a user signs a swap.

## What is in it

| Path | What it is |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.mcp.json` | Connects Claude to the THORChain MCP server |
| `skills/swap-quote` | Price a swap or a limit order, without executing it |
| `skills/swap-prepare` | Build a swap for the user to sign: deposit address, memo, minimum received, expiry |
| `skills/swap-status` | Follow a swap from the hash of the deposit |
| `skills/pool-and-network-overview` | Pools, prices, volume, halted chains, fees, THORNames |

## What it runs, sends and fetches

- **Runs:** nothing. There are no scripts, hooks, binaries or background processes; the bundle is Markdown and two JSON files.
- **Connects to:** one remote MCP server, `https://mcp.thorchain.org/mcp`, over HTTPS. It needs no API key and no account. Source: https://gitlab.com/thorchain/thorchain-mcp
- **Sends:** the arguments of the tool calls Claude makes to that server: asset identifiers, amounts, transaction hashes, THORNames, and, when you prepare a swap, the destination address you gave.
- **Fetches:** the server's answers (quotes, pool and network data, swap status, swap instructions).
- **Never:** holds keys, signs or broadcasts a transaction, or moves funds. A prepared swap is an instruction for your own wallet; you sign it yourself.

## Install

In Claude Code:

```
/plugin install thorchain-claude-plugin --marketplace silvermind/thorchain-claude-plugin
```

Then ask, for example: "How much ETH would I get for 0.5 BTC on THORChain?" or "Did my swap go through? The deposit hash is …".

## Good to know

- Amounts on THORChain are integers scaled by 1e8 (`50000000` = 0.5). The skills convert in both directions.
- Quotes and swap instructions expire. Check the destination address, the memo and the minimum received in your wallet before you sign.
- This is not financial advice, and it comes without warranty (see `LICENSE`).

## License

MIT
