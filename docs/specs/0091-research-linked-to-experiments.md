---
issue: 91
title: "Research linked to experiments"
status: open
type: epic
areas: [research, experiments]
priority: medium
---

# Research linked to experiments

Tracked in [#91](https://github.com/cebartling/investment-simulator-2026/issues/91).

## Goal

Research today is a lookup: open a ticker, read it, maybe use Buy in Experiment, and nothing records what was known or why the trade was made. Research also forgets everything at quit except the open ticker symbols (ADR-0019, [PIN-442](archive/README.md#pin-442)). This epic makes research durable and ties it to the experiment's trades, so an experiment can answer "what did I know, what did I expect, and how did it turn out?"

## Themes

1. **Research that persists:** [#92](0092-research-ticker-notes-and-thesis.md), [#93](0093-research-watchlist-with-target-prices.md), and [#94](0094-research-cache-section-results.md) to keep the Equibles budget in check as the rest of the epic adds requests.
2. **Research linked to trades:** [#95](0095-experiments-research-snapshot-on-purchase.md), [#96](0096-experiments-purchase-thesis-on-stock-card.md), [#97](0097-experiments-thesis-review.md), [#98](0098-research-buy-limit-from-watchlist-target.md).
3. **Deeper analysis from data already fetched:** [#99](0099-research-financial-trends.md), [#100](0100-research-dividend-payouts-by-year.md), [#101](0101-research-compare-tickers.md).
4. **Honest simulated returns:** [#102](0102-experiments-credit-dividends-to-cash.md).

## Suggested order

[#92](0092-research-ticker-notes-and-thesis.md) → [#95](0095-experiments-research-snapshot-on-purchase.md) → [#97](0097-experiments-thesis-review.md) is the smallest path to research that changes how experiments are used. [#94](0094-research-cache-section-results.md) should land before theme 3, since snapshots, comparison and the watchlist all add requests.

## Architecture constraints

* New saved data lives in the SQLite library (ADR-0021), reached through Core ports; schema changes are GRDB migrations. Saving research is a change to ADR-0019's "Nothing else is saved", so the first story that saves research writes an ADR or amends ADR-0019.
* Derived figures (growth, margins, yields, comparisons, returns) are computed in Core as `Decimal`/`Money`, never `Double`, and Core never formats display strings (ADR-0002).
* One `@Observable` model per screen in Presentation (ADR-0004); ports faked in tests (ADR-0007).
* Data still comes only from Equibles and SEC EDGAR (ADR-0012, ADR-0019).

## Out of scope

* Third-party news, analyst estimates, ownership and insider data (still out, as in [PIN-412](archive/README.md#pin-412)).
* Automatic polling or alerts when a watchlist target is reached.

## Done when

Every story is done or closed as won't-do.

## Stories

* [#92](0092-research-ticker-notes-and-thesis.md): Research: ticker notes and investment thesis
* [#93](0093-research-watchlist-with-target-prices.md): Research: watchlist with target prices
* [#94](0094-research-cache-section-results.md): Research: cache section results to save Equibles requests
* [#95](0095-experiments-research-snapshot-on-purchase.md): Experiments: snapshot what Research showed when buying
* [#96](0096-experiments-purchase-thesis-on-stock-card.md): Experiments: show a purchase's thesis and snapshot on its stock card
* [#97](0097-experiments-thesis-review.md): Experiments: review a ticker's thesis against what happened
* [#98](0098-research-buy-limit-from-watchlist-target.md): Research: place a buy limit order from a watchlist target
* [#99](0099-research-financial-trends.md): Research: growth and margin trends on the Financials pane
* [#100](0100-research-dividend-payouts-by-year.md): Research: dividend payouts by year
* [#101](0101-research-compare-tickers.md): Research: compare tickers side by side
* [#102](0102-experiments-credit-dividends-to-cash.md): Experiments: credit dividends to experiment cash
