---
issue: 86
title: "Record in an ADR that Settings shows the stored contact email"
status: open
type: documentation
areas: [settings]
priority: low
linear: PIN-486
---

# Record in an ADR that Settings shows the stored contact email

Tracked in [#86](https://github.com/cebartling/investment-simulator-2026/issues/86).

From the code review of [PIN-484](archive/README.md#pin-484) ([#54](https://github.com/cebartling/investment-simulator-2026/pull/54)).

## Finding

[PIN-484](archive/README.md#pin-484) changed the Keychain-read rule. The API key is still never read back. The SEC contact email is now read when Settings opens, and `SettingsModel` keeps it in memory (`emailText`, `savedEmail`) for the life of the app, because the model is `@State` on `InvestmentSimulatorApp`. CLAUDE.md says to add an ADR for any new architectural decision.

## Assessment

Documentation gap only. A search of `docs/adr/` for wording such as "never shown" or "never read" found none, so no ADR is contradicted. ADR-0012 and ADR-0019 say the credentials are kept in the Keychain and not in documents, `UserDefaults` or logs; the in-memory copy does not break that.

## Acceptance criteria

* A short ADR, or an amendment to ADR-0019, states: the email is read on Settings open and held in memory; the API key is never read back; the reason (low sensitivity of the email versus the key).
* The `CLAUDE.md` bullets for ADR-0012 and ADR-0019 mention it if they would otherwise mislead.
