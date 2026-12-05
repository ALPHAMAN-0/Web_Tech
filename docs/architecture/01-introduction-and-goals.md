# 1. Introduction and goals

## Purpose

Web_Tech holds the course exercises of a web technology course. The exercises are the code a student writes for lab tasks, plus a portfolio page and two small apps. The repository is public on GitHub as ALPHAMAN-0/Web_Tech.

The README.md file names the course at AIUB. The folder names show two units: `MID TERM/` and `Final Term/`.

## Key features

Mid-term unit (`MID TERM/`):

- Numbered HTML, CSS and JavaScript lab pages. Some lab pages are single files, and some are folders with their own index page, style sheet and script.
- A portfolio page with a hero section, skill bars, a project list built from a JavaScript array, a typing animation, a dark and light theme, and a contact form with browser-side checks.
- A student management page. It adds, edits, deletes, searches and sorts students, and marks them present or absent.

Final-term unit (`Final Term/`):

- PHP basics examples: variables, operators and control flow.
- PHP form examples with input checks.
- A session login demo with a dashboard and logout, in two copies.
- A book library app. It lists, adds, edits and deletes books, and shows counts of total, available and unavailable books. It stores data in MySQL.

## Quality goals

These goals come from the code and the course setting. They are not stated in a requirements document. (inferred)

1. Learnability: each exercise opens and runs with few steps. Static pages open directly in a browser, and PHP labs run with the PHP built-in server.
2. Self-containment: each exercise folder works alone, with no shared code between folders. The root note ARCHITECTURE.md states this rule.
3. Simplicity: no build step, no package manager and no framework.
4. Correct behaviour of the exercises: each page does what its lab task asks.
5. Basic safety of the book app: input is escaped and queries are protected. Section 10 lists where this is weak.

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Repository owner (the student who wrote the code) | Completes the course tasks and keeps the portfolio up to date. |
| Course teacher (named in README.md) | Marks the lab tasks and reads the code. |
| Reviewers of the pull requests | Check that changes match the lab rules. |
| Future readers of the repository | Find and reuse the exercises. |
