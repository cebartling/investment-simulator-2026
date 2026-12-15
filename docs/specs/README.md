# Specs

Every piece of planned work has a spec here, next to the code it changes. GitHub Issues track the work; the spec says what it is.

## How it fits together

* **A spec per story:** `NNNN-short-title.md`, where `NNNN` is its GitHub issue number, zero-padded like the ADRs.
* **The issue is the tracker:** a title, labels, a one-line summary and a link to the spec. Discussion happens on the issue and the pull request; anything decided there goes back into the spec.
* **The pull request that does the work updates the spec in the same change:** it sets `status`, adjusts what turned out differently, and says `Closes #NNNN`.
* **Epics** are specs too (`type: epic`). An epic's spec lists its stories, and on GitHub the stories are sub-issues of the epic's issue.
* **ADRs stay in `docs/adr/`.** A spec says what to build and when it's done; an ADR records why the structure is the way it is. A spec that needs an architectural decision says so, and the ADR names the issue that wrote it.
* **Linear history:** work tracked in Linear before 2026-12-14 is listed in [archive/README.md](archive/README.md). `PIN-NNN` in commits, ADRs and CLAUDE.md refers to those entries.

## Front matter

```yaml
---
issue: 92            # GitHub issue number
title: "Research: ticker notes and investment thesis"
status: open         # open | in-progress | done | wont-do
type: feature        # feature | improvement | bug | documentation | accessibility | epic
areas: [research]    # research | experiments | settings | persistence | tests
priority: medium     # high | medium | low
parent: 91           # epic's issue number, if any
---
```

A story migrated from Linear also has `linear: PIN-NNN`, its Linear id, listed in the archive's [Moved to GitHub](archive/README.md#moved-to-github) table.

`type` and `areas` match the issue's labels (`area: research` and so on). Change both together.

## Adding a spec

1. Open a GitHub issue with the title, labels and a one-line summary.
2. Copy [template.md](template.md) to `NNNN-short-title.md` using that issue's number, and fill it in.
3. Edit the issue to link the spec: `**Spec:** docs/specs/NNNN-short-title.md`.
4. If it belongs to an epic, add it to the epic's Stories list and as a sub-issue on GitHub.

New specs follow the template. Specs migrated from Linear keep the headings they had there, such as Finding, What to do and Done when; an epic lists its Stories and says when it's done.

## Branches and commits

Name branches `NNNN-short-title` after the issue. Commit subjects end with the issue in parentheses, `Do the thing (#92)`, as they ended with `(PIN-NNN)` before; the merge adds the pull request's number after it.
