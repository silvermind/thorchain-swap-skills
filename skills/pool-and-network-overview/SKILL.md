---
name: pool-and-network-overview
description: Read THORChain liquidity pools and network status. Use for an asset's price in RUNE or USD, pool depth, comparing or ranking pools, swap counts and fees, halted chains, inbound addresses and gas rates, outbound fees, or a THORName lookup.
---

# THORChain pools and network status

Use the `thorchain` MCP server. Everything here is read-only.

## Which tool

| Question | Tool |
| --- | --- |
| Which pools exist, what is an asset's identifier, which pools are deepest | `list_pools` (`limit`, `offset`; default 100, at most 1000) |
| Depth, status and price of one pool | `get_pool` with `asset`, e.g. `BTC.BTC` |
| USD price, swap counts, volume and fees of one pool | `get_pool_stats` with `asset` |
| Node counts, bonding and liquidity APY, reserve, pooled RUNE, next churn | `get_network_summary` |
| Is a chain halted, what is its gas rate | `get_inbound_addresses` |
| Are chains in sync | `get_lastblock` |
| What an outbound costs per asset | `get_outbound_fees` |
| Who owns a THORName, which addresses it maps to | `lookup_thorname` with `name` |
| Is the node answering | `ping` |

## Reporting

- All amounts are integers in base units of 1e8. Divide by 1e8 and name the asset: `150000000` is 1.5.
- A pool's price follows from its depths: `balance_rune` divided by `balance_asset` is the price in RUNE. For "how much would I get", use the `swap-quote` skill, which includes fees and slippage.
- For a USD price, `get_pool` gives `asset_tor_price` (divide by 1e8; TOR tracks the US dollar) and `get_pool_stats` gives `assetPriceUSD` (already in dollars). `list_pools` leaves `asset_tor_price` empty, so to put many pools in dollars, get the RUNE price once from one `get_pool` (`asset_tor_price` ÷ 1e8 × `balance_asset` ÷ `balance_rune`; about 0.50 USD on 2026-12-27) and multiply each pool's RUNE depth by it.
- A pool's total depth is twice its RUNE side: `2 × balance_rune ÷ 1e8` RUNE.

## Comparing pools

1. Call `list_pools` with `limit: 1000`; it returns every pool in one page.
2. Sort and filter yourself; the list comes in asset order, not by depth.
3. Keep `available` pools for anything a user could trade. The list also holds `staged` pools, which take no swaps yet; name them only when the user asks about new pools.
4. Call `get_pool` or `get_pool_stats` only for the few pools you report on.

## What the answers leave out

- `get_pool_stats` reads Midgard's pool stats, where `poolAPY` and `volume24h` come back empty. Say that these tools give no APY or 24-hour volume for the pool; don't compute one.
- `swapVolume`, `swapCount`, `totalFees` and the other counters in `get_pool_stats` cover Midgard's default window, the last 14 days. Report them as 14-day figures, never as 24-hour, 30-day or all-time ones. Volumes and fees are in RUNE base units (1e8).
- Pool status is written `available` in `list_pools` and `Available` in `get_pool`; treat them as the same.
- Every answer carries `_metadata`: `source_used` (`thornode` or `midgard`), `canonical` and `fetched_at`. The two sources can differ by a few percent in depth. Give `fetched_at` with the figures, and name the source when the user compares numbers across tools.
- An unknown asset comes back as an error ("pool ... doesn't exist"). Check the identifier with `list_pools` before telling the user that a pool is missing.

## State, not history

- Figures are the state at the time of the call. Say so when the user compares them with another source.
- Say when a pool is not in an available status, or when a chain is halted, before the user plans a swap through it.

## Don't

- Don't report the `savers_*` fields. Savers vaults are inactive, and the fields are zero or empty.
- Don't give an inbound address from `get_inbound_addresses` as a place to send funds. Vault addresses change, and a deposit needs a memo; `prepare_swap` (skill `swap-prepare`) returns both, with an expiry.
