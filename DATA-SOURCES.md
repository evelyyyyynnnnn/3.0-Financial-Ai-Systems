# Data Sources

A running catalogue of the market- and financial-data sources this repository
uses, has evaluated, or may use. One entry per source.

This exists so that a decision made once — *we did not buy that, and here is
why* — does not have to be re-litigated from memory six months later. Entries
for sources we rejected are as useful as entries for sources we use.

**Status key**

| Status | Meaning |
|---|---|
| **In use** | A project in this repository pulls from it today |
| **Evaluated** | Read and understood; not currently used |
| **Candidate** | Worth a closer look when a project needs it |

Each entry records what the data actually is, what it costs, and — the part
that is easy to lose — the catch. Per ground rule 1 in the README, no figure
quoted here is a basis for any claim elsewhere without a dated run log.

---

## Cboe DataShop — `datashop.cboe.com`

**Status:** Evaluated · **Added:** 2026-12-01 · **Asset class:** US listed options, futures, equities/ETFs/indices, FX

The e-commerce storefront of **Cboe Global Markets** — the exchange operator
behind VIX. Their own framing is "your e-commerce destination for market data",
with the flow *search for data → make your purchase → gain insights*.

The distinguishing feature is that Cboe sells **its own exchange's data**. This
is first-party, not a reseller, which is why parts of the catalogue exist
nowhere else.

### What it covers

Overwhelmingly **US listed options**, sourced from the OPRA feed across Cboe's
four options exchanges — C1 (Cboe Options Exchange), C2, BZX and EDGX.

| Product | What it gives you |
|---|---|
| **Cboe Open-Close Volume Summary** | Option volume split by trader capacity — Customer, Pro-Customer, Broker, Firm, Market Maker. EOD and 10-minute intervals. |
| **Enhanced US Options Trade-by-Trade Execution Detail** | Transaction-level detail for every executed options trade |
| **Option EOD Summary** | 15:45 ET and close snapshots: NBBO with size, OHLC, volume, VWAP, open interest; optional IV and Greeks |
| **CFE Futures Trades** | Every futures trade on Cboe Futures Exchange — where VIX futures trade |
| **Option Quotes** | 1-minute / n-minute NBBO interval summaries |
| **Option Trades** | Daily option trades with print details |

Catalogue axes: **options · futures · equities/ETFs/indices · FX**, at
**tick / intraday snapshot / daily** frequency, across **North America ·
Europe · Asia-Pacific · Global**.

**The Open-Close Volume Summary is the reason to care.** The catalogue has a
filter category literally named "Cboe Exclusive". Knowing whether call buying
came from retail customers or from market makers hedging cannot be
reconstructed from public data at any price — this is the product that sells.

### Pricing

Two models.

**Historical datasets** carry no list price. You configure the order (symbols,
date range, file grouping, with or without the "Calcs" IV/Greeks add-on) and
the price is computed at checkout. One-time or subscription.

**All Access API** publishes tiers:

| Tier | Allowance | Base | Overage |
|---|---|---|---|
| Free Trial | 500 points/day | $0 | — |
| Tier 3 | 1,250,000 points/mo | $2,499/mo | $0.004/point |
| Tier 4 | 4,000,000 points/mo | $4,599/mo | $0.0025/point |

14-day free trial, card required but not charged. Tiers 1 and 2 are not
rendered in the static page and were not captured.

### The catch

**SIP fees are separate and are not in the numbers above.** Live or delayed
option prices require an **OPRA** subscription, stock prices **CTA/UTP**, index
prices **CGIF**. Subscribing designates you a **professional subscriber**,
liable for those exchange fees on top of the base price. The site states CGI
index licensing "fees start at $1k/month". Budget well above the sticker.

### Practical notes

- **History depth:** Option EOD Summary runs from **January 2012** to present
- **Delivery:** download, SFTP, REST API, streaming; free sample files and a
  published file specification per product
- **Greeks are computed at 15:45 ET, not the close.** Cboe's stated reason is
  that it is "a more accurate representation of market liquidity compared to
  end-of-day". A research-grade choice, and a useful tell about who the
  customer is.
- **Not covered:** options on futures, and non-US options markets

### Why we have not bought it

Nothing here needs options microstructure yet. `5-volatility-forecasting/`
forecasts realised volatility from price series, not from the options surface;
if that work ever moves to implied vol, the Option EOD Summary with Calcs is
the right input and this entry is where to start. `9-giant-portfolio-tracker/`
needs quarterly 13F equity positions, which are free from SEC EDGAR — DataShop
is the wrong shape and several thousand dollars a month of overkill for it.

---

## SEC EDGAR — `www.sec.gov`

**Status:** In use · **Asset class:** US corporate filings, institutional holdings

Free, public, no key. Used by two projects:

- [`2-filing-intelligence/`](2-filing-intelligence/) — 10-K / 10-Q risk-factor
  sections, for measuring disclosure change between filings
- [`9-giant-portfolio-tracker/`](9-giant-portfolio-tracker/) — 13F institutional
  holdings (filed 45 days after each quarter end)

**The catch:** EDGAR rejects requests that do not identify themselves. Every
request needs a contact string in the User-Agent — stored as the
`DATAKIT_UA` repository secret. Without it EDGAR answers 403. Rate limits are
per-client and enforced.

---

## Aggregators used by the 13F tracker

**Status:** In use · **Asset class:** US equities, institutional holdings

[`9-giant-portfolio-tracker/`](9-giant-portfolio-tracker/) scrapes three public
sites rather than parsing raw 13F XML: **valuesider.com** (holdings),
**dataroma.com** (prices and quarter history), **whalewisdom.com** (filer list).

**The catch:** scraped, so quality is not guaranteed and nothing is under
contract. The current data carries known bad reported prices — ICON shows a
reported price of 169.99 against a current 0.83, with similar breakage on INTC
and AMAT. The site's ticker filters these out for display, but the underlying
values are still wrong and the fix belongs upstream in `refresh_data.py`.
Rate limiting has been hit before; the refresh runs quarterly for that reason.

---

## Template for new entries

```markdown
## <Name> — `<domain>`

**Status:** In use / Evaluated / Candidate · **Added:** YYYY-MM-DD · **Asset class:** ...

What it is, in two or three sentences. Who runs it.

### What it covers
### Pricing
### The catch          <- the non-obvious cost, limit, or licence condition
### Why we use it / why we have not
```
