---
issue: 88
title: "SettingsModel tests: cover the remaining email-loading paths"
status: open
type: improvement
areas: [settings, tests]
priority: low
linear: PIN-488
---

# SettingsModel tests: cover the remaining email-loading paths

Tracked in [#88](https://github.com/cebartling/investment-simulator-2026/issues/88).

From the code review of [PIN-484](archive/README.md#pin-484) ([#54](https://github.com/cebartling/investment-simulator-2026/pull/54)).

## Finding

The review reported missing tests for `loadStoredEmail`: a read that returns nil, a failed launch-time check, and loading twice.

## Assessment

Mostly addressed in [#54](https://github.com/cebartling/investment-simulator-2026/pull/54) already. The follow-up commit added tests for a missed launch-time check, an item deleted outside the app, loading twice, a failed load retrying, and Remove keeping unrelated typed text. Check what is still uncovered before doing any work, and close this if nothing is.

## Possibly still open

* The `hasStoredEmail` flag when the launch-time check fails and the later check also fails.
* Interaction of Save and Remove with `hasLoadedEmail`, for example Remove before the first load.

## Acceptance criteria

* Every branch of `loadStoredEmail`, `saveEmail` and `removeEmail` has a test, written red first.
