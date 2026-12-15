---
issue: 82
title: "Research: statements show \"No financial statements\" when only older periods are in another currency"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-468
---

# Research: statements show "No financial statements" when only older periods are in another currency

Tracked in [#82](https://github.com/cebartling/investment-simulator-2026/issues/82). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)). Pre-existing from [PIN-453](archive/README.md#pin-453); not changed by [PIN-455](archive/README.md#pin-455).

## Problem

When the latest period is readable but every other period of the chosen cadence is `.unsupportedCurrency`, `answer` maps each to nil, `found` is empty and `table(...)` throws `.noData`. `sectionState()` then shows "No annual financial statements for X." instead of the unsupported-currency message.

Scenario: a company whose latest quarter is in USD but whose three finished fiscal years are in another currency (for example it changed reporting currency). With Annual cadence, `FiscalPeriod.periods(endingAt:cadence:)` returns only the three prior full years, each answers `.unsupportedCurrency`, and the user sees "No annual financial statements" rather than the currency explanation.

The text is imprecise, not wrong data, and very rare: `.unsupportedCurrency` is only thrown when no line of a statement is readable.

## What to do

Decide whether the imprecise message matters. If so, have `table(...)` surface `.unsupportedCurrency` when every dropped period failed with it. Otherwise close as won't-do.

## Where

`Sources/InvestmentSimulatorPresentation/StatementTableLoader.swift:48`

## Done when

The message names the currency problem in that scenario, with a test, or this is closed as won't-do.
