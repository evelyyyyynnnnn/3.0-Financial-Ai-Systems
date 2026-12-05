# Results — Contagion Observatory

This file is the only source for the numbers quoted elsewhere in this
repository; if a figure is not here with a run date, it is not cited.

| File | Data | Reportable |
|---|---|---|
| [`latest-real.json`](latest-real.json) | real daily value-weighted returns of the Fama-French 10 industry portfolios | **yes** |
| [`latest.json`](latest.json) | labelled synthetic data (`is_synthetic: true`), for tests | no |

## Measured result

Run `2026-09-07T00:11:33+00:00` · 10 assets (10 equity industry portfolios, 0 crypto) ·
756 trading days, 2023-07-27 to 2026-07-31 · 76 stress days (0.1005 of days) ·
90 candidate pairs

| Unlinked pairs (mean of 60) | Tail lift | Tail dependence |
|---|---:|---:|
| raw returns | 3.167 | 0.317 |
| after removing the common factor | 1.807 | 0.181 |

## What this does *not* establish

- **Edge recovery.** `recovery_reported` is `false`: the real transmission graph is unknown -- that is the question, not the answer -- so edge-recovery precision has no denominator.
- **Crypto contagion.** This run contains no crypto assets.
