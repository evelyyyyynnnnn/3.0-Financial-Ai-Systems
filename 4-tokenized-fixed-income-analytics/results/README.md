# Results — Tokenized Fixed-Income Analytics

This file is the only source for the numbers quoted elsewhere in this
repository; if a figure is not here with a run date, it is not cited.

| File | Data | Reportable |
|---|---|---|
| [`latest-real.json`](latest-real.json) | Ethereum mainnet ERC-20 transfer logs, read through Etherscan's log index (retrieval times in `data/MANIFEST.json`) | **yes** |
| [`latest.json`](latest.json) | labelled synthetic data, for tests | no |

## Measured result

Run `2026-09-14T01:04:05+00:00` · 2 tokenized fund tokens · 90 days requested,
blocks 25,324,229–25,972,229 · every requested block retrieved (`window_is_incomplete: false`) ·
times taken from each log's own block timestamp

| Token | Transfers | Holders seen in window | Top-5 share | HHI | Gini | Median gap between transfers (h) |
|---|---:|---:|---:|---:|---:|---:|
| USDY | 6,189 | 413 | 0.821 | 0.201 | 0.979 | 0.017 |
| OUSG | 146 | 11 | 0.985 | 0.347 | 0.753 | 3.19 |

## What this does *not* establish

- **Price-based liquidity.** `price_metrics_reported` is `false`. A transfer
  event carries a value and two addresses and no price, so Amihud illiquidity
  and the Roll spread cannot be computed from it.
- **The full holder register.** Balances are the net of transfers seen in the
  90-day window. The window does not reach each token's first block, so holders
  who did not transact in it are missing.
