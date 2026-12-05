# 3.0 — Financial AI Systems

[![tests](https://github.com/evelyyyyynnnnn/3.0-Financial-Ai-Systems/actions/workflows/tests.yml/badge.svg)](https://github.com/evelyyyyynnnnn/3.0-Financial-Ai-Systems/actions/workflows/tests.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24094767.svg)](https://doi.org/10.5281/zenodo.24094767)

Financial-stability projects: measuring how stress moves between markets, tracing
extracted values back to the filings they came from, and reporting results only
where a dated run on real data stands behind them.

Part of a five-repository portfolio on verifiable AI for high-stakes decisions,
alongside secure agent infrastructure (`1.0`), healthcare safety (`2.0`), decision
auditing (`4.0`) and shared tooling (`5.0`).

| | |
|---|---|
| Projects with a results file on real data | **6** (plus the roll-up, which reads the others) |
| Tests across the seven suites | **204** |
| Most recent reportable run | 2026-09-14 |

## Projects

| Folder | Project | Real data used in the recorded run | Run | Tests |
|---|---|---|---|---|
| [`1-contagion-observatory/`](1-contagion-observatory/) | Contagion Observatory | Fama-French 10 industry portfolios, daily value-weighted returns | 2026-09-07 | 41 |
| [`2-filing-intelligence/`](2-filing-intelligence/) | Filing Intelligence | 10-K filings from SEC EDGAR | 2026-09-07 | 33 |
| [`3-private-credit-data-provenance/`](3-private-credit-data-provenance/) | Private Credit Data Provenance | BDC 10-K filings from SEC EDGAR | 2026-09-07 | 30 |
| [`4-tokenized-fixed-income-analytics/`](4-tokenized-fixed-income-analytics/) | Tokenized Fixed-Income Analytics | Ethereum mainnet transfer logs (Etherscan log index) | 2026-09-14 | 64 |
| [`5-volatility-forecasting/`](5-volatility-forecasting/) | Volatility Forecasting | ^GSPC daily prices, 2010–2023 | 2026-09-09 | 5 |
| [`6-portfolio-optimization-engine/`](6-portfolio-optimization-engine/) | Portfolio Optimization Engine | Daily OHLCV for GLD, IWM, QQQ, SPY, TLT | 2026-09-11 | 9 |
| [`7-portfolio-results-rollup/`](7-portfolio-results-rollup/) | Portfolio Results Roll-up | Reads every project's own results file (synthetic by design) | 2026-09-19 | 22 |

Earlier tools kept for reference, with no results file: [`8-asset-monitor-dashboard/`](8-asset-monitor-dashboard/),
[`9-giant-portfolio-tracker/`](9-giant-portfolio-tracker/).

## Headline result

### Contagion Observatory — [`1-contagion-observatory/`](1-contagion-observatory/)

Separates cross-industry links that actually transmit stress from co-movement
explained by a common factor. On **756 trading days** (27 Jul 2023 – 31 Jul 2026)
of the 10 Fama-French industry portfolios, the tail lift between unlinked pairs is
**3.167** raw and falls to **1.807** once the common factor is removed.

Limits: this run contains **no crypto assets** (10 equity industry portfolios).
The true transmission graph is unknown, so edge-recovery accuracy is withheld rather
than reported. Source: `1-contagion-observatory/results/latest-real.json`
(generated 2026-09-07T00:11:33Z).

For the other projects, the figures are in each project's own README and results
file, with the run date. No figure is quoted on this page unless it is.

## Repository layout

```
3.0-Financial-Ai-Systems/
├── 1-contagion-observatory/
├── 2-filing-intelligence/
├── 3-private-credit-data-provenance/
├── 4-tokenized-fixed-income-analytics/
├── 5-volatility-forecasting/
├── 6-portfolio-optimization-engine/
├── 7-portfolio-results-rollup/
├── 8-asset-monitor-dashboard/
├── 9-giant-portfolio-tracker/
└── historical-archive/     ── superseded and third-party work, labelled
```

## Data, and where it comes from

[**`DATA-SOURCES.md`**](DATA-SOURCES.md) catalogues every market- and financial-data
source this repository uses or has evaluated. Each project records the URL, hash and
retrieval time of its inputs in `data/MANIFEST.json`. Sample data that lets a site
render before a live pull is labelled `is_synthetic: true` and is never the source
of a reported figure.

## Ground rules

1. **No number without a run log.** Any figure quoted anywhere in this
   repository traces to that project's `results/latest-real.json`, with the run
   date inside it.
2. **No simulated data under a real claim.**
3. **Adoption must be documentable** — named institutions, dated
   correspondence, registry statistics. None is claimed here.
4. **Third-party and forked code stays labelled** and is never counted
   (see Attribution).

## Attribution

Third-party code is separated at the directory level:
[`historical-archive/reference-options-volatility-trading/`](historical-archive/reference-options-volatility-trading/)
— MIT-licensed, Copyright (c) 2021 MCF Long Short, from
`mcf-long-short/ibkr-options-volatility-trading`. Its `ib_client/` directory is
Interactive Brokers' official Python TWS API. Everything outside that directory is
original work.

## Licence

[Apache License 2.0](LICENSE). Third-party data and vendored code kept under
`*/data/` and `historical-archive/` carry their own terms and are labelled where
they appear.
