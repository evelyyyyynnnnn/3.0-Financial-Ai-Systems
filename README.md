# 3.0 — Financial AI Systems

[![tests](https://github.com/evelyyyyynnnnn/3.0-Financial-Ai-Systems/actions/workflows/tests.yml/badge.svg)](https://github.com/evelyyyyynnnnn/3.0-Financial-Ai-Systems/actions/workflows/tests.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24094767.svg)](https://doi.org/10.5281/zenodo.24094767)

Seven projects with no baselines read as volume; four with measured results read as contribution.

Part of a five-repository portfolio on one theme: **optimization-driven,
system-level decision frameworks** —
integrating operations research, mathematical optimization and applied AI — for
domains where a wrong decision carries systemic consequences. The three pillars
are financial stability, healthcare safety and secure digital infrastructure.

| | |
|---|---|
| Projects built | 7 (3 core) |
| Verdict | **Count is fine — depth is the problem** |

> "Measured" means: original work, a stated method, real data at a stated
> scale, a measured result, and a README a reviewer can follow. Counts exclude
> duplicates, forks of third-party work, retired projects, and asset-only
> folders.

## Coverage by pillar

| Pillar | Status |
|---|---|
| Financial stability | Every project in this repository |
| Secure digital infrastructure | Contract Audit — now in [`historical-archive/`](historical-archive/) |
| Healthcare safety | **No code in this repository.** It does not belong under "Financial AI Systems"; it wants a separate repository rather than being folded in here. |

## Projects

| Folder | Project | Pillar | Evidence value |
|---|---|---|---|
| [`3-private-credit-data-provenance/`](3-private-credit-data-provenance/) | Private Credit Data Provenance | Financial Stability | Planned — build this next; strongest single alignment in the workspace |
| [`4-tokenized-fixed-income-analytics/`](4-tokenized-fixed-income-analytics/) | Tokenized Fixed-Income Analytics | Financial Stability | Planned — build this next |
| [`2-filing-intelligence/`](2-filing-intelligence/) | Filing Intelligence | Financial Stability | CORE — carries a scale claim that is currently unevidenced |
| [`1-contagion-observatory/`](1-contagion-observatory/) | Contagion Observatory | Financial Stability | CORE — carries a scale claim that is currently unevidenced |
| [`7-portfolio-results-rollup/`](7-portfolio-results-rollup/) | Measured Results | Financial Stability | Supporting — converts volume into contribution |

## What each one is

### 1. Private Credit Data Provenance — [`3-private-credit-data-provenance/`](3-private-credit-data-provenance/)

Extract terms from private credit documents where every extracted value carries a citation back to the source span.

*Why it earns its place:* Notion structural opportunity #1. Private-credit and alternative-asset data are opaque and non-standardised; valuation is subjective; regulators (Form PF, AIFMD) demand more transparency; AUM is projected toward USD 5tn by 2029. Simultaneously a national-interest argument that writes itself and a commercial thesis.

*Target scale:* Private credit term sheets (universe to be stated)

### 2. Tokenized Fixed-Income Analytics — [`4-tokenized-fixed-income-analytics/`](4-tokenized-fixed-income-analytics/)

Measure liquidity, holder concentration, and redemption latency for tokenized debt from on-chain trade data.

*Why it earns its place:* On-chain trade data looks complete and is not directly comparable to a TRACE-style liquidity measure. Wrapped and bridged positions, AMM fills alongside bilateral transfers, and one holder spread over many addresses all push a naive holder count toward overstating dispersion. Concentration cannot be measured until addresses are resolved to economic holders, and that resolution step is the method.

*Target scale:* On-chain tokenized-debt trade data (universe to be stated)

### 3. Filing Intelligence — [`2-filing-intelligence/`](2-filing-intelligence/)

Report what CHANGED in a company's SEC risk disclosures since its prior filing, rather than summarising the filing.

*Why it earns its place:* Summarising a filing is what every tool does; the signal is in the delta. Risk-factor sections are heavy with boilerplate, so a naive diff returns mostly renumbering and legal reformatting. The hard part, and the only part worth reporting, is separating substantive change from cosmetic churn.

*Target scale:* 600+ U.S. corporate filings (10-K / 10-Q)

### 4. Contagion Observatory — [`1-contagion-observatory/`](1-contagion-observatory/)

Measure which crypto-equity links actually TRANSMIT stress, and simulate what a shock to one asset does to the rest.

*Why it earns its place:* Carries the asset-count claims. The asset counts are not demonstrable from the repo as it stands.

*Target scale:* 7,500+ crypto assets and 6,000+ U.S. equities/ETFs

### 5. Measured Results — [`7-portfolio-results-rollup/`](7-portfolio-results-rollup/)

One 7-portfolio-results-rollup table per built project: baseline, metric, and out-of-sample performance.

*Why it earns its place:* Seven projects with no baselines read as volume. Four with measured results read as contribution.

*Target scale:* All built projects in this repository

## Repository layout

```
3.0-Financial-Ai-Systems/
├── 2-filing-intelligence/
├── 1-contagion-observatory/
├── 3-private-credit-data-provenance/
├── 4-tokenized-fixed-income-analytics/
├── 7-portfolio-results-rollup/
│
│   ── earlier work, promoted out of previous/ ──
├── 6-portfolio-optimization-engine/
├── 5-volatility-forecasting/
├── 8-asset-monitor-dashboard/
├── 9-giant-portfolio-tracker/
│
└── historical-archive/     ── superseded and third-party work, labelled
```

Every rebuilt project carries the same skeleton: `README.md`, `src/`, `data/`, `results/`, `tests/`, `website/`.

> Earlier and off-theme prior work (dashboards, consumer apps, templates, and other non-endeavor folders) has been moved to a separate `archive-prior-work` repository to keep this repository focused on the endeavor. It remains recoverable from this repository's git history.

## Data, and where it comes from

[**`DATA-SOURCES.md`**](DATA-SOURCES.md) is the catalogue of every market- and
financial-data source this repository uses, has evaluated, or may use — what it
costs, what the catch is, and why we did or did not buy it. Add an entry there
before adding a dependency on a new source.

The sites in this repository follow the shape the 13F tracker has used from the
start: **a pipeline produces `data.json`, and the site is pure static**.
Browsers cannot call SEC EDGAR or market APIs directly (CORS, and per-client
rate limits), so precomputation is not a shortcut — it is the only workable
architecture for a static deploy.

Projects that ship **sample data so the site renders before any live pull**
label it in the payload and on the page:

- Filing Intelligence uses **fictional issuers**. Attaching invented
  risk-factor language to a real ticker would produce something that reads like
  an SEC disclosure without being one.
- Contagion uses **simulated series**, built from a factor model with planted
  structure so the estimators can be checked against a known answer.

Replace either with real data in one command — see each project's README.

## Automation

`.github/workflows/` must stay at the repository root; GitHub Actions reads
workflows from nowhere else.

| Workflow | Schedule | What it does |
|---|---|---|
| [`giant-portfolio-refresh.yml`](.github/workflows/giant-portfolio-refresh.yml) | Feb 17 · May 18 · Aug 18 · Nov 17 | Rebuilds `9-giant-portfolio-tracker/` from the 13F aggregators, on the filing calendar. Has a `rebuild` mode that re-derives the page from committed data with no network calls. |
| [`refresh-filings.yml`](.github/workflows/refresh-filings.yml) | Manual only | Pulls real filings for `2-filing-intelligence/`. Deliberately not scheduled — a cron that commits real pulls before a person has done one and logged it inverts ground rule 1. |
| [`finalize-models.yml`](.github/workflows/finalize-models.yml) | Manual only | Model-card finalisation. |
| [`tests.yml`](.github/workflows/tests.yml) | On push / PR | Test suite. |

Each commits only when data actually changed, which redeploys the affected
site. Secrets: **`DATAKIT_UA`** for filings — the SEC's fair-access policy
requires a User-Agent naming a real contact, e.g. `Jane Doe jane@example.com`;
without it EDGAR answers 403.

## Ground rules

1. **No number without a run log.** Any figure quoted anywhere in this
   repository must appear in that project's `results/README.md` with a run
   date behind it.
2. **No simulated data under a real claim.** Sample data lives in
   `data/sample/`, labelled, and is never the source of a cited figure.
3. **Adoption must be documentable** — named institutions, dated
   correspondence, registry statistics. Never an inflated count.
4. **Third-party and forked code stays labelled** and is never counted.

## Earlier work

There is no `previous/` folder any more. Everything that was in it has been promoted to the top level, so every piece of work in this repository is a first-class folder that can be opened, read and continued.

Nothing was deleted except items the rebuild genuinely supersedes; those remain in git history.

| Folder | What it is | How it may be used |
|---|---|---|
| [`6-portfolio-optimization-engine/`](6-portfolio-optimization-engine/) | Multi-agent portfolio allocation policy. | Prior original work. |
| [`5-volatility-forecasting/`](5-volatility-forecasting/) | LSTM volatility forecasting. | Prior original work. |
| [`8-asset-monitor-dashboard/`](8-asset-monitor-dashboard/) | Asset monitoring dashboard. | Prior original work. |
| [`9-giant-portfolio-tracker/`](9-giant-portfolio-tracker/) | Live 13F institutional-positioning tracker. | Prior original work; deployed and refreshing on the filing calendar. |
| [`historical-archive/`](historical-archive/) | Superseded projects and third-party code. | **Read the labels.** Contains work this repository no longer counts as a result, and one third-party project — see Attribution. |

**Read the third column before citing anything here.** Forks of third-party work, duplicates, retired projects and asset-only folders are labelled as such and are not counted as results.

## Attribution

Third-party code is separated at the directory level rather than by a caveat.
It currently holds
[`historical-archive/reference-options-volatility-trading/`](historical-archive/reference-options-volatility-trading/)
— MIT-licensed, Copyright (c) 2021 MCF Long Short, from
`mcf-long-short/ibkr-options-volatility-trading`, a course group project at
Union University's Masters in Computational Finance. Its `ib_client/` directory
is Interactive Brokers' official Python TWS API.

Everything outside that directory is original work.

---
Structure only — no results are claimed here unless a project's `results/README.md` records a dated run.

## Licence

[Apache License 2.0](LICENSE). The code, benchmarks and documentation in this
repository may be reused, modified and redistributed under its terms, including
by projects that need a patent grant to incorporate them.

Third-party data and vendored code kept under `*/data/` and
`historical-archive/` carry their own terms and are labelled where they appear.
