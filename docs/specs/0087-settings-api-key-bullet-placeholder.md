---
issue: 87
title: "Settings: rethink the bullet placeholder in the API key field"
status: open
type: accessibility
areas: [settings]
priority: low
linear: PIN-487
---

# Settings: rethink the bullet placeholder in the API key field

Tracked in [#87](https://github.com/cebartling/investment-simulator-2026/issues/87).

From the code review of [PIN-484](archive/README.md#pin-484) ([#54](https://github.com/cebartling/investment-simulator-2026/pull/54)).

## Finding

While a key is stored, the API key `SecureField` shows 16 bullets as its prompt (placeholder). A user may read that as typed text, and VoiceOver reads the prompt as a string of bullets. Nothing in the field says it is empty and that typing replaces the key.

## Assessment

Possibly not worth changing. The masked display is what [PIN-484](archive/README.md#pin-484) asked for, and the "API key saved" status row already says a key is stored. Close this if the current look is fine after the app is checked by hand.

## Options

* Keep the bullets and add an accessibility label such as "Saved key hidden. Type to replace."
* Show a "Replace key" affordance instead of an editable field while a key is stored.

## Acceptance criteria

* VoiceOver announces the field as a saved, hidden key, not a run of bullets.
* The visible masking stays.
