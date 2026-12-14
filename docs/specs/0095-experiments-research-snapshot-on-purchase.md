---
issue: 95
title: "Experiments: snapshot what Research showed when buying"
status: open
type: feature
areas: [research, experiments]
priority: medium
parent: 91
---

# Experiments: snapshot what Research showed when buying

Tracked in [#95](https://github.com/cebartling/investment-simulator-2026/issues/95). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want a purchase made from Research to remember what I saw when I bought (the price, the valuation and my thesis), so that I can later judge the decision on what I knew then, not what I know now.

## Acceptance criteria

* A purchase or buy limit order started from Research's Buy in Experiment saves a snapshot with it: quote price and time, P/E, EV/Revenue and EV/EBIT with their peer medians, market cap, trailing dividend yield, and the ticker's thesis from [#92](0092-research-ticker-notes-and-thesis.md).
* Only sections already loaded are captured; the snapshot sends no extra requests and records which sections were missing.
* A limit order's snapshot is taken when the order is placed and carried to its fill.
* Purchases made without Research have no snapshot, and older purchases are unaffected.
* The snapshot is stored with the purchase in the library and survives replaying the experiment.

## Architecture notes

* A Core value type (for example `ResearchSnapshot`) held by `Purchase` and `BuyLimitOrder` as an optional; money as `Money`, ratios as `Decimal`, stored as decimal strings in a new migration.
* The hand-off is `LibraryWindowModel.beginPurchase(of:in:)` / `beginBuyLimitOrder(of:in:)` (ADR-0020); the snapshot rides along with the ticker.
* Needs an ADR or an amendment to ADR-0020.
