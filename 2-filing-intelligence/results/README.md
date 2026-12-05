# Results — Filing Intelligence

This file is the only source for the numbers quoted elsewhere in this
repository; if a figure is not here with a run date, it is not cited.

| File | Data | Reportable |
|---|---|---|
| [`latest-real.json`](latest-real.json) | real 10-K filings from SEC EDGAR (URLs, hashes and retrieval times in `data/MANIFEST.json`) | **yes** |
| [`latest.json`](latest.json) | labelled synthetic data, for tests | no |

## Measured result

Run `2026-09-07T00:04:56+00:00` · 5 companies, two consecutive 10-Ks each ·
every filing retrieved with status `ok`

| Company | Filings compared (filed) | Risk items before → after | Added | Removed | Reworded | Unchanged | Flagged material |
|---|---|---:|---:|---:|---:|---:|---:|
| BA | 2025-02-03 → 2026-01-30 | 111 → 107 | 15 | 19 | 50 | 42 | 84 |
| KO | 2025-02-20 → 2026-02-20 | 172 → 164 | 19 | 27 | 102 | 43 | 148 |
| MSFT | 2025-07-30 → 2026-07-29 | 83 → 100 | 23 | 6 | 50 | 27 | 79 |
| PFE | 2025-02-27 → 2026-02-26 | 51 → 55 | 18 | 14 | 30 | 7 | 62 |
| AAPL | 2024-11-01 → 2025-10-31 | 6 → 7 | 2 | 1 | 4 | 1 | 7 |

## What this does *not* establish

- **Accuracy.** `accuracy_reported` is `false`: real filing pairs carry no
  human-annotated list of material changes, so precision and recall have no
  denominator.
- **Time saved.** `human_baseline_measured` is `false`. The file records
  machine throughput only; no before/after processing time for a person is
  claimed.
- **AAPL row.** The section extracted for AAPL is 1,657 and 2,148 characters,
  against 45,070 to 101,247 for the other four, and the example items it lists are
  operating-expense and tax tables, not risk factors. Item 1A was not located
  correctly for this filing. The row is shown as recorded and should not be
  read as a risk-factor comparison. The file also labels the AAPL periods
  FY2023 → FY2024, while the filings are the FY2024 and FY2025 10-Ks.
