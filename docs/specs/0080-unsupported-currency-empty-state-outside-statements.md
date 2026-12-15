---
issue: 80
title: "Research: unsupportedCurrency empty state reads wrong in non-statement sections"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-467
---

# Research: unsupportedCurrency empty state reads wrong in non-statement sections

Tracked in [#80](https://github.com/cebartling/investment-simulator-2026/issues/80). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

Routing `load(_:from:)` through `sectionState()` makes `.unsupportedCurrency` an empty state in all six non-statement sections. Its message hard-codes the plural "are", and the exchange row never renders an `.empty` state.

* **Profile:** `ResearchSection` defaults `subject` to `title.lowercased()`, so a profile port throwing `.unsupportedCurrency` shows "VTI's profile are in a currency the app can't show." with no Retry. Before [PIN-455](archive/README.md#pin-455) it showed the grammatical error description plus Retry.
* **Exchange:** if the directory port throws it, `exchangeState` becomes `.empty`. `exchangeMessage` returns nil for `.empty` and `ResearchProfileView` draws only `.loaded`, so the row shows nothing and has no Retry.

Only `EquiblesFinancialStatements.swift:34` throws `.unsupportedCurrency` today, so this is unreachable in production. The new test pins a contract no adapter exercises.

## What to do

Decide whether `.unsupportedCurrency` should be an empty state outside statements. If yes, fix the message grammar and render `.empty` for the exchange row. If no, restrict the mapping to statements.

## Where

* `Sources/InvestmentSimulatorPresentation/ResearchTabModel.swift:23`
* `Sources/InvestmentSimulatorPresentation/MarketDataError+SectionState.swift`
* `ResearchSection` and `ResearchProfileView`

## Done when

Every section either renders a grammatical empty message for an unsupported currency or never receives that state, and the exchange row is not silently blank.
