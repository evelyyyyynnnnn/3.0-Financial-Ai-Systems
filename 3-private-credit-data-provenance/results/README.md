# Results — Private-Credit Data Provenance

This file is the only source for the numbers quoted elsewhere in this
repository; if a figure is not here with a run date, it is not cited.

| File | Data | Reportable |
|---|---|---|
| [`latest-real.json`](latest-real.json) | real BDC 10-K filings from SEC EDGAR (URLs, hashes and retrieval times in `data/MANIFEST.json`) | **yes** |
| [`latest.json`](latest.json) | labelled synthetic data, for tests | no |

## Measured result

Run `2026-09-07T00:06:16+00:00` · 5 BDC filings (ARCC, FSK, MAIN, OBDC, PSEC) ·
schedule of investments located in all 5 · 6 fields per filing

| Measure | Value |
|---|---:|
| Values extracted | 18 |
| Abstentions (field not found, no value returned) | 12 |
| Cited spans that contain the value they are cited for | 17 of 18 (0.9444) |

Every extracted value carries the character span it was read from. The span
check above needs no answer key, so it can be run on real filings.

## What this does *not* establish

- **Extraction accuracy.** `accuracy_reported` is `false`: nobody has annotated
  a real BDC schedule of investments with the values an extractor should
  return, so precision and recall have no denominator.
- **That the values are right.** The span check confirms only that a cited span
  contains the cited value. It cannot tell whether the value is the right one.
  Example: for PSEC the extractor returned `commitment_usd = 2025.0`, which looks
  like a year, not an amount; the span check cannot catch this.
