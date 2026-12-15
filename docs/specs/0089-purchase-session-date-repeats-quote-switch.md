---
issue: 89
title: "Core: Purchase.sessionDate repeats Quote.sessionDate's switch"
status: open
type: improvement
areas: [experiments]
priority: low
linear: PIN-525
---

# Core: Purchase.sessionDate repeats Quote.sessionDate's switch

Tracked in [#89](https://github.com/cebartling/investment-simulator-2026/issues/89).

From the `/code-review xhigh` pass on [PIN-515](archive/README.md#pin-515) (branch `pin-515-trades-on-card-chart`). Introduced there.

## Problem

`Purchase.sessionDate`, added in [PIN-515](archive/README.md#pin-515), switches over `PriceSource` the same way `Quote.sessionDate` does: a close's or a fill's own session, else the New York day of a time. So the session rule (ADR-0023) lives in two switches over one enum. If one changes and the other doesn't, a purchase's chart mark would land on a different day than its quote's session.

## What to do

Give `PriceSource` one method, for example `sessionDate(at:)`, and have `Quote` and `Purchase` both call it. `Sale.sessionDate` switches over `SalePriceSource`, a separate two-case enum, so it can stay as it is.

## Done when

* One switch over `PriceSource` holds the rule.
* The existing session tests for quotes and purchases stay green.
* `just lint`, `just test` and `just bundle` pass.

<details>
<summary>Agent notes</summary>

* `Quote.sessionDate`: `Sources/InvestmentSimulatorCore/QuoteProviding.swift`, around line 22.
* `Purchase.sessionDate`: `Sources/InvestmentSimulatorCore/Purchase.swift`, around line 50.
* `Sale.sessionDate`: `Sources/InvestmentSimulatorCore/Sale.swift`, around line 71.
* Both use the internal `sessionDate(at:)` in `SessionDate.swift`.
* Tests: `QuoteTests.swift`, `PurchaseTests.swift` and `SaleTests.swift` in `Tests/InvestmentSimulatorCoreTests/`. A refactor, so the existing tests are the safety net; add one for the new method.

</details>
