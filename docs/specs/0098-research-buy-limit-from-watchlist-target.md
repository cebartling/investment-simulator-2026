---
issue: 98
title: "Research: place a buy limit order from a watchlist target"
status: open
type: feature
areas: [research, experiments]
priority: low
parent: 91
---

# Research: place a buy limit order from a watchlist target

Tracked in [#98](https://github.com/cebartling/investment-simulator-2026/issues/98). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to turn a watchlist target into a buy limit order, so that the simulation acts on the price I decided on.

## Acceptance criteria

* A watchlist row with a target price offers Buy Limit in Experiment, listing the library's experiments as Research's Buy in Experiment menu does.
* The Buy Limit sheet opens for the chosen experiment with the ticker and the target as the limit price; the user still confirms shares and submits.
* The order follows ADR-0013 and ADR-0014 unchanged, including reserved cash.
* If [#95](0095-experiments-research-snapshot-on-purchase.md) is done, the order carries a snapshot.

## Notes

Depends on [#93](0093-research-watchlist-with-target-prices.md). Reuses `LibraryWindowModel.beginBuyLimitOrder(of:in:)`, extended to take a limit price.
