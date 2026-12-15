---
issue: 92
title: "Research: ticker notes and investment thesis"
status: open
type: feature
areas: [research]
priority: medium
parent: 91
---

# Research: ticker notes and investment thesis

Tracked in [#92](https://github.com/cebartling/investment-simulator-2026/issues/92). Part of [#91](0091-research-linked-to-experiments.md), Research linked to experiments.

## Story

As an investor, I want to write notes and a short investment thesis for a ticker in Research, so that I remember my reasoning the next time I look at it or trade it.

## Acceptance criteria

* A ticker's research has a Notes pane (a new `ResearchPane` case) with a one-line thesis and free-form notes.
* Notes are saved in the SQLite library, keyed by ticker, not by experiment, and survive closing the ticker and restarting the app.
* Reopening a ticker shows its saved notes before any market data loads; notes need no network.
* Editing saves without a Save button, and a failed save is shown the way the experiment footer shows one.
* Notes for a ticker that is no longer open are kept; nothing deletes them except the user clearing them.

## Architecture notes

* A Core port for research notes (for example `ResearchNotesRepository`), implemented in Persistence with a new migration.
* This is the first research that is saved, so it needs an ADR or an amendment to ADR-0019, whose Decision says nothing but the open symbols and selection is saved.
* Money doesn't appear here, so no `Money` rules apply; text is stored as given.

## Open questions

* Should notes carry a timestamp per edit (a journal) or just the latest text? A journal makes [#97](0097-experiments-thesis-review.md) richer, but costs more UI.
