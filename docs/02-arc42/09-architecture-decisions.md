# 9. Architecture decisions

The decisions are in the [ADR folder](../04-adr/README.md). Each ADR records one decision, its options
and its consequences. ADRs 0002 to 0006 were backfilled from the code, so their dates are the earliest
git evidence, not the dates of a review.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md) | Use plain HTML, CSS and vanilla JavaScript for the front end | accepted | 2026-02-11 |
| [0003](../04-adr/0003-use-plain-php-without-framework.md) | Use plain PHP without a framework | accepted | 2026-04-21 |
| [0004](../04-adr/0004-book-app-json-action-endpoint-with-layers.md) | Book app uses one JSON action endpoint and layers | accepted | 2026-05-10 |
| [0005](../04-adr/0005-mysqli-with-environment-configured-connection.md) | Use mysqli with an environment-configured connection | accepted | 2026-05-10 |
| [0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md) | Keep each exercise folder self-contained | accepted | 2026-02-17 |

Decisions that were considered too small for an ADR include the choice of browser storage for the
theme, and the use of plain `alert` and `confirm` dialogs in the student page.
