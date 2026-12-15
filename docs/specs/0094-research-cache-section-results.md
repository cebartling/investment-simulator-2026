---
issue: 94
title: "Research: cache section results to save Equibles requests"
status: open
type: feature
areas: [research]
priority: medium
parent: 91
---

# Research: cache section results to save Equibles requests

Tracked in [#94](https://github.com/cebartling/investment-simulator-2026/issues/94). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor on a limited Equibles plan, I want Research to reuse recently loaded data, so that reopening tickers, comparing them and taking snapshots doesn't use up my daily requests.

## Background

ADR-0019 loads every section each time a ticker opens and caches nothing across launches; a tab costs about 7 requests, plus 3-4 per statement shown. ADR-0019 and [#83](0083-remember-empty-statement-selections.md) both list caching as a later change. The rest of this epic adds requests (watchlist quotes, snapshots, comparison), so the budget matters more.

## Acceptance criteria

* Profile, financial statements, dividends and filings are reused within a freshness window per section (for example a day for statements and dividends), across app restarts.
* Quotes and the price chart are never served from this cache.
* Refresh in Research bypasses the cache for that ticker.
* A cached section says when it was loaded.
* Tests show a second open within the window makes no request, and one after it does, with an injected clock.

## Architecture notes

* Cache behind the existing ports (a caching decorator per port, built in the composition root) so Presentation doesn't change.
* Storing market data on disk changes ADR-0019 ("never on disk" for EDGAR, "nothing is cached across launches"), so this needs an ADR.
* Money and ratios are stored as decimal strings, as experiments are.

## Open questions

* Same database file as experiments, or a separate cache file that can be deleted freely?
