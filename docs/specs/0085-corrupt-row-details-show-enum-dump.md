---
issue: 85
title: "Persistence: corrupt-row details show a raw enum dump instead of a description"
status: open
type: improvement
areas: [persistence]
priority: low
linear: PIN-481
---

# Persistence: corrupt-row details show a raw enum dump instead of a description

Tracked in [#85](https://github.com/cebartling/investment-simulator-2026/issues/85).

Found by the `/code-review high` pass on [PIN-479](archive/README.md#pin-479) ([#53](https://github.com/cebartling/investment-simulator-2026/pull/53)). Pre-existing, not introduced there.

## Problem

`GRDBExperimentRepository` (around line 53) builds the `.corrupt` detail with `String(describing: error)`, so a damaged row reaches the library as a Swift enum dump, e.g.

```
That experiment is damaged: insufficientShares(requested: 5, available: 3)
```

The human descriptions for `ExperimentError` used to live on the deleted `ExperimentCodingError` adapter. [PIN-479](archive/README.md#pin-479) restored the `ExperimentError` set as `ExperimentError.message` in **Presentation** (`ExperimentError+Message.swift`), per ADR-0002 (Core doesn't format strings). Persistence can't reach Presentation, so the corrupt-row path still has no wording.

`PurchaseError`, `SaleError` and `LimitOrderError` also lost their descriptions and are wrapped the same way; no remaining call site displays them directly.

## Decision needed

Where corrupt-row text belongs:

* Persistence carries the typed error through (e.g. `ExperimentDatabaseError.corrupt(ExperimentError)` or similar) and Presentation formats it with the existing `message`, or
* Presentation's `message` moves to a place both can import, or
* Persistence keeps its own short wording.

Note the choice in ADR-0021 if it changes the port shape.

## Acceptance criteria

* A damaged row shows a sentence, not an enum case, in the library.
* Test over an in-memory `DatabaseQueue` with a corrupt fixture (`GRDBExperimentRepositoryCorruptionTests` already has the pattern).
* `just lint`, `just test`, `just bundle` pass.
