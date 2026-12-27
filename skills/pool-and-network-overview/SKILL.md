---
name: pool-and-network-overview
description: Read THORChain liquidity pools and network status. Use for an asset's price in RUNE, pool depth, volume, fees and APY, halted chains, inbound addresses and gas rates, outbound fees, or a THORName lookup.
---

# THORChain pools and network status

Use the `thorchain` MCP server. Everything here is read-only.

## Which tool

| Question | Tool |
| --- | --- |
| Which pools exist, what is an asset's identifier | `list_pools` (`limit`, `offset`; default 100, at most 1000) |
| Depth, status and price of one pool | `get_pool` with `asset`, e.g. `BTC.BTC` |
| Volume, fees, APY, history of one pool | `get_pool_stats` with `asset` |
| Node counts, bonding and liquidity APY, reserve, pooled RUNE, next churn | `get_network_summary` |
| Is a chain halted, what is its gas rate | `get_inbound_addresses` |
| Are chains in sync | `get_lastblock` |
| What an outbound costs per asset | `get_outbound_fees` |
| Who owns a THORName, which addresses it maps to | `lookup_thorname` with `name` |
| Is the node answering | `ping` |

## Reporting

- All amounts are integers in base units of 1e8. Divide by 1e8 and name the asset: `150000000` is 1.5.
- A pool's price follows from its depths (RUNE depth divided by asset depth). For "how much would I get", use the `swap-quote` skill, which includes fees and slippage.
- Say when a pool is not in an available status, or when a chain is halted, before the user plans a swap through it.
- Figures are the state at the time of the call. Say so when the user compares them with another source.

## Don't

- Don't give an inbound address from `get_inbound_addresses` as a place to send funds. Vault addresses change, and a deposit needs a memo; `prepare_swap` (skill `swap-prepare`) returns both, with an expiry.
