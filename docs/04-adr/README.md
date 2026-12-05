# Architecture Decision Records

This folder records the significant technical decisions of Web_Tech in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-plain-html-css-and-vanilla-javascript.md) | Use plain HTML, CSS and vanilla JavaScript for the front end | accepted | 2026-02-11 |
| [0003](0003-use-plain-php-without-framework.md) | Use plain PHP without a framework | accepted | 2026-04-21 |
| [0004](0004-book-app-json-action-endpoint-with-layers.md) | Book app uses one JSON action endpoint and layers | accepted | 2026-05-10 |
| [0005](0005-mysqli-with-environment-configured-connection.md) | Use mysqli with an environment-configured connection | accepted | 2026-05-10 |
| [0006](0006-keep-each-exercise-folder-self-contained.md) | Keep each exercise folder self-contained | accepted | 2026-02-17 |

The dates are the earliest git evidence for each decision. ADRs 0002 to 0006 were backfilled from
the code on 2026-12-05 and converted to MADR on 2026-12-06. Their More Information sections name the
evidence.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
