---
issue: 90
title: "Tests: ids come from UUID(), against the no-system-randomness rule"
status: open
type: improvement
areas: [tests]
priority: low
linear: PIN-526
---

# Tests: ids come from UUID(), against the no-system-randomness rule

Tracked in [#90](https://github.com/cebartling/investment-simulator-2026/issues/90).

From the `/code-review xhigh` pass on [PIN-515](archive/README.md#pin-515) (branch `pin-515-trades-on-card-chart`). Mostly pre-existing; [PIN-515](archive/README.md#pin-515) added two more.

## Problem

CLAUDE.md says no test touches "the real clock or system randomness". But 8 test files build ids with `UUID()`, 14 times in all. No outcome depends on those ids today. Still, a random id can make a failure harder to reproduce, and the rule as written says otherwise.

## Decision needed

* Replace each `UUID()` with a fixed id, for example through a shared test helper, or
* Reword the rule so it covers only randomness that can change an outcome.

## Done when

* No test calls `UUID()`, or CLAUDE.md states the exception.
* `just lint` and `just test` pass.

<details>
<summary>Agent notes</summary>

`UUID()` calls by file, as of the [PIN-515](archive/README.md#pin-515) branch:

* `Tests/InvestmentSimulatorPresentationTests/MainWindowModelStockCardTests.swift`: 6
* `Tests/InvestmentSimulatorCoreTests/SaleTests.swift`: 2
* `Tests/InvestmentSimulatorPresentationTests/MainWindowModelChartTests.swift`: 1 (new in [PIN-515](archive/README.md#pin-515))
* `Tests/InvestmentSimulatorPresentationTests/TradeMarkTests.swift`: 1 (new in [PIN-515](archive/README.md#pin-515))
* `Tests/InvestmentSimulatorPresentationTests/MainWindowModelBuyLimitOrderTests.swift`: 1
* `Tests/InvestmentSimulatorPresentationTests/MainWindowModelOverviewTests.swift`: 1
* `Tests/InvestmentSimulatorPresentationTests/MainWindowModelDetailsTests.swift`: 1
* `Tests/InvestmentSimulatorPersistenceTests/GRDBExperimentRepositoryCorruptionTests.swift`: 1

Recount with `grep -rc "UUID()" Tests | grep -v ":0"`. Some tests already use fixed ids via `UUID(uuidString:)`, which is the pattern to follow.

</details>
