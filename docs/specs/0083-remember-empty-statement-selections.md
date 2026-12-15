---
issue: 83
title: "Research: remember empty statement selections so re-showing them doesn't re-request"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-470
---

# Research: remember empty statement selections so re-showing them doesn't re-request

Tracked in [#83](https://github.com/cebartling/investment-simulator-2026/issues/83). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)). Pre-existing; [PIN-455](archive/README.md#pin-455) only changed how the error is mapped on this line.

## Problem

`showStatements` remembers only successes (`tables`, `latestStatements`). A selection that ends in a "retry can't help" empty state (`.noData`, `.unsupportedCurrency`) re-sends its requests on every re-show.

Scenario: a company with years but no quarters, or an ETF or foreign filer, shows an empty statement. Each collapse and re-expand of the disclosure, or picker flip back to that selection, sets `.loading` and repeats the request(s). The latest-period request is re-sent even when only the cadence changes, because `latestStatements` is filled only on success. The walk-back sends 3-4 requests.

The cost is small: 4xx responses don't count toward the daily limit (ADR-0012), so only `.unsupportedCurrency` (a 200) is billed, and ADR-0019 lists caching under "Revisit".

## What to do

Keep a per-`StatementSelection` empty-reason memory, cleared in `forgetStatements()`. Or close as won't-do given the small cost.

## Where

`Sources/InvestmentSimulatorPresentation/ResearchTabModel.swift:252`

## Done when

Re-showing an empty selection makes no new requests, with a test, or this is closed as won't-do.
