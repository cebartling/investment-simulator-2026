---
issue: 77
title: "Research: StatementTableLoader.answer duplicates the \"retry can't help\" error set"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-465
---

# Research: StatementTableLoader.answer duplicates the "retry can't help" error set

Tracked in [#77](https://github.com/cebartling/investment-simulator-2026/issues/77). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

`StatementTableLoader.answer(_:_:)` hand-lists `catch .noData, .unsupportedCurrency` (drop this period's column). That is a second copy of the "a retry can't help" set that [PIN-455](archive/README.md#pin-455) centralised in `MarketDataError.emptyReason`, and nothing links the two. Both lists end in a catch-all (`catch { .failure }` in `answer`, `default: nil` in `emptyReason`), so the compiler flags neither when a case is added. [PIN-453](archive/README.md#pin-453) already had to edit both.

The sets are identical today, so nothing misbehaves now. A third non-retryable case added to only one list would:

* **Added to `emptyReason` only:** an older period failing with it goes down `answer`'s `.failure` path, and `showStatements` replaces an otherwise complete table with an empty state instead of dropping one column.
* **Added to `answer` only:** the latest period (fetched through `loader.latest`, not `answer`) shows a Retry that can never work, which was [PIN-453](archive/README.md#pin-453)'s original symptom.

## What to do

Either derive one from the other (`error.emptyReason != nil`), or keep both and add a pinning test or cross-reference comment. `answer` answers a different question (absent period vs empty section), so the test or comment is the safer option.

## Where

* `Sources/InvestmentSimulatorPresentation/StatementTableLoader.swift:59`
* `Sources/InvestmentSimulatorPresentation/MarketDataError+SectionState.swift`

## Done when

Adding a non-retryable case in one place cannot silently diverge from the other, or a test fails when it does.
