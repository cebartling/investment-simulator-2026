---
issue: 102
title: "Experiments: credit dividends to experiment cash"
status: open
type: feature
areas: [experiments]
priority: low
parent: 91
---

# Experiments: credit dividends to experiment cash

Tracked in [#102](https://github.com/cebartling/investment-simulator-2026/issues/102). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want held shares to earn their dividends in the experiment, so that the simulated return of a dividend stock is honest.

## Acceptance criteria

* For each ex-date after a purchase and while the shares are held, the experiment credits shares held × amount per share to cash, in USD only.
* Crediting is started by the user (like Check Orders), not automatic, and records each credit so replay never adds it twice.
* Gain/Loss and Total Value include credited dividends, and the stock card shows dividends received.
* Amounts use `Money`, rounded to the cent with banker's rounding at the credit (ADR-0002).
* Core tests cover partial sales before and after an ex-date, and a stock sold before its ex-date earning nothing.

## Architecture notes

This changes how an experiment's cash and gains are derived, which replay, `availableCash(at:)` and the header figures all depend on, so it needs its own ADR before any code. Equibles gives ex-dates but not pay dates; the ADR should decide which date credits cash.
