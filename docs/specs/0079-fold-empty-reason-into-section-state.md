---
issue: 79
title: "Research: fold emptyReason into sectionState() and fix its doc comment"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-472
---

# Research: fold emptyReason into sectionState() and fix its doc comment

Tracked in [#79](https://github.com/cebartling/investment-simulator-2026/issues/79). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

`emptyReason` has exactly one reference besides its declaration (`sectionState()`), so `emptyReason.map { .empty($0) } ?? .failed(self)` could be one `switch` inside `sectionState()`. Its doc comment says "What a section says" though it returns a reason, not text.

Two members and two doc comments state one rule, and a reader must decode `map`/`??` over an Optional to see that only `.noData` and `.unsupportedCurrency` are empty. Cosmetic.

## What to do

Merge them into a single switch, or keep `emptyReason` if the work on the "retry can't help" set duplication in `StatementTableLoader.answer` ([#77](0077-statement-loader-duplicates-retry-cant-help-set.md)) reuses it. Do that first, since it decides whether the property stays. Fix the doc comment either way.

## Where

`Sources/InvestmentSimulatorPresentation/MarketDataError+SectionState.swift:6`

## Done when

The rule is stated once and the doc comment matches what it documents. The existing tests pass unchanged.
