---
issue: 100
title: "Research: dividend payouts by year"
status: open
type: feature
areas: [research]
priority: low
parent: 91
---

# Research: dividend payouts by year

Tracked in [#100](https://github.com/cebartling/investment-simulator-2026/issues/100). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to see dividends totalled by year, so that I can tell whether a company has been raising, holding or cutting its payout.

## Acceptance criteria

* The Dividends pane shows, per calendar year of ex-date, the total paid per share and the change from the year before.
* The current, unfinished year is marked as partial and not compared.
* Payouts in another currency are left out of USD totals and the year says so, as trailing yield does today (`DividendHistory`).
* Totals are computed in Core from the existing `DividendHistory` data, with tests.

## Notes

Trailing yield is already shown (`DividendHistory.trailingYield(atPrice:)`), so this story is only about history.
