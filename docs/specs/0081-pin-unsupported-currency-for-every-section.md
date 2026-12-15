---
issue: 81
title: "Research: pin the unsupportedCurrency empty state for every section, not just dividends"
status: done
type: improvement
areas: [research, tests]
priority: low
parent: 76
linear: PIN-469
---

# Research: pin the unsupportedCurrency empty state for every section, not just dividends

Tracked in [#81](https://github.com/cebartling/investment-simulator-2026/issues/81). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

The new test `a currency the app can't show is an empty section in any section` is named for every section but drives only the dividends port. Its `profile: .success` fixture and `profileState == .loaded` assertion are copied from the sibling test `a dividends failure stays in its own section`, and check section isolation rather than the new mapping.

Failure scenario: someone adds a local `catch` in the `.filings` or `.pressReleases` loader closure, or bypasses `load(_:from:)` for one section, so `.unsupportedCurrency` becomes `.failed` there. The test still passes and the "any section" contract is unprotected.

Mitigated because all six sections share the single `catch` at `ResearchTabModel.swift:338`, and the test does fail against the old source. This is a naming and coverage nit.

## What to do

Use `@Test(arguments: ResearchTabModel.Section.allCases)`, as the file already does at line 223. The exchange section needs separate handling, because the `tab` helper hard-codes `FakeDirectory()`.

Do this after [#80](0080-unsupported-currency-empty-state-outside-statements.md), which decides what the test should expect.

## Where

`Tests/InvestmentSimulatorPresentationTests/ResearchSectionTests.swift:142`

## Done when

The test runs once per section and fails if any section stops mapping `.unsupportedCurrency` to its decided state.
