---
name: swap-status
description: Check whether a THORChain swap went through, from the hash of the deposit the user sent. Use for "did my swap arrive", "where is my swap", a pending or streaming swap, or a refund.
---

# Track a THORChain swap

Use the `thorchain` MCP server.

## Steps

1. Ask for the hash of the deposit: the transaction the user sent to THORChain, not the one they expect to receive. A `0x` prefix is fine.
2. Call `get_swap_status` with that hash. Start here every time.
3. Only when the user wants stage-level detail, call `get_tx_status` (every processing stage, planned and sent outbounds) or `get_tx` (the observed transaction: chain, addresses, coins, memo, heights).

## Reading the status

| Status | What to tell the user |
| --- | --- |
| `not_found` | THORChain has not observed the deposit yet. It may still be confirming on the source chain; check the hash and try again later. |
| `pending` | Observed, not yet swapped. Give the estimated wait. |
| `streaming` | Being swapped in parts. Give the progress and the estimated wait. |
| `sent` | The outbound was sent. If `refund` is true, part of it was refunded: say so. |
| `refunded` | The swap was not made and the funds were sent back. Give the refund reason. |
| `completed` | Done. |

Use the one-line summary the tool returns, and divide amounts by 1e8.

## Don't

- Don't call a swap lost because it is `not_found` or slow; report the status and the estimated wait.
- Don't ask the user to send funds again while a swap is pending or streaming.
