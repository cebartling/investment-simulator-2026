---
issue: 76
title: "Research: follow-ups to section error handling"
status: done
type: epic
areas: [research]
priority: low
linear: PIN-529
---

# Research: follow-ups to section error handling

Tracked in [#76](https://github.com/cebartling/investment-simulator-2026/issues/76).

## Summary

Eight follow-ups from the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)). They all concern how a Research section turns a `MarketDataError` into an empty state or a failure, and they touch the same code: `MarketDataError+SectionState.swift`, `StatementTableLoader.swift` and `ResearchTabModel.swift`.

Nothing is broken for users today. Most of the stories guard against a new error case being classified in one place and not the other. The rest are rare wording problems or skipped requests. Three can be closed as won't-do.

Linear marked the parent Done but left its children open, so they moved here with it. Pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`) had already done all eight before the move, none as won't-do, and kept `.unsupportedCurrency` an empty state in every section.

## Order

1. [#77](0077-statement-loader-duplicates-retry-cant-help-set.md): link the two "retry can't help" sets (`StatementTableLoader.answer` and `MarketDataError.emptyReason`). This decides whether `emptyReason` stays.
2. [#78](0078-empty-reason-default-skips-classification.md) and [#79](0079-fold-empty-reason-into-section-state.md): make the switch exhaustive and state the rule once. Both edit the same lines.
3. [#80](0080-unsupported-currency-empty-state-outside-statements.md), then [#81](0081-pin-unsupported-currency-for-every-section.md): decide whether `.unsupportedCurrency` is an empty state outside statements, then pin that decision with a test that runs once per section.
4. [#82](0082-statements-no-data-when-older-periods-other-currency.md), [#83](0083-remember-empty-statement-selections.md), [#84](0084-show-statements-hand-rolls-load-skeleton.md): judgement calls. Each says when to close it as won't-do.

## Decision to make

**Is `.unsupportedCurrency` an empty state outside statements?** ([#80](0080-unsupported-currency-empty-state-outside-statements.md)) Only the statements adapter throws it today.

* **Yes:** fix the message's grammar ("profile are") and draw the exchange row's empty state, which is blank now. [#81](0081-pin-unsupported-currency-for-every-section.md) then checks every section.
* **No:** limit the mapping to statements. [#81](0081-pin-unsupported-currency-for-every-section.md) then checks that the other sections show a failure.

## Done when

Every story is done or closed as won't-do, and `just lint` and `just test` pass.

## Stories

* [#77](0077-statement-loader-duplicates-retry-cant-help-set.md): Research: StatementTableLoader.answer duplicates the "retry can't help" error set
* [#78](0078-empty-reason-default-skips-classification.md): Research: MarketDataError.emptyReason's default lets a new case skip classification
* [#79](0079-fold-empty-reason-into-section-state.md): Research: fold emptyReason into sectionState() and fix its doc comment
* [#80](0080-unsupported-currency-empty-state-outside-statements.md): Research: unsupportedCurrency empty state reads wrong in non-statement sections
* [#81](0081-pin-unsupported-currency-for-every-section.md): Research: pin the unsupportedCurrency empty state for every section, not just dividends
* [#82](0082-statements-no-data-when-older-periods-other-currency.md): Research: statements show "No financial statements" when only older periods are in another currency
* [#83](0083-remember-empty-statement-selections.md): Research: remember empty statement selections so re-showing them doesn't re-request
* [#84](0084-show-statements-hand-rolls-load-skeleton.md): Research: showStatements still hand-rolls the skeleton of load(_:from:)
