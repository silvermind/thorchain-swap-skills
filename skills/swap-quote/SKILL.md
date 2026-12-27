---
name: swap-quote
description: Price a THORChain swap without executing it. Use when the user asks how much of one asset they would get for another, what a swap costs in fees or slippage, or wants a limit-order quote.
---

# Quote a THORChain swap

Use the `thorchain` MCP server. This skill only prices a swap; to build one the user can sign, use the `swap-prepare` skill.

## Steps

1. Resolve both assets to THORChain identifiers of the form `CHAIN.SYMBOL` (`BTC.BTC`, `ETH.ETH`, `THOR.RUNE`). Tokens carry a contract suffix. If you are not sure of an identifier, find it with `list_pools`; never guess one.
2. Convert the amount to base units: every amount is an integer scaled by 1e8, whatever the asset's native decimals. 0.5 BTC is `50000000`; 100 RUNE is `10000000000`.
3. Call `quote_swap` with `from_asset`, `to_asset` and `amount`. Pass `destination` only if the user gave one.
4. For "swap when the price reaches X", call `quote_limit` instead, with `target_out` as the minimum output in base units.

## Reporting

- Divide every returned amount by 1e8 before showing it, and name the asset.
- Give the expected output, the fees, the slippage and the estimated time, as the tool returned them.
- Say that it is a quote at this moment: pool depths move, and the amount received can differ.
- The quote contains a memo. Do not hand it to the user as an instruction to send funds; `prepare_swap` builds the instruction, with a minimum received and an expiry.

## Don't

- Don't compute an output yourself from pool depths when `quote_swap` can answer.
- Don't add an `affiliate` or `affiliate_bps` unless the user asked for one.
