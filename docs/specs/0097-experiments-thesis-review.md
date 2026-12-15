---
issue: 97
title: "Experiments: review a ticker's thesis against what happened"
status: open
type: feature
areas: [research, experiments]
priority: medium
parent: 91
---

# Experiments: review a ticker's thesis against what happened

Tracked in [#97](https://github.com/cebartling/investment-simulator-2026/issues/97). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to compare my thesis and the snapshot at purchase with what has happened since, so that I learn which kinds of reasoning work.

## Acceptance criteria

* For a ticker with at least one snapshotted purchase in the experiment, a review view shows, per purchase: the thesis, price at purchase and now, change in percent, realized and unrealized gain, and each multiple then and now.
* "Now" uses the stock card's last good quote and the Research valuation section; it sends at most one valuation request per ticker.
* A fully sold ticker reviews against its sale prices instead of today's quote.
* All derived figures are computed in Core and tested there; the view only renders them.

## Open questions

* Where the review lives: a new stock card pane, or a Review pane in Research for tickers traded in some experiment.
