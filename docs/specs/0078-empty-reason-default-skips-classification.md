---
issue: 78
title: "Research: MarketDataError.emptyReason's default lets a new case skip classification"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-466
---

# Research: MarketDataError.emptyReason's default lets a new case skip classification

Tracked in [#78](https://github.com/cebartling/investment-simulator-2026/issues/78). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

`MarketDataError.emptyReason` ends in `default: nil`, so a new `MarketDataError` case compiles without anyone deciding whether it is an empty state or a failure. The only other switch over the enum (`errorDescription`) is exhaustive. [PIN-455](archive/README.md#pin-455) widened this switch's reach from statements to all six sections.

Failure scenario: a permanent-failure case is added to Core and documented like `.unsupportedCurrency` as "a retry can't help". `MarketDataErrorDescription` forces a new string, but `emptyReason` silently returns nil, so every section shows red error text with a Retry button that can never succeed ([PIN-453](archive/README.md#pin-453)'s symptom). No test enumerates the cases.

All 7 current cases classify correctly and `.failed` is the conservative fallback, so this is a future-change hazard only.

## What to do

List the five retryable cases explicitly instead of `default: nil`, so the compiler forces the decision when a case is added.

## Where

`Sources/InvestmentSimulatorPresentation/MarketDataError+SectionState.swift:10`

## Done when

Adding a `MarketDataError` case fails to compile until `emptyReason` handles it, and the existing tests pass unchanged.
