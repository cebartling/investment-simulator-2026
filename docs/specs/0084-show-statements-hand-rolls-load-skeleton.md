---
issue: 84
title: "Research: showStatements still hand-rolls the skeleton of load(_:from:)"
status: done
type: improvement
areas: [research]
priority: low
parent: 76
linear: PIN-471
---

# Research: showStatements still hand-rolls the skeleton of load(_:from:)

Tracked in [#84](https://github.com/cebartling/investment-simulator-2026/issues/84). Part of [#76](0076-research-section-error-handling-follow-ups.md), Research: follow-ups to section error handling.

Done by pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) (`ba56276`), before work tracking moved to GitHub.

From the code review of [PIN-455](archive/README.md#pin-455) ([#48](https://github.com/cebartling/investment-simulator-2026/pull/48)).

## Problem

[PIN-455](archive/README.md#pin-455) shared only the catch body. `showStatements` still repeats the skeleton of the private generic `load(_:from:)`: set `.loading`, await, cancellation guard, assign. It differs only by the `statementSelection == selection` staleness check and the `tables[selection]` cache write.

The next change to cancellation or state ordering must be made in two places, or the statements section drifts from the other six. [PIN-453](archive/README.md#pin-453) changed only `showStatements`' catch, and [PIN-455](archive/README.md#pin-455) had to patch it back.

## What to do

Route `showStatements` through `load(_:from:)` with a defaulted guard predicate and the cache write moved into the closure, without behavior change. This saves only about six lines, so it is a judgement call. Close as won't-do if it doesn't read more simply.

## Where

`Sources/InvestmentSimulatorPresentation/ResearchTabModel.swift:243`

## Done when

Cancellation and state ordering for sections live in one place and the existing tests pass unchanged, or this is closed as won't-do.
