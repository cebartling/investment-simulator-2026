---
issue: 96
title: "Experiments: show a purchase's thesis and snapshot on its stock card"
status: open
type: feature
areas: [experiments]
priority: medium
parent: 91
---

# Experiments: show a purchase's thesis and snapshot on its stock card

Tracked in [#96](https://github.com/cebartling/investment-simulator-2026/issues/96). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to see why I bought each lot on its stock card, so that the reasoning is next to the trade.

## Acceptance criteria

* In a stock card's Purchases pane, a purchase with a snapshot ([#95](0095-experiments-research-snapshot-on-purchase.md)) shows an indicator, and selecting it shows the thesis and snapshot figures.
* Prices and per-share figures use `PriceFormatter`, other money `.currency(code: "USD")`, to the cent (ADR-0025).
* Purchases without a snapshot show nothing extra.
* The figures come from a Presentation model tested like `StockOverview`, not from the view.

## Notes

* The Purchases table already has an explicit height of up to six rows; a detail popover or inspector avoids growing it.
