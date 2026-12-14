---
issue: 99
title: "Research: growth and margin trends on the Financials pane"
status: open
type: feature
areas: [research]
priority: low
parent: 91
---

# Research: growth and margin trends on the Financials pane

Tracked in [#99](https://github.com/cebartling/investment-simulator-2026/issues/99). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to see how revenue, margins and earnings have moved over recent periods, so that I can tell an improving business from a declining one without working it out by hand.

## Acceptance criteria

* For the selected cadence, the Financials pane shows revenue growth, operating margin and EPS growth per period, computed from the statements already loaded; no extra requests.
* A figure that can't be computed (a missing line, a derived Q4 with no EPS, a zero base) shows "—" rather than being skipped or guessed.
* The ratios are computed in Core as `Decimal` and tested there with fixture statements; Presentation formats them.

## Notes

* Q4 statements are derived and have no EPS or share-count lines (ADR-0019, [PIN-452](archive/README.md#pin-452)).
* A small chart is optional; numbers first.
