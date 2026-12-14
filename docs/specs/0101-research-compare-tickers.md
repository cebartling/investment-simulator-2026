---
issue: 101
title: "Research: compare tickers side by side"
status: open
type: feature
areas: [research]
priority: low
parent: 91
---

# Research: compare tickers side by side

Tracked in [#101](https://github.com/cebartling/investment-simulator-2026/issues/101). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to compare a few candidates side by side, so that I can choose between them on the same figures.

## Acceptance criteria

* From the Research sidebar, two to four open tickers can be selected and shown in a comparison.
* Rows: price, market cap, P/E, EV/Revenue and EV/EBIT each with peer median, trailing dividend yield, and (if [#99](0099-research-financial-trends.md) is done) latest revenue growth and operating margin.
* The comparison uses what each ticker's tab has already loaded and sends no new requests; a section still loading or empty shows "—".
* The comparison isn't saved.

## Notes

ADR-0019 puts one `ResearchTabModel` per ticker; the comparison reads from those models rather than loading its own data.
