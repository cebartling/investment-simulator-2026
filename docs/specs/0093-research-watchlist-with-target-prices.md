---
issue: 93
title: "Research: watchlist with target prices"
status: open
type: feature
areas: [research]
priority: medium
parent: 91
---

# Research: watchlist with target prices

Tracked in [#93](https://github.com/cebartling/investment-simulator-2026/issues/93). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to keep tickers on a watchlist with a target buy price, so that I can follow candidates without keeping every one open in Research.

## Acceptance criteria

* A ticker can be added to and removed from the watchlist from its Research header.
* The watchlist shows each ticker's last quote, its optional target price, and how far the quote is from the target.
* Target prices are `Money`, typed to the cent and stored as a decimal string.
* The watchlist is saved in the SQLite library and survives a restart.
* Quotes load when the watchlist is shown and on a Refresh button; nothing polls, as with stock cards.
* Opening a watchlist row opens the ticker in Research.

## Architecture notes

* Where the watchlist lives in the UI (Research sidebar section, or its own sidebar entry in the library window) is a decision to record in the ADR from [#92](0092-research-ticker-notes-and-thesis.md) or a new one.
* Quotes go through the existing `QuoteProviding` port, one request per ticker shown.

## Open questions

* Should the watchlist belong to the app or to an experiment? App-wide matches Research; per-experiment matches how a simulation is run.
