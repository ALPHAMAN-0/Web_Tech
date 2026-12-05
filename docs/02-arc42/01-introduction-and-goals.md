# 1. Introduction and goals

This section says what Web_Tech is for, the key features, the quality goals and who cares about it.

## Purpose

Web_Tech holds the course exercises of a web technology course. The exercises are the code a student
writes for lab tasks, plus a portfolio page and two small apps. The repository is public on GitHub
as `ALPHAMAN-0/Web_Tech`.

The README names the course and the university. The folder names show two units: `MID TERM/` and
`Final Term/`.

## Requirements overview

The full list, with IDs, design links, code paths and status, is in the
[traceability matrix](../05-rtm/README.md). The key features are:

Mid-term unit (`MID TERM/`):

- Numbered HTML, CSS and JavaScript lab pages. Some are single files, and some are folders with their own index page, style sheet and script.
- A portfolio page with a hero section, skill bars, a project list built from a JavaScript array, a typing animation, a dark and light theme, and a contact form with browser-side checks.
- A student management page. It adds, edits, deletes, searches and sorts students, and marks them present or absent.

Final-term unit (`Final Term/`):

- PHP basics examples: variables, operators and control flow.
- PHP form examples with input checks.
- A session login demo with a dashboard and logout, in two copies.
- A book library app. It lists, adds, edits and deletes books, and shows counts of total, available and unavailable books. It stores data in MySQL.

## Quality goals

These goals come from the code and the course setting. They are not stated in a requirements
document. (inferred)

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability (learnability): each exercise opens and runs with few steps. Static pages open directly in a browser, and PHP labs run with the PHP built-in server. | `README.md` gives one run command. (inferred) |
| 2 | Maintainability (self-containment): each exercise folder works alone, with no shared code. Rule in `ARCHITECTURE.md`, [ADR-0006](../04-adr/0006-keep-each-exercise-folder-self-contained.md). NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)). | Course rule in the root notes. |
| 3 | Maintainability (simplicity): no build step, no package manager and no framework. NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)). | [ADR-0002](../04-adr/0002-use-plain-html-css-and-vanilla-javascript.md), [ADR-0003](../04-adr/0003-use-plain-php-without-framework.md). (inferred) |
| 4 | Functional correctness: each page does what its lab task asks. FR-01 to FR-20 ([RTM](../05-rtm/README.md#functional-requirements)). | The lab tasks, as written in the `task.md` files. (inferred) |
| 5 | Security of the book app: input is escaped and queries are protected. NFR-03 and NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)). Section 11 lists where this is weak. | Escaping and query code in the book app, with comments that say so. (inferred) |

## Stakeholders

| Role | Interest |
|------|----------|
| Student (the repository owner who wrote the code) | Completes the course tasks and keeps the portfolio up to date. |
| Course teacher (named in `README.md`) | Marks the lab tasks and reads the code. |
| Reviewers of changes | Check that changes match the lab rules. |
| Future readers of the repository | Find and reuse the exercises. |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, the folder layout, `MID TERM/Lab_Task_Portfolio/script.js`,
`MID TERM/Student_Management/app.js`, `Final Term/LabTask(08.05.2026)/View/index.php`
